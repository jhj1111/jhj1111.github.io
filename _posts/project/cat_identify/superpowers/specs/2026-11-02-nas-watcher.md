# NAS 연동 감시 서비스 (lumipet_nas) 설계

**작성**: 2026-11-02 · **경로 분류**: Architectural · **상태**: 승인됨 (채팅 합의)

## 1. 목적

NAS(192.168.50.201)의 두 폴더를 감시해 lumipet을 자동 실행한다.

| 트리거 | 동작 |
|---|---|
| `cat-reid/registry/<고양이>/<사진>` 추가·삭제·변경·이동 | 임베딩 DB 동기화 (등록·삭제·라벨 변경) |
| `cam-clips/**/<영상>` 추가 | `predict` → 박스 영상 + CSV + 메타 JSON을 `cat-reid/results/`에 같은 트리로 저장 |

NAS 마운트(설정 완료, `/etc/fstab`):
`/mnt/nas/cat-reid`(rw) · `/mnt/nas/cam-clips`(ro) · `/mnt/nas/cam-continuous`(ro, 이번 범위 제외).
CIFS + `x-systemd.automount,nofail`.

## 2. 확정된 결정

| 항목 | 결정 | 근거 |
|---|---|---|
| 구조 | 같은 저장소, 별도 패키지 `lumipet_nas/`. lumipet은 `ReID` 파사드로만 사용 | 라이브러리(비전)와 서비스(I/O·오케스트레이션) 분리 |
| 감지 | **주기 스캔** (inotify 불가) | CIFS에서 원격 클라이언트 변경은 inotify로 전달되지 않음 |
| 큐 | 로컬 SQLite 원장(ledger)을 영속 작업 큐로 사용. Celery 등 미사용 | GPU 1장 → 직렬 처리. 큐는 메모리 문제를 풀지 않음 |
| 대상 영상 | `P4_*/**`만. `cam01/**` 제외. 패턴은 설정 | 사용자 지정 (추후 변경 가능) |
| 처리 단위 | 영상 1개씩 순차 | 사용자 지정 |
| 프레임 스트리밍(메모리) | **이번 범위 제외.** 영상 1개 ≈ 4.4GB, RAM 31GB로 허용 | 사용자 지정. `cam-continuous` 도입 전 필수 |
| 동기화 정책 | `cascade`(기본) / `no_action` | 사용자 지정 |
| 임베딩 DB | **A안**: 로컬 작업본 + NAS 사본(`cat-reid/embeddings/<가중치명>.db`) 원자 교체 | SQLite는 네트워크 FS 잠금 비신뢰 |
| 결과 영상 | OpenCV `VideoWriter`로 `.mp4` 직접 기록, fourcc는 설정(`mp4v` 기본). ffmpeg 변환 없음 | 사용자 지정. 결과 보고 조정 |
| 설정 | `pydantic-settings`: 패키지 기본 YAML + `.env`/환경변수 덮어쓰기. 하드코딩 금지 | 사용자 지정 |
| 실행 | systemd 서비스 파일 제공(등록은 사용자) + CLI `lumipet-nas` | 상시 실행, 마운트 의존 |
| NAS 연결 확인 | 비동기 감시 없음. **매 사이클 시작 시 동기 헬스체크**(짧은 타임아웃) | CIFS 블로킹은 커널 대기라 asyncio로 풀리지 않음 |

## 3. 구성

```text
lumipet_nas/
├── __init__.py
├── cfg/default.yaml      # 기본 설정 (커밋)
├── settings.py           # pydantic-settings 모델과 로더
├── naming.py             # 원본 경로 → 결과 경로·파일명 (날짜_시간)
├── scanner.py            # 트리 스캔 → FileEntry 목록 (필터 · NFC 정규화)
├── ledger.py             # 로컬 SQLite: 안정화 판정, registry diff, clip 큐 상태
├── registry_sync.py      # diff → ReID 호출 (정책 · 대량 삭제 가드)
├── db_mirror.py          # 로컬 DB ↔ NAS 사본 (원자 교체 · 복원)
├── clip_report.py        # 프레임 행 → 트랙 요약 · CSV · 메타 JSON
├── clip_processor.py     # 영상 1개 처리 → outbox → NAS 이동
├── health.py             # NAS 헬스체크
├── service.py            # 사이클 오케스트레이션 · 단일 인스턴스 잠금 · GPU 확인
├── cli.py                # lumipet-nas run|once|status|retry
└── deploy/lumipet-nas.service
```

