# NAS 연동 감시 서비스 (lumipet_nas) 구현 계획

> **실행 방식**: 이 저장소 규칙(`dev/workflow.md`)에 따라 `superpowers:executing-plans`로 에이전트가 직접 순차 실행. 단계는 체크박스(`- [ ]`)로 추적.
> **커밋 없음**: 각 태스크의 커밋 단계는 생략. 전체 완료 → 사용자 확인 → 요청 시 단계별 커밋(§0.3).

**Goal:** NAS registry 사진 변경을 임베딩 DB에 동기화하고, cam-clips 새 영상을 predict해 결과(박스 영상·CSV·메타)를 NAS results에 같은 트리로 저장하는 상시 서비스를 만든다.

**Architecture:** 새 패키지 `lumipet_nas/`가 주기 스캔 → 로컬 SQLite 원장(안정화·diff·작업 큐) → registry 동기화 / 영상 1개 처리 순으로 사이클을 돈다. lumipet은 `ReID` 파사드로만 호출하며, 파일 단위 등록·삭제·이동과 predict 콜백을 위해 파사드와 저장소에 최소 메서드를 추가한다. 임베딩 DB는 로컬 작업본을 NAS에 원자 교체로 복사한다.

**Tech Stack:** Python ≥3.10, pydantic 2.13 + pydantic-settings ≥2 (YAML 소스), sqlite3, OpenCV, pytest.

**Spec:** `dev/specs/2026-11-02-nas-watcher.md`

## Global Constraints

- 경로·이름·패턴·주기 등 환경값은 코드에 하드코딩하지 않는다. 전부 `lumipet_nas/cfg/default.yaml` → `.env`/`LUMIPET_NAS_*`로 온다 (spec §8 값 그대로).
- 테스트는 `/mnt/nas`에 접근하지 않는다. 모두 `tmp_path`와 가짜 부품 사용.
- lumipet 기존 동작·기존 테스트 244개는 그대로 통과해야 한다.
- 라벨·원장 key는 NFC 정규화, 파일 I/O는 원본(raw) 경로.
- 결과물은 로컬 outbox에서 완성 후 NAS로 이동한다.
- 추가 의존성은 `pyproject.toml`의 `[project.optional-dependencies] nas = ["pydantic-settings>=2"]`에만 둔다.
- 테스트 실행: `.venv/bin/python -m pytest -q`.

## Review Focus

1. **NAS가 사이클 도중 사라짐** → registry 스캔 결과가 비면 "전부 삭제"로 해석하면 안 된다. 스캔 루트가 없거나 읽기 실패 시 `ScanError`를 던져 사이클을 중단 (Task 6 `test_scan_missing_root_raises`), 가드도 별도로 막는다 (Task 8 `test_guard_blocks_mass_delete`).
2. **맥 NFD 한글 폴더명** → 같은 고양이가 두 라벨로 갈라지면 안 된다 (Task 6 `test_label_is_nfc_normalized`, raw 경로 보존 `test_raw_path_kept_for_io`).
3. **업로드 중인 영상** → 크기가 변하는 동안 큐에 들어가면 안 된다 (Task 7 `test_growing_file_not_stable`).
4. **같은 초에 영상 2개** (`185311_trigger.mp4`, `185311_motion.mp4`) → 결과 덮어쓰기 금지 (Task 5 `test_collision_appends_suffix`).
5. **처리 중 강제 종료 후 재시작** → 영상이 영원히 `processing`에 갇히면 안 된다 (Task 7 `test_reset_inflight_returns_to_pending`).

---

## 파일 구조

| 파일 | 책임 |
|---|---|
| `lumipet/models/extractor/embedding.py` (수정) | 파일 단위 삭제·이동·존재 확인 |
| `lumipet/api.py` (수정) | `register_files`, `delete_image`, `move_image`, `refresh_profile`, `reload`, `predict(save_path, on_frame)` |
| `lumipet/engine/model.py`, `lumipet/engine/predictor.py` (수정) | `save_path`, `on_frame` 전달 |
| `lumipet/core/types.py`, `lumipet/models/reid/predict.py` (수정) | `Results.track_states`, `Results.matched_now` |
| `lumipet_nas/cfg/default.yaml` | 기본 설정 |
| `lumipet_nas/settings.py` | 설정 모델·로더 |
| `lumipet_nas/naming.py` | 결과 경로·stem |
| `lumipet_nas/scanner.py` | 스캔·필터·NFC |
| `lumipet_nas/ledger.py` | 원장 |
| `lumipet_nas/registry_sync.py` | 동기화 |
| `lumipet_nas/db_mirror.py` | DB 사본 |
| `lumipet_nas/clip_report.py` | CSV·메타 |
| `lumipet_nas/clip_processor.py` | 영상 처리 |
| `lumipet_nas/health.py` | 헬스체크 |
| `lumipet_nas/service.py` | 사이클·잠금·GPU |
| `lumipet_nas/cli.py` | CLI |
| `lumipet_nas/deploy/lumipet-nas.service` | systemd 유닛 |
| `.env.example` | 덮어쓰기 예시 |
| `tests/test_nas_*.py`, `tests/nas_fakes.py` | 테스트·가짜 부품 |

---

### Task 1: EmbeddingStore 파일 단위 연산

**Files:**
- Modify: `lumipet/models/extractor/embedding.py` (`delete_label` 근처)
- Test: `tests/test_database.py`

**Interfaces:**
- Produces: `EmbeddingStore.delete_by_image_path(path: str) -> Optional[str]` (지운 행의 라벨, 없으면 None) · `EmbeddingStore.move_image(old_path: str, new_path: str, new_label: str) -> Optional[str]` (이전 라벨, 없으면 None) · `EmbeddingStore.has_image_path(path: str) -> bool`

- [ ] **Step 1: 실패 테스트 작성** — `tmp_path / "t.db"`에 `add(..., image_path="a/1.jpg", image_hash="h1")`, `"b/2.jpg","h2"` (라벨 A, B)
  - `test_delete_by_image_path_returns_label`: `delete_by_image_path("a/1.jpg") == "A"`, `list_labels() == {"B": 1}`, 없는 경로는 `None`
  - `test_move_image_updates_label_and_path`: `move_image("a/1.jpg", "c/1.jpg", "C") == "A"`, `has_image_path("c/1.jpg")`, `not has_image_path("a/1.jpg")`, `list_labels() == {"B": 1, "C": 1}`, 임베딩 바이트 불변
  - `test_has_image_path`
- [ ] **Step 2: 실패 확인** — `.venv/bin/python -m pytest tests/test_database.py -q` → AttributeError
- [ ] **Step 3: 구현** — 기존 `SQL_*` 상수 스타일로 `DELETE ... WHERE image_path=?`, `UPDATE embeddings SET label=?, image_path=? WHERE image_path=?`. 라벨은 먼저 SELECT로 얻는다. 커밋은 메서드 안에서.
- [ ] **Step 4: 통과 확인** — 같은 명령 PASS

### Task 2: ReID 파사드 — 파일 단위 등록·삭제·이동·리로드

**Files:**
- Modify: `lumipet/api.py`
- Test: `tests/test_api.py`

**Interfaces:**
- Consumes: Task 1 메서드, 기존 `ExtractorModel.register_batch_images(List[Tuple[path,label,hash]])`, `ExtractorModel._evaluate_and_save_profile(label)`, `lumipet.utils.calculate_md5`
- Produces:
  - `ReID.register_files(items: List[Tuple[str, str]]) -> Dict[str, str]` — 값은 `"registered" | "rejected" | "duplicate" | "error"`
  - `ReID.delete_image(path: str) -> bool`
  - `ReID.move_image(old_path: str, new_path: str, label: str) -> bool`
  - `ReID.refresh_profile(label: str) -> None`
  - `ReID.reload() -> None`

- [ ] **Step 1: 실패 테스트 작성** — 모델을 만들지 않도록 `ReID`의 `_extractor`에 가짜를 주입 (`store`는 실제 `EmbeddingStore(tmp_path/"t.db")`, `register_batch_images`는 넘겨받은 항목 중 이름에 `"bad"`가 없는 것만 `store.add`, `_evaluate_and_save_profile`은 호출 라벨 기록)
  - `test_register_files_reports_status`: 파일 `x/ok.jpg`, `x/bad.jpg`, 그리고 `ok.jpg`와 같은 바이트의 `y/dup.jpg` → `{"x/ok.jpg": "registered", "x/bad.jpg": "rejected", "y/dup.jpg": "duplicate"}`, 존재하지 않는 경로는 `"error"`
  - `test_register_files_dedups_within_batch`: 같은 바이트 2장 한 배치 → 하나 registered, 하나 duplicate
  - `test_register_files_idempotent_after_crash`: 이미 등록된 같은 경로·같은 해시를 다시 넘기면 `"registered"` (duplicate 아님), DB 행 수 불변
  - `test_move_image_idempotent`: 같은 이동을 두 번 → 두 번째도 True, `has_image_path(new)`
  - `test_delete_image_missing_is_noop`: 없는 경로 → False, 예외 없음
  - `test_delete_image_refreshes_label`: 삭제 후 해당 라벨 `refresh_profile` 호출됨, 반환 True; 없는 경로 False
  - `test_refresh_profile_deletes_profile_when_empty`: 임베딩 0개 라벨 → `store.get_identity_profile(label).status_level == StatusLevel.UNCHECKED`
  - `test_move_image_refreshes_both_labels`
  - `test_reload_drops_pipeline_and_matcher`: `_pipeline`, `_matcher`가 None이 되고 `_extractor`는 유지