### 3.1 사이클

```mermaid
flowchart TD
    A["health.check()"] -- 실패 --> Z["사이클 건너뜀 (연속 3회 경고)"]
    A -- 성공 --> B["registry 스캔 → ledger 안정화 → diff"]
    B --> C["registry_sync.apply(diff)"]
    C -- 변경 있음 --> D["reid.reload() · db_mirror.push()"]
    C --> E["outbox 잔여물 NAS 이동 재시도"]
    D --> E
    E --> F["clips 스캔 → ledger 안정화 → 큐 등록"]
    F --> G["가장 오래된 pending 1개 처리"]
    G --> H["sleep interval_s"]
    Z --> H
```

- registry를 영상보다 먼저 처리한다 (새 등록이 다음 영상에 반영).
- 사이클마다 영상은 최대 1개. 처리 후 바로 다음 사이클로 (대기 영상이 있으면 sleep 생략).

## 4. lumipet 수정

| 위치 | 추가 | 목적 |
|---|---|---|
| `EmbeddingStore` | `delete_by_image_path(path) -> int`, `move_image(old_path, new_path, new_label) -> int`, `has_image_path(path) -> bool` | 파일 단위 cascade |
| `ReID` | `register_files(items) -> Dict[path, status]` | 라벨 폴더 단위 배치 등록 + 파일별 결과(registered/rejected/duplicate/error) |
| `ReID` | `delete_image(path)`, `move_image(old, new, label)` | 삭제·이동 후 영향 라벨 프로필 재계산 |
| `ReID` | `refresh_profile(label)` | 임베딩 0개면 프로필 삭제, 아니면 재평가 |
| `ReID` | `reload()` | 파이프라인·매처 폐기 → 다음 predict 때 DB 재적재 |
| `ReID.predict` → `BaseModel.predict` → `BasePredictor.__call__` | `save_path=`, `on_frame=` 전달 | 결과 영상 경로 지정, 프레임별 결과 수집 (엔진엔 이미 존재) |
| `Results` | `track_states: List[Optional[str]]`, `matched_now: List[bool]` | CSV `track_state`, `matched_now` |

## 5. 동기화 정책

| 이벤트 | 판정 | `cascade` | `no_action` |
|---|---|---|---|
| 추가 | 새 key | 등록 | 등록 |
| 삭제 | 원장에 있던 key가 사라짐 | `delete_image` | 원장만 정리, DB 유지 |
| 변경 | 같은 key, 해시 다름 | 이전 삭제 → 새로 등록 | 새로 등록 |
| 이동·이름 변경 | 같은 사이클에서 삭제 key와 추가 key의 해시가 같음 | `move_image` (재추출 없음) | 새 key를 `duplicate`로 기록, DB 유지 |
| 폴더 삭제 | 파일 삭제의 합 | 라벨의 모든 이미지 삭제 → 프로필 삭제 | DB 유지 |

- 라벨 = registry 바로 아래 폴더명(NFC). registry 루트의 파일·이미지가 아닌 파일은 경고 후 무시.
- `rejected`/`duplicate`는 해시가 바뀌기 전까지 재시도하지 않음.
- **대량 삭제 가드**: 등록 이미지가 `guard_min_count`(10) 이상이고 한 사이클 삭제 비율이 `max_delete_ratio`(0.3) 초과면 cascade 삭제를 보류하고 경고. `lumipet-nas once --force-delete`로 강제 반영.
- 원장의 registry 상태는 **DB 파일(가중치명) 단위**로 분리 → 모델을 바꾸면 전체 자동 재등록.

## 6. 결과물

```text
results/<원본 상대 디렉터리>/<YYYYmmdd_HHMMSS>.mp4           # 박스 영상
                                  /<YYYYmmdd_HHMMSS>.csv           # 트랙 요약
                                  /<YYYYmmdd_HHMMSS>_frames.csv    # 프레임·박스 상세
                                  /<YYYYmmdd_HHMMSS>_meta.json     # 실행 정보
```