- [ ] **Step 2: 실패 확인** — `pytest tests/test_api.py -q`
- [ ] **Step 3: 구현** — `register_files`: 해시 계산(예외 → error) → DB의 기존 해시·배치 내 중복 → duplicate → 나머지를 `register_batch_images` → `store.has_image_path`로 registered/rejected 판정. `refresh_profile`: 라벨 임베딩 수 0이면 `SQL_DELETE_PROFILE_BY_LABEL` 실행, 아니면 `_evaluate_and_save_profile`. `reload`: `_pipeline = _matcher = None`.
- [ ] **Step 4: 통과 확인**

### Task 3: predict 콜백·저장 경로 전달과 트랙 상태 노출

**Files:**
- Modify: `lumipet/api.py:predict`, `lumipet/engine/model.py:predict`, `lumipet/engine/predictor.py:__call__`, `lumipet/core/types.py:Results`, `lumipet/models/reid/predict.py:inference`
- Test: `tests/test_api.py`, `tests/test_track_mode.py`

**Interfaces:**
- Produces: `ReID.predict(source=None, streaming=None, save_path: Optional[str]=None, on_frame: Optional[Callable[[int, int, Results], None]]=None)` · `Results.track_states: List[Optional[str]]` (`"Unknown"|"Candidate"|"Locked"|None`) · `Results.matched_now: List[bool]`

- [ ] **Step 1: 실패 테스트 작성**
  - `test_predict_forwards_save_path_and_on_frame` (test_api): 가짜 `_pipeline.predict(source, streaming, save_path, on_frame)`가 받은 인자 검증
  - `test_base_model_forwards_kwargs` (test_track_mode): 가짜 predictor의 `predict` 호출 인자에 `save_path`, `on_frame` 포함
  - `test_results_carry_track_state_and_matched_now` (test_track_mode): 기존 파일의 가짜 검출기·추출기·매처 패턴으로 트랙 박스 1개 프레임 2회 → 1프레임 `matched_now == [True]`, `track_states[0]` ∈ 세 상태; 캐시 프레임은 `matched_now == [False]`
  - `test_results_defaults_empty`: `Results(orig_img=..., path="")` → `track_states == []`, `matched_now == []`
- [ ] **Step 2: 실패 확인**
- [ ] **Step 3: 구현** — `BasePredictor.__call__(source, streaming=None, save_path=None, on_frame=None)` → `self.predict(...)`. `BaseModel.predict`도 동일 kwargs 전달. `ReIdPredictor.inference`: 박스별 `matched_now`는 `_resolve_matches`에서 매칭한 idx면 True, `track_states`는 `track_state_manager.tracks.get(track_id).state` (track_id None이면 None).
- [ ] **Step 4: 통과 확인** — `pytest tests/test_api.py tests/test_track_mode.py -q` 그리고 전체 `pytest -q` (기존 244 유지)

### Task 4: 패키지 골격과 설정

**Files:**
- Create: `lumipet_nas/__init__.py`, `lumipet_nas/cfg/default.yaml` (spec §8 그대로), `lumipet_nas/settings.py`, `.env.example`
- Modify: `pyproject.toml` (`nas` extra, `include = ["lumipet*"]`는 `lumipet_nas`도 포함되므로 유지, `package-data`에 `lumipet_nas = ["cfg/*.yaml", "deploy/*"]`, 스크립트 `lumipet-nas = "lumipet_nas.cli:main"`)
- Test: `tests/test_nas_settings.py`

**Interfaces:**
- Produces: `lumipet_nas.settings.Settings` (중첩 모델 `nas, local, lumipet, scan, registry, clips, output, health`; 필드명은 spec §8 키 그대로) · `load_settings(config_path: Optional[str] = None, env_file: Optional[str] = ".env") -> Settings` · `Settings.local_db_path(extractor_weights: str) -> Path` · `Settings.nas_db_path(extractor_weights: str) -> Path`

- [ ] **Step 1: 의존성 설치** — `.venv/bin/pip install -e ".[nas]"` 후 `python -c "import pydantic_settings"` 성공
- [ ] **Step 2: 실패 테스트 작성**
  - `test_defaults_loaded`: `load_settings(env_file=None).clips.include == ["P4_*/**"]`, `registry.sync_policy == "cascade"`, `scan.interval_s == 15`
  - `test_env_overrides_nested`: `monkeypatch.setenv("LUMIPET_NAS_REGISTRY__SYNC_POLICY", "no_action")` → 반영
  - `test_config_path_env`: `LUMIPET_NAS_CONFIG`가 가리키는 YAML의 값이 기본 YAML을 대체
  - `test_invalid_policy_rejected`: `sync_policy="delete"` → `ValidationError` (`Literal["cascade","no_action"]`)
  - `test_db_paths_follow_weights`: `local_db_path("weights/ci_15.pth") == Path("embeddings/ci_15.db")`, NAS 쪽은 `nas.embeddings_dir / "ci_15.db"`
- [ ] **Step 3: 실패 확인**
- [ ] **Step 4: 구현** — `BaseSettings` + `model_config = SettingsConfigDict(env_prefix="LUMIPET_NAS_", env_nested_delimiter="__")`, `settings_customise_sources`에서 우선순위 init > env > dotenv > `YamlConfigSettingsSource(yaml_file=경로)`. 경로는 `config_path` → `LUMIPET_NAS_CONFIG` → 패키지 `cfg/default.yaml`.
- [ ] **Step 5: 통과 확인**

### Task 5: naming — 결과 경로와 stem

**Files:**
- Create: `lumipet_nas/naming.py`
- Test: `tests/test_nas_naming.py`

**Interfaces:**
- Produces: `parse_clip_time(rel_path: str, patterns: List[str], mtime: float) -> Tuple[datetime, str]` (두 번째는 `"pattern"|"mtime"`) · `output_stem(dt: datetime) -> str` (`"%Y%m%d_%H%M%S"`) · `output_dir(results_dir: Path, rel_path: str) -> Path` · `unique_stem(directory: Path, stem: str, taken: Iterable[str] = ()) -> str`

- [ ] **Step 1: 실패 테스트 작성**
  - `test_p4_layout`: `"P4_98a31681a504/2026-11-01/185311_trigger.mp4"` → `datetime(2026,11,1,18,53,11)`, `"pattern"`
  - `test_cam01_layout`: `"cam01/2026/08/02/cam01_20260802_195025.mp4"` → `2026-08-02 19:50:25`
  - `test_fallback_to_mtime`: `"P4_x/clip.mp4"` → `datetime.fromtimestamp(mtime)`, `"mtime"`
  - `test_output_dir_mirrors_tree`: `output_dir(Path("/r"), "P4_a/2026-11-01/185311_trigger.mp4") == Path("/r/P4_a/2026-11-01")`
  - `test_collision_appends_suffix`: 디렉터리에 `20261101_185311.mp4` 존재 → `"20261101_185311_1"`; `taken={"20261101_185311_1"}`이면 `_2`
- [ ] **Step 2~4**: 실패 확인 → 구현 (spec §8 `name_patterns`, `re.search`, 날짜는 `-` 제거 후 `%Y%m%d`) → 통과 확인. `unique_stem`은 디렉터리에 `stem.*`이 하나라도 있으면 충돌로 본다.

### Task 6: scanner — 트리 스캔·필터·NFC

**Files:**
- Create: `lumipet_nas/scanner.py`
- Test: `tests/test_nas_scanner.py`

**Interfaces:**
- Produces: `@dataclass(frozen=True) FileEntry(key: str, raw_path: str, size: int, mtime: float)` (key = NFC 상대경로, `/` 구분) · `class ScanError(Exception)` · `scan_tree(root: Path, extensions: List[str], ignore: List[str], include: List[str] = ["**"], exclude: List[str] = []) -> List[FileEntry]` · `registry_label(key: str) -> Optional[str]` (첫 경로 요소, 루트 직속 파일이면 None)

- [ ] **Step 1: 실패 테스트 작성**
  - `test_scan_missing_root_raises`: 없는 루트 → `ScanError`
  - `test_ignore_patterns`: `.DS_Store`, `._a.jpg`, `@eaDir/x.jpg`, `#recycle/y.jpg` 제외
  - `test_extension_filter_case_insensitive`: `A.JPG` 포함, `a.txt` 제외
  - `test_include_exclude_globs`: `P4_x/2026-11-01/a.mp4` 포함, `cam01/2026/08/02/b.mp4` 제외 (include `["P4_*/**"]`, exclude `["cam01/**"]`), 깊이 무관
  - `test_label_is_nfc_normalized`: `unicodedata.normalize("NFD","연이")` 폴더 → key가 NFC `"연이/1.jpg"`
  - `test_raw_path_kept_for_io`: `raw_path`로 `open()` 가능
  - `test_registry_label`: `"연이/1.jpg"` → `"연이"`, `"1.jpg"` → None