- 날짜·시간 추출 순서: `name_patterns` 정규식(상대경로에 대해 search, `date`·`time` 그룹) → 파일 mtime. 사용한 출처를 meta `time_source`(`pattern`|`mtime`)에 기록.
- 같은 stem이 이미 있으면 `_1`, `_2` …
- 결과물은 로컬 `outbox/`에 완성 후 NAS로 이동 (NAS에 반쪽 파일 없음).

### 6.1 CSV

**요약 `<stem>.csv`** (트랙 1행):
`track_id, cat_id, is_known, first_seen, last_seen, duration_s, n_frames, sim_mean, sim_max, vote_share, final_state, bbox_area_mean`

- `cat_id`: 트랙 내 프레임 수 최다 라벨 (Unknown 제외, 전부 Unknown이면 Unknown)
- `vote_share`: 그 라벨 프레임 수 / 트랙 프레임 수
- `sim_mean/max`: 그 라벨 행의 similarity
- `first_seen/last_seen`: 영상 시작 시각 + video_ms (ISO 8601, 로컬 tz)
- `final_state`: 트랙 마지막 행의 track_state
- track_id 없는 박스는 `track_id=-1` 하나로 묶음

**상세 `<stem>_frames.csv`** (박스 1행):
`frame_idx, video_ms, wall_time, track_id, x1, y1, x2, y2, det_conf, cat_id, similarity, is_known, track_state, matched_now`

**메타 `<stem>_meta.json`**: `source, source_rel, output_stem, time_source, video_start, fps, width, height, n_frames, processed_frames, extractor_weights, detector_weights, db_path, registered_labels, thresholds{threshold, threshold_candidate, threshold_lock, threshold_hysteresis}, device, lumipet_version, started_at, finished_at, elapsed_s`

고양이 미검출 영상도 정상 산출 (요약·상세는 헤더만).

## 7. 오류 처리

| 상황 | 대응 |
|---|---|
| NAS 다운·미마운트 | `health.check`: TCP 445 연결(3s) → `/proc/mounts`에서 대상이 `cifs` → 기준 폴더 존재. 실패 시 사이클 건너뜀, 연속 3회부터 경고, 복구 시 info |
| 맥 NFD 한글 | 라벨·key를 NFC 정규화. 파일 I/O는 원본 경로(raw) 사용 |
| 업로드 중 파일 | (size, mtime)이 `stable_s` 동안 불변일 때만 처리 |
| NAS 잡파일 | 기본 제외: `.*`, `._*`, `@eaDir`, `#recycle`, `Thumbs.db`, `desktop.ini` |
| 대량 삭제 | §5 가드 |
| GPU 없음 | `require_gpu: true`면 시작 거부(비정상 종료) |
| 중복 실행 | 로컬 잠금 파일(`fcntl.flock`) |
| 깨진 영상(열림 실패·0프레임) / 처리 예외 | `attempts += 1`, `max_attempts`(3) 도달 시 `failed`. 서비스 계속 |
| CUDA OOM | 해당 영상 실패 처리 + `torch.cuda.empty_cache()` |
| 처리 중 종료 | 시작 시 `processing` → `pending`, 해당 outbox 삭제 |
| NAS 쓰기 실패 | outbox 유지(`outbox` 상태), 다음 사이클 재이동. DB 사본 push 실패도 다음 사이클 재시도 |
| 같은 초 충돌 후 재시도 | 처음 정한 `output_stem`을 원장에 저장하고 재시도 때 재사용 (`_1` 중복 생성 방지) |
| 로컬 디스크 부족 | `min_free_gb`(5) 미만이면 영상 처리 건너뜀 + 경고 |
| 원본이 처리 전 삭제됨 | `gone` |
| 같은 사진이 두 라벨에 | 두 번째는 `duplicate` + 경고 |
| 모델 변경 | §5 원장 분리로 자동 재등록 |

**범위 제외**: 모델 변경 후 과거 영상 자동 재처리(→ `retry`로 수동), 메일·슬랙 알림, 영상 처리 타임아웃, 프레임 스트리밍, `cam-continuous`.