- [ ] **Step 2~4**: `os.walk`로 순회, ignore는 경로 요소마다 `fnmatch`로 걸러 디렉터리 진입 자체를 막는다. include/exclude는 key에 `PurePosixPath.full_match`가 3.13 전용이므로 `fnmatch`(`**`는 `*`로도 다단계 매칭됨)로 판정. 루트 `os.scandir` 실패도 `ScanError`.

### Task 7: ledger — 안정화·diff·큐

**Files:**
- Create: `lumipet_nas/ledger.py`
- Test: `tests/test_nas_ledger.py`

**Interfaces:**
- Consumes: `FileEntry`
- Produces:
  - `Ledger(path: Path)` — 테이블 `seen(scope, key, size, mtime, since)`, `registry(db_name, key, raw_path, label, hash, status)`, `clips(key, raw_path, mtime, status, attempts, last_error, output_stem, updated_at)`
  - `Ledger.stable(scope: str, entries: List[FileEntry], stable_s: float, now: float) -> List[FileEntry]` — 사라진 key의 seen 행은 삭제
  - `@dataclass RegistryDiff(added: List[Tuple[FileEntry, str]], deleted: List[RegistryRow], changed: List[Tuple[RegistryRow, FileEntry, str]], moved: List[Tuple[RegistryRow, FileEntry]])` (str = hash)
  - `@dataclass RegistryRow(key, raw_path, label, hash, status)`
  - `Ledger.registry_diff(db_name: str, entries: List[FileEntry], hasher: Callable[[str], str]) -> RegistryDiff` — 해시는 신규·크기/mtime 변경 항목만 계산
  - `Ledger.registry_set(db_name, key, raw_path, label, hash, status)` / `registry_remove(db_name, key)` / `registry_count(db_name, status="registered") -> int`
  - `Ledger.enqueue_clips(entries: List[FileEntry]) -> int` (새 key만 `pending`)
  - `Ledger.next_clip() -> Optional[ClipRow]` (pending 중 mtime 오름차순 1개, 꺼내며 `processing`으로)
  - `Ledger.mark_clip(key, status, error: Optional[str]=None, output_stem: Optional[str]=None)` — `status="retry"`면 attempts+1 후 `max_attempts` 미만이면 pending, 아니면 failed (max_attempts는 생성자 인자)
  - `Ledger.reset_inflight() -> List[str]` (processing → pending, 키 반환)
  - `Ledger.clips_by_status(status) -> List[ClipRow]` · `Ledger.status_counts() -> Dict[str, int]` · `Ledger.retry_failed() -> int`
  - `@dataclass ClipRow(key, raw_path, mtime, status, attempts, last_error, output_stem)`

- [ ] **Step 1: 실패 테스트 작성**
  - `test_new_file_stable_after_window`: now=0 → `[]`, now=11(stable_s=10) → 포함
  - `test_growing_file_not_stable`: size 바뀌면 since 재설정
  - `test_diff_added_deleted_changed`
  - `test_diff_detects_move_by_hash`: 삭제 key와 추가 key 해시 동일 → `moved`, added/deleted에서 빠짐
  - `test_diff_scoped_by_db_name`: `"ci_15"`에 등록된 key가 `"ci_16"`에선 added
  - `test_queue_oldest_first_and_processing`
  - `test_retry_until_failed`: max_attempts=3, retry 3회 → failed
  - `test_reset_inflight_returns_to_pending`
  - `test_enqueue_idempotent`
  - `test_retry_reuses_stem`: `mark_clip(key, "retry", output_stem="20261101_185311_1")` 후 `next_clip().output_stem == "20261101_185311_1"`
  - `test_next_clip_atomic`: `next_clip()` 두 번 → 서로 다른 key (같은 행을 두 번 꺼내지 않음)
- [ ] **Step 2~4**: 실패 확인 → 구현(sqlite3, 표준 라이브러리만) → 통과 확인

### Task 8: registry_sync — 정책·가드

**Files:**
- Create: `lumipet_nas/registry_sync.py`, `tests/nas_fakes.py` (`FakeReID`: Task 2·3 메서드 시그니처를 기록형으로 구현)
- Test: `tests/test_nas_registry_sync.py`

**Interfaces:**
- Consumes: Task 2 `ReID` 메서드, Task 6 `registry_label`, Task 7 `Ledger`/`RegistryDiff`
- Produces: `@dataclass SyncResult(registered: int, rejected: int, duplicate: int, deleted: int, moved: int, held_deletes: int, changed_db: bool)` · `RegistrySync(reid, ledger: Ledger, db_name: str, policy: str, max_delete_ratio: float, guard_min_count: int)` · `RegistrySync.apply(diff: RegistryDiff, force_delete: bool = False) -> SyncResult`

- [ ] **Step 1: 실패 테스트 작성**
  - `test_added_grouped_by_label`: `연이/1.jpg`, `연이/2.jpg`, `탄이/1.jpg` → `register_files`가 라벨별 2회 호출, 원장 status 반영
  - `test_root_file_ignored`: `1.jpg`(라벨 없음) → 호출 없음, 경고 로그
  - `test_cascade_delete`: `delete_image(raw_path)` 호출, 원장 행 제거, `changed_db=True`
  - `test_no_action_keeps_db`: 삭제 시 `delete_image` 미호출, 원장 행만 제거
  - `test_cascade_changed_deletes_then_registers` / `test_no_action_changed_registers_only`
  - `test_cascade_move`: `move_image(old_raw, new_raw, new_label)`
  - `test_no_action_move_marks_duplicate`
  - `test_guard_blocks_mass_delete`: registered 10, 삭제 4(40%) → `held_deletes == 4`, `delete_image` 미호출, 원장 유지; `force_delete=True`면 실행
  - `test_guard_inactive_below_min_count`: registered 3, 삭제 2 → 실행
  - `test_rejected_rows_deleted_without_db_call`: status rejected 행 삭제 → `delete_image` 미호출
- [ ] **Step 2~4**: 실패 확인 → 구현 → 통과 확인. 가드 비율 = `len(deleted 중 registered) / registry_count(db_name)`.

### Task 9: db_mirror — 원자 교체·복원

**Files:**
- Create: `lumipet_nas/db_mirror.py`
- Test: `tests/test_nas_db_mirror.py`

**Interfaces:**
- Produces: `push(local_db: Path, nas_db: Path) -> None` (sqlite3 `Connection.backup` → `nas_db.with_name("." + name + ".tmp")` → `os.replace`) · `restore_if_missing(local_db: Path, nas_db: Path) -> bool`

- [ ] **Step 1: 실패 테스트 작성**
  - `test_push_creates_consistent_copy`: 사본에서 `SELECT count(*)` 일치, tmp 파일 남지 않음
  - `test_push_creates_parent_dir`
  - `test_push_failure_leaves_previous_copy`: `os.replace`를 monkeypatch로 예외 → 기존 사본 내용 유지, tmp 정리, 예외 전파
  - `test_restore_only_when_local_missing`: 로컬 있으면 False·불변, 없으면 True·복사, NAS도 없으면 False
- [ ] **Step 2~4**

### Task 10: clip_report — CSV·메타

**Files:**
- Create: `lumipet_nas/clip_report.py`
- Test: `tests/test_nas_clip_report.py`

**Interfaces:**
- Consumes: Task 3 `Results` (boxes, match_results, track_states, matched_now)
- Produces: `FRAME_COLUMNS`, `SUMMARY_COLUMNS` (spec §6.1 순서 그대로) · `class FrameCollector(fps: float, video_start: datetime)` — `__call__(idx: int, total: int, res: Results)` (BasePredictor `on_frame` 시그니처, idx는 1부터), `.rows: List[dict]` · `summarize(rows: List[dict], video_start: datetime) -> List[dict]` · `write_csv(path: Path, columns: List[str], rows: List[dict]) -> None` (UTF-8 BOM 없이, 헤더 항상) · `write_meta(path: Path, meta: dict) -> None` (ensure_ascii=False, indent=2)

- [ ] **Step 1: 실패 테스트 작성** — `Results`/`BBox`/`MatchResult` 실제 타입으로 프레임 3개 구성
  - `test_frame_rows_columns_and_time`: fps=10, 2번째 프레임 `video_ms == 100`, `wall_time == (start+0.1s).isoformat()`
  - `test_summary_majority_label`: 트랙 1이 연이 2프레임·Unknown 1프레임 → `cat_id="연이"`, `vote_share≈0.667`, `n_frames=3`, `final_state`는 마지막 행 값
  - `test_summary_all_unknown`: `cat_id="Unknown"`, `is_known=False`
  - `test_box_without_track_grouped_minus_one`
  - `test_empty_video_writes_headers_only`: `rows=[]` → CSV 2개 모두 헤더 1줄
  - `test_korean_label_roundtrip`: 쓰고 `csv.DictReader`로 읽어 `"연이"` 일치
- [ ] **Step 2~4**

### Task 11: clip_processor — 영상 1개 처리

**Files:**
- Create: `lumipet_nas/clip_processor.py`
- Test: `tests/test_nas_clip_processor.py`