### 7.1 트랜잭션 원칙

임베딩 DB와 원장은 서로 다른 SQLite 파일이라 하나의 트랜잭션으로 묶을 수 없다. 2단계 커밋 대신 아래 규칙으로 같은 효과를 낸다.

| 원칙 | 적용 |
|---|---|
| **멱등성** (몇 번 다시 실행해도 결과 동일) | `register_files`: 해시·경로가 같은 행이 DB에 이미 있으면 `registered`. `move_image`: 옛 경로 없고 새 경로 있으면 성공. `delete_image`: 대상 없으면 성공 |
| **DB가 기준, 원장은 캐시** | 원장 기록 직전에 죽어도 다음 사이클이 같은 작업을 다시 하고, 멱등성 덕분에 결과가 같다 |
| **파일 단위 원자 교체** | NAS로 보낼 때 대상 폴더에 `.<이름>.tmp`로 복사 → `os.replace`. 반쪽 파일이 보이지 않음 |
| **완료 표시 파일** | 결과 4종 중 `_meta.json`을 **마지막**에 옮긴다. meta가 있으면 세트 완성. 재이동 시 이미 옮겨진 파일은 건너뜀 |
| **원장 다중 문장은 한 트랜잭션** | 안정화 일괄 갱신·다음 영상 꺼내기 등은 `with conn:` / `BEGIN IMMEDIATE` |

## 8. 설정 (`lumipet_nas/cfg/default.yaml`)

```yaml
nas:
  host: 192.168.50.201
  port: 445
  probe_timeout_s: 3
  mount_points: [/mnt/nas/cat-reid, /mnt/nas/cam-clips]
  registry_dir: /mnt/nas/cat-reid/registry
  clips_dir: /mnt/nas/cam-clips
  results_dir: /mnt/nas/cat-reid/results
  embeddings_dir: /mnt/nas/cat-reid/embeddings
local:
  state_dir: state                # ledger.db, outbox/, lock
  embeddings_dir: embeddings      # 로컬 작업 DB
  min_free_gb: 5
lumipet:
  config: null                    # null이면 lumipet 기본 규칙(config.yaml → default.yaml)
  overrides: {show: false, save: false}
  require_gpu: true
scan:
  interval_s: 15
  stable_s: 10
  ignore: [".*", "._*", "@eaDir", "#recycle", "Thumbs.db", "desktop.ini"]
registry:
  sync_policy: cascade            # cascade | no_action
  image_extensions: [jpg, jpeg, png]
  max_delete_ratio: 0.3
  guard_min_count: 10
clips:
  include: ["P4_*/**"]
  exclude: ["cam01/**"]
  extensions: [mp4]
  name_patterns:
    - '(?P<date>\d{4}-\d{2}-\d{2})/(?P<time>\d{6})'
    - '(?P<date>\d{8})_(?P<time>\d{6})'
  max_attempts: 3
output:
  fourcc: mp4v
  ext: mp4
health:
  warn_after_failures: 3
```

- 덮어쓰기: `LUMIPET_NAS_CONFIG`(다른 YAML 경로) → `.env`/환경변수 `LUMIPET_NAS_<섹션>__<키>` (예: `LUMIPET_NAS_REGISTRY__SYNC_POLICY=no_action`).
- 로컬 DB 경로 = `local.embeddings_dir/<extractor_weights stem>.db`, NAS 사본 = `nas.embeddings_dir/<같은 이름>`.

## 9. 테스트

- **TDD**: §4 lumipet 추가분, naming, scanner 필터·NFC, ledger(안정화·diff·이동 판정·큐 상태·재시작 복구), registry_sync(정책·가드, FakeReID), db_mirror(원자 교체·복원), clip_report(요약 집계·CSV 헤더·빈 영상), clip_processor(FakeReID, outbox·충돌·실패·OOM·디스크 부족), health(가짜 소켓·mounts 파일), service 사이클(가짜 부품).
- **수동(스모크, TDD 제외)**: 실제 NAS·GPU에서 `lumipet-nas once` → `P4_` 영상 2개 산출물 확인, `registry/_test_cat/`으로 추가·이름 변경·삭제 시나리오 후 정리.