**Interfaces:**
- Consumes: Task 5 naming, Task 7 `ClipRow`/`Ledger.mark_clip`, Task 10 report, `FakeReID.predict(source, save_path, on_frame)`
- Produces: `ClipProcessor(reid, settings: Settings, ledger: Ledger)` · `ClipProcessor.process(clip: ClipRow) -> str` (최종 status: `"done"|"outbox"|"pending"|"failed"|"gone"|"skipped"`) · `ClipProcessor.flush_outbox() -> int` (NAS로 옮긴 영상 수) · `ClipProcessor.discard_outbox(key: str) -> None`
- outbox 배치: `state_dir/outbox/<rel_dir>/<stem>.*` → `results_dir/<rel_dir>/`. 파일마다 대상 폴더에 `.<이름>.tmp`로 `shutil.copy2` → `os.replace` → outbox 원본 삭제. **`_meta.json`은 마지막.** 대상에 이미 있고 outbox에 없는 파일은 건너뜀. 전부 성공 시 `done`
- stem: `clip.output_stem`이 있으면 재사용, 없으면 `unique_stem`으로 정해 처리 시작 시 원장에 저장

- [ ] **Step 1: 실패 테스트 작성** — 실제 짧은 mp4를 `cv2.VideoWriter`로 `tmp_path`에 생성(10프레임), `FakeReID.predict`는 `on_frame`을 프레임 수만큼 호출하고 `save_path`에 빈 파일 생성
  - `test_process_writes_four_files_to_results`: `results_dir/P4_a/2026-11-01/20261101_185311.{mp4,csv}`, `_frames.csv`, `_meta.json` 존재, status `done`, meta `time_source == "pattern"`, `fps`·`n_frames` 기록
  - `test_missing_source_marks_gone`
  - `test_unreadable_video_retries`: 0바이트 mp4 → status `pending`, attempts 1
  - `test_cuda_oom_retries_and_empties_cache`: `predict`가 `torch.cuda.OutOfMemoryError` → `pending`, `torch.cuda.empty_cache` 호출(monkeypatch)
  - `test_nas_write_failure_keeps_outbox`: `results_dir`를 쓰기 불가로(monkeypatch `shutil.move` 예외) → status `outbox`, outbox 파일 유지; 이후 `flush_outbox()` 성공 시 `done`
  - `test_low_disk_skips`: `shutil.disk_usage` monkeypatch로 free < `min_free_gb` → `skipped`, 원장은 `pending`으로 되돌림
  - `test_collision_with_existing_result`: 결과 폴더에 같은 stem 존재 → `_1` 사용
  - `test_meta_written_last`: `os.replace` 호출 순서 기록 → 마지막 대상이 `_meta.json`
  - `test_flush_resumes_partial_move`: mp4·csv만 NAS에 옮겨진 상태(outbox에 나머지)에서 `flush_outbox()` → 4종 완성, 중복 없음
  - `test_no_tmp_left_on_nas`: 성공 후 결과 폴더에 `.*.tmp` 없음
  - `test_retry_keeps_same_stem`: 1차 실패 후 재처리 → 결과 stem이 1차에 정한 값과 동일
- [ ] **Step 2~4**: fps·해상도·프레임 수는 `cv2.VideoCapture`로 먼저 열어 확인(열기 실패·0프레임 → retry). 출력 fourcc·확장자는 `settings.output`. `reid.cfg`에서 meta의 가중치·임계값을 읽는다.

### Task 12: health — NAS 헬스체크

**Files:**
- Create: `lumipet_nas/health.py`
- Test: `tests/test_nas_health.py`

**Interfaces:**
- Produces: `@dataclass HealthResult(ok: bool, reason: str)` · `check(settings: Settings, mounts_file: str = "/proc/mounts", connect=socket.create_connection) -> HealthResult` · `class HealthMonitor(warn_after: int)` — `.observe(result) -> None` (연속 실패 `warn_after`회부터 warning, 실패 후 첫 성공에 info "recovered")

- [ ] **Step 1: 실패 테스트 작성**
  - `test_tcp_failure`: `connect`가 `OSError` → `ok=False`, reason에 `"tcp"`
  - `test_not_cifs_mount`: mounts 파일에 대상이 `autofs`만 → `ok=False`, `"mount"`
  - `test_missing_dir`: registry_dir 없음 → `"dir"`
  - `test_all_ok`: 가짜 mounts에 `//192.168.50.201/cat-reid <mp> cifs ...` 줄
  - `test_monitor_warns_after_threshold_and_recovers` (`caplog`)
- [ ] **Step 2~4**: 확인 순서 tcp → mount(`settings.nas.mount_points` 각각이 fstype `cifs`로 존재) → dir(`registry_dir`, `results_dir`의 부모, `clips_dir`). TCP 실패 시 이후 단계는 파일 시스템을 건드리지 않는다.

### Task 13: service + CLI

**Files:**
- Create: `lumipet_nas/service.py`, `lumipet_nas/cli.py`
- Test: `tests/test_nas_service.py`

**Interfaces:**
- Consumes: Task 4~12 전부
- Produces:
  - `Service(settings: Settings, reid_factory: Callable[[], Any], health_fn=health.check)`
  - `Service.startup() -> None` — `require_gpu`면 `torch.cuda.is_available()` 거짓일 때 `RuntimeError`; `db_mirror.restore_if_missing`; `ledger.reset_inflight()` + 각 key `discard_outbox`
  - `Service.run_cycle(force_delete: bool = False) -> Dict[str, Any]` — spec §3.1 순서. 반환: `{"health": bool, "sync": SyncResult|None, "clip": status|None, "pending": int}`
  - `Service.run_forever(stop: threading.Event) -> None` — pending>0이면 sleep 생략, SIGTERM/SIGINT → stop
  - `acquire_lock(path: Path) -> IO` (`fcntl.flock(LOCK_EX|LOCK_NB)`, 실패 시 `RuntimeError("already running")`)
  - CLI `lumipet-nas run | once [--force-delete] | status | retry` (`argparse`; `status`는 `ledger.status_counts()`와 failed 목록 출력, 모델 로드 없음)
- ReID 생성: `ReID(settings.lumipet.config, db_path=str(local_db), **settings.lumipet.overrides)`; `db_name` = 로컬 DB stem

- [ ] **Step 1: 실패 테스트 작성** — `FakeReID`, `tmp_path`에 가짜 registry·clips 트리, `health_fn`은 람다
  - `test_unhealthy_cycle_touches_nothing`: health 실패 → 스캔·sync·clip 미실행
  - `test_registry_change_reloads_and_pushes`: 사진 추가 2사이클(안정화) → `reid.reload` 호출, NAS 사본 파일 생성
  - `test_registry_before_clip`: 같은 사이클에 사진·영상 → 호출 순서 register → predict
  - `test_one_clip_per_cycle`: 영상 2개 → 사이클당 predict 1회, `pending` 카운트 감소
  - `test_scan_error_aborts_cycle_without_deletes`: registry 루트 삭제 → `delete_image` 미호출
  - `test_require_gpu_refuses`: `torch.cuda.is_available` → False monkeypatch → `startup()` RuntimeError
  - `test_startup_resets_inflight`
  - `test_lock_prevents_second_instance`
  - `test_cli_status_runs_without_model` (`reid_factory` 미호출)
- [ ] **Step 2~4**

### Task 14: systemd 유닛·문서·스모크 런 (TDD 제외 — 사전 합의 항목)

**Files:**
- Create: `lumipet_nas/deploy/lumipet-nas.service`
- Modify: `README.md` (NAS 서비스 절: 설치 `pip install -e ".[nas]"`, 설정 키, CLI, 유닛 등록 명령)

- [ ] **Step 1: 유닛 작성** — `[Unit] After=network-online.target remote-fs.target`, `RequiresMountsFor=/mnt/nas/cat-reid /mnt/nas/cam-clips`; `[Service] User=eins`, `WorkingDirectory=<repo>`, `ExecStart=<repo>/.venv/bin/lumipet-nas run`, `Restart=on-failure`, `RestartSec=30`. 등록·시작은 사용자가 수행.
- [ ] **Step 2: 전체 테스트** — `.venv/bin/python -m pytest -q` → 실패 0, 수집 수 = 244 + 신규
- [ ] **Step 3: 스모크 — 영상** — `.venv/bin/lumipet-nas once`를 안정화 대기 포함 3회 → `results/P4_98a31681a504/2026-11-01/`에 2개 영상의 4종 산출물, 영상 재생·CSV 내용 확인, `cam01` 미처리 확인
- [ ] **Step 4: 스모크 — registry** — `registry/_test_cat/`에 기존 데이터셋 사진 4장 복사 → once → `lumipet-nas status`·DB 행 확인 / 폴더명을 `_test_cat2`로 변경 → once → 라벨 이동 확인 / 폴더 삭제 → once → DB에서 제거 확인 / NAS `embeddings/ci_15.db` 사본 갱신 확인
- [ ] **Step 5: 정리 보고** — 테스트 출력, 스모크 산출물 경로, 처리 시간·메모리 관찰값, `git status` 보고
