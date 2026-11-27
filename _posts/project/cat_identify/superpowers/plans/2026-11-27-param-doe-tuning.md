# 영상 기반 추론 파라미터 튜닝 (lumipet-tune) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 사용자가 지정한 영상 · 인자로 실험계획법(선별 → 영향력 → 상호작용 → 반응표면 최적화 → 검증)을 실행하고, 그림 · 표 · 해석 문장 · Minitab CSV 를 내는 `lumipet-tune` 패키지를 만든다.

**Architecture:** 별도 패키지 `lumipet_tune/`. 실행은 실제 `ReID` 파이프라인을 바깥에서 호출하고(모델 1회 로드, 실행마다 예측기 · 트래커 · 개체별 임계값만 교체), 채점은 `lumipet_nas.clip_report` 의 `FrameCollector`/`summarize` 를 그대로 쓴다. 분모 T 는 `yolo26x` 기준 검출로 영상마다 한 번 고정한다. 순수 함수(설계 · 채점 · 분석 · 판정)와 GPU 경로(runner · presence 검출)를 분리해 앞쪽만 TDD 한다.

**Tech Stack:** Python ≥3.10, pyDOE3, statsmodels, pandas, matplotlib, numpy/scipy, ultralytics 8.4, PyYAML. 선택: optuna.

**Spec:** `dev/specs/2026-11-27-param-doe-tuning.md` (실행자는 이 문서와 함께 읽는다. §번호는 스펙의 절)

## Global Constraints

- 프로덕션 코드(`lumipet/`, `lumipet_nas/`) 동작 변경 금지. 수정 허용 파일은 `pyproject.toml` 하나.
- 새 의존성은 `[project.optional-dependencies] tune = ["pyDOE3", "statsmodels", "pandas", "matplotlib"]`, `tune-bo = ["optuna"]` 에만. `lumipet` 추론 경로에서 import 되면 안 된다 (`tests/test_dependency_isolation.py` 방식).
- 콘솔 명령 `lumipet-tune = "lumipet_tune.cli:main"`. 패키지 데이터 `lumipet_tune = ["cfg/*.yaml"]`.
- 산출물 루트 `results/tune/<name>/`. 저장소 안에 임시 파일을 만들지 않는다 (테스트는 `tmp_path`).
- DB 에 쓰지 않는다. 개체별 임계값은 메모리에서만 다시 계산한다 (§3).
- 반응 정의 · 분모 T · 오기록 우선 규칙은 §4.3 그대로. 기본값: 기준 검출 `yolo26x.pt`, `conf 0.15`, cat 클래스 15, `fill_gap_s 1.0`, `min_segment_s 0.5`. 짧은 영상 경고 T < 10초.
- 만족도 기본값: `mis_rate` target 0 / upper 0.05, `miss_rate` target 0 / upper 0.20, importance 1 : 1.
- 검증 기본값: `reproduce_pp 2`, `noninferior_pp 1`, `improve_pp 1`, `worst_video_pp 5`, `robust_ratio 0.9`, 견고성 반경 인자 범위의 ±10%.
- 판정 어휘는 `active` / `undetermined` / `video_dependent` 세 가지뿐. "no effect" 류 표현 금지 (§6.1).
- 중심점 반복은 결정성 점검에만 쓰고 오차항에 넣지 않는다. 고전적 적합결여 검정 구현 금지 (§5.2).
- 테스트: `.venv/bin/python -m pytest -q`. 착수 시 그린 베이스라인 **392 passed** (2026-11-27 측정).
- 커밋: 태스크마다, Conventional Commits, 스코프 `tune` (첫 태스크는 `build(tune)`). 끝에 `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. push 금지.

## Review Focus

1. **트래커 상태가 실행 · 영상 사이에 새는 것** — ultralytics `on_predict_start` 는 `persist=True` 면 기존 `predictor.trackers` 를 재사용한다(8.4.121 확인). 실행마다 트래커 YAML 을 바꿔도 반영되지 않고 이전 영상 트랙이 이어진다 → Task 6 에서 `reset_tracker` 단위 테스트 + Task 12 스모크에서 "트래커 수치를 바꾸면 `n_records` 가 달라지고, 같은 설정 2회는 동일" 확인.
2. **개체별 임계값 덮어쓰기 순서** — `ReIdPredictor.__init__` 가 DB 저장값을 매처에 넣으므로, 재계산값은 **예측기 생성 뒤에** 넣어야 한다 → Task 6 테스트가 순서를 고정한다.
3. **정답 라벨이 DB 에 없는 영상** (오타 등) — 모든 기록이 오기록 또는 미인식으로 집계되어 조용히 결과를 오염시킨다 → Task 1 검증에서 `cat` 이 DB 라벨 목록에 없으면 오류.
4. **기준 검출 구간이 비어 있는 영상** (T = 0) — 비율이 0/0 이 된다 → Task 4 에서 T = 0 영상은 `ScoreError`, Task 12 `check` 가 해당 영상을 지목해 중단.
5. **중단 후 재개 시 설정이 바뀐 경우** — 같은 run_id 로 다른 인자 값이 이어 붙으면 분석이 뒤섞인다 → Task 6 `runs.csv` 재개는 (run_id, video, settings_hash) 일치일 때만 건너뛰고, 불일치면 오류.

---

## File Structure

```
lumipet_tune/
├── __init__.py
├── cli.py            # 하위 명령 디스패치 (Task 12)
├── config.py         # tune.yaml 로드 · 검증 · 파생 인자 · 수준 변환 (Task 1)
├── cfg/template.yaml # init 이 복사하는 주석 달린 템플릿 (Task 1)
├── design.py         # 설계 생성 · 무작위화 · 별칭 (Task 2)
├── presence.py       # 기준 검출 · 구간화 · 확인 시트 (Task 3)
├── scoring.py        # 요약 + T → 반응 · 건수 · 군집 SE (Task 4)
├── thresholds.py     # 개체별 임계값 메모리 재계산 (Task 5)
├── runner.py         # 실행 1회 · runs.csv 누적/재개 (Task 6)
├── effects.py        # 주효과 · 영상 간 검정 · 이질성 · Lenth · 판정 (Task 7)
├── interactions.py   # 2요인 상호작용 · 인자×영상 행렬 · 다음 단계 후보 (Task 8)
├── surface.py        # 반응표면 · 만족도 · 파레토 · 추천 (Task 9)
├── verify.py         # 검증 기준 판정 (Task 10)
├── report/
│   ├── __init__.py
│   ├── figures.py    # matplotlib 그림 (Task 11)
│   ├── text.py       # 해석 문장 (Task 11)
│   ├── minitab.py    # 워크시트 CSV (Task 11)
│   └── html.py       # report.html 조립 (Task 11)
└── stages.py         # 단계별 오케스트레이션 (Task 12)
tests/tune/           # 태스크별 test_*.py
docs/tune.md          # 사용 가이드 (Task 13)
```

---

### Task 1: 패키지 골격 · `tune.yaml` 설정

**Files:**
- Modify: `pyproject.toml` (extras `tune`, `tune-bo`, scripts, package-data)
- Create: `lumipet_tune/__init__.py`, `lumipet_tune/config.py`, `lumipet_tune/cfg/template.yaml`, `tests/tune/__init__.py`, `tests/tune/test_config.py`

**Interfaces:**
- Produces:
  - `@dataclass Factor(name: str, type: Literal["float","int","cat"], low, center, high, levels: list | None)`
  - `@dataclass Video(path: str, cat: str, split: Literal["tune","confirm"], present: list[tuple[float,float]] | None)`
  - `@dataclass Response(name: str, goal: str, target: float, upper: float, importance: float)`
  - `@dataclass TuneConfig(name, fixed: dict, videos: list[Video], presence: dict, factors: dict[str, Factor], derived: dict[str, str], responses: dict[str, Response], design: dict, criteria: dict, run_root: Path)`
  - `load_tune_config(path: str | Path) -> TuneConfig` — 기본값 병합(Global Constraints 값), 검증 실패 시 `TuneConfigError`
  - `TuneConfig.resolve(coded: dict[str, float]) -> dict[str, Any]` — 코드값(−1…+1) → 실제 값, int 반올림, cat 은 −1→levels[0] / +1→levels[1], 이어서 `derived` 식 평가해 최종 설정 dict (팩터명 `gap_*` 는 결과 dict 에서 제거)
  - `check_db_labels(cfg: TuneConfig, labels: set[str]) -> None` (Review Focus 3)
  - `write_template(dest: Path) -> None`

- [ ] **Step 1: 실패 테스트 작성** — `tests/tune/test_config.py`
  - `test_defaults_filled`: 최소 YAML(이름 · 영상 1 · 인자 1) → `responses["mis_rate"].upper == 0.05`, `responses["miss_rate"].upper == 0.20`, `criteria["robust_ratio"] == 0.9`, `presence["weights"] == "yolo26x.pt"`, `presence["conf"] == 0.15`
  - `test_resolve_int_rounding_and_cat`: `vote_window {int, 2,5,9}` 코드 0.5 → `7`; cat `[False, True]` 코드 +1 → `True`
  - `test_resolve_derived_state_thresholds`: lock 0.85, gap_lc 0.15, gap_ch 0.15 → `threshold_candidate == 0.70`, `threshold_hysteresis == 0.55` (`pytest.approx`), 결과에 `gap_lock_candidate` 키 없음
  - `test_unread_key_rejected`: 인자 `k` 또는 `threshold` → `TuneConfigError` (메시지에 이유 포함: §5.3 제외 표)
  - `test_unknown_key_rejected`: `Config` 에 없는 키 → `TuneConfigError`
  - `test_order_violation_rejected`: 어떤 코너(모든 ±1 조합)에서 `hysteresis >= candidate` 가 되면 `TuneConfigError`
  - `test_low_center_high_order`: `low > high` → 오류
  - `test_db_label_missing`: `check_db_labels(cfg, {"lulu"})` 에 `cat: momo` → `TuneConfigError`
  - `test_template_loads`: `write_template(tmp)` 결과를 `load_tune_config` 가 읽는다 (영상 경로는 존재 검사하지 않는 설정이어야 함 → 존재 검사는 Task 12 `check` 에서)

- [ ] **Step 2: 실행해 실패 확인** — `.venv/bin/python -m pytest tests/tune/test_config.py -q` → ImportError

- [ ] **Step 3: 구현** — 허용 인자 키 = `lumipet.core.config.Config` 필드 ∪ 트래커 키(`track_buffer`, `new_track_thresh`, `match_thresh`, 그 밖 fasttrack.yaml 키) ∪ `min_bbox` ∪ `gap_*`. 금지 키와 이유: `threshold`(개체별 임계값이 덮음), `k`(최근접 1개), `faiss_*`/`matcher_index_type`(속도 인자). `min_bbox` 는 resolve 에서 `min_bbox_width`·`min_bbox_height` 둘로 편다. 파생 식은 `ast` 로 이름 · 숫자 · `+ - * /` 만 허용해 평가(`eval` 금지). 템플릿은 스펙 §8.3 예시 + §5.3 후보 16개를 주석으로.

- [ ] **Step 4: pyproject 수정** — extras/scripts/package-data 추가 후 `.venv/bin/pip install -e ".[tune]"`. 확인: `.venv/bin/lumipet-tune --help` 는 Task 12 전이라 실패해도 됨, `python -c "import pyDOE3, statsmodels"` 성공.

- [ ] **Step 5: 통과 확인** — 위 테스트 PASS, 전체 `pytest -q` 392 + 신규 통과

- [ ] **Step 6: 커밋** — `build(tune): scaffold lumipet_tune package and tune.yaml config`

---

### Task 2: 설계 생성

**Files:**
- Create: `lumipet_tune/design.py`, `tests/tune/test_design.py`

**Interfaces:**
- Produces:
  - `@dataclass Design(kind: str, factors: list[str], coded: pd.DataFrame, center_points: int)` — `coded` 열: `StdOrder, RunOrder, CenterPt, run_id` + 인자(코드값). `CenterPt`: 1=요인점, 0=중심, −1=축점(Minitab 규약)
  - `screening_design(factors: list[str], kind: str = "auto", center_points: int = 3, seed: int = 0) -> Design` — kind ∈ `auto | full | res3 | pb | res4 | res5`. auto: k ≤ 5 → full, 그 외 → res4
  - `full_factorial(factors, center_points, seed) -> Design`
  - `foldover(design: Design, seed) -> Design` (3단계 m ≥ 5 용)
  - `rsm_design(factors: list[str], kind: Literal["ccf","bbd"] = "ccf", center_points: int = 3, seed: int = 0) -> Design`
  - `lhs_design(factors, n: int, seed) -> Design` (코드값 −1…+1 연속)
  - `oat_design(factors) -> Design` — 중심 1 + 인자별 ±1 (2k+1 행)
  - `alias_chains(design: Design, max_order: int = 2) -> list[list[str]]` — 완전 별칭(|상관|=1) 묶음. 항 이름은 `"A"`, `"A:B"`
  - `run_ids` 형식: `"{stage}-{StdOrder:03d}"` (stage 는 호출자가 `Design.with_stage(stage)` 로 붙임)

- [ ] **Step 1: 실패 테스트 작성**
  - `test_res4_32_runs_for_16_factors`: 요인점 32행 + 중심 3 = 35행
  - `test_res4_main_effects_clear_of_2fi`: 요인점 행에서 모든 주효과 열과 모든 2요인 곱 열의 내적 == 0 (k = 7, 12, 16 파라미터화)
  - `test_res4_columns_orthogonal_balanced`: 주효과 열끼리 내적 0, 각 열 합 0
  - `test_full_factorial_small_k`: k=4 auto → 16 + 중심
  - `test_ccf_rows`: 3인자 → 요인 8 + 축 6 + 중심 3 = 17, 축점 값 ±1 (면중심)
  - `test_bbd_rows`: 3인자 → 12 + 중심 3
  - `test_randomization_reproducible`: 같은 seed → 같은 RunOrder, 다른 seed → 다름, StdOrder 는 불변
  - `test_alias_chains_res3_has_main_2fi`: res3 에서 주효과 하나 이상이 2FI 와 같은 사슬
  - `test_oat_rows`: k 인자 → 2k+1 행, 각 행에서 0 이 아닌 값 최대 1개

- [ ] **Step 2: 실패 확인**

- [ ] **Step 3: 구현** — Res IV 는 **폴드오버 구성**: N/2 행 Res III(`pyDOE3.pbdesign` 또는 2^(p−1) 기반 fracfact)에서 k−1 열을 취해 원 행 + 부호 반전 행을 쌓고, k 번째 열 = [+1…, −1…]. N = 32 고정 상한(k ≤ 16), k ≤ 8 이면 N = 16. k > 16 → `ValueError("Res IV 32회는 16인자까지")`. full/res5 는 `pyDOE3.fracfact`/`ff2n`, CCF 는 `ccdesign(face="ccf")`, BBD 는 `bbdesign`. 중심점 행은 `pyDOE3` 가 넣은 것을 지우고 `center_points` 만큼 직접 추가. RunOrder 는 `np.random.default_rng(seed).permutation`.

- [ ] **Step 4: 통과 확인** · **Step 5: 커밋** — `feat(tune): generate screening, factorial and response-surface designs`

---

### Task 3: 기준 검출 · 등장 구간

**Files:**
- Create: `lumipet_tune/presence.py`, `tests/tune/test_presence.py`

**Interfaces:**
- Produces:
  - `intervals_from_hits(hits: np.ndarray[bool], fps: float, fill_gap_s: float, min_segment_s: float) -> list[tuple[int,int]]` — 프레임 구간 [start, end) 목록
  - `@dataclass Presence(video: str, fps: float, n_frames: int, intervals: list[tuple[int,int]], source: Literal["auto","manual"], settings_hash: str)`; `.mask() -> np.ndarray[bool]` (길이 n_frames), `.T_frames -> int`, `.T_seconds -> float`
  - `detect_presence(video: Video, settings: dict) -> Presence` — `video.present` 가 있으면 초 → 프레임 변환해 `source="manual"`, 아니면 ultralytics `YOLO(settings["weights"])(stream=True, classes=[15], conf=settings["conf"], verbose=False)` 프레임 순회
  - `save_presence(p: Presence, path) / load_presence(path) -> Presence` (JSON)
  - `contact_sheet(p: Presence, video_path: str, out_png: Path, per_segment: int = 3) -> None`

- [ ] **Step 1: 실패 테스트 작성** (fps 10 기준)
  - `test_fill_short_gap`: hits 0–19 참, 20–24 거짓(0.5초), 25–39 참 → `[(0,40)]`
  - `test_keep_long_gap`: 끊김 15프레임(1.5초) → 두 구간
  - `test_drop_short_segment`: 단독 3프레임(0.3초) 구간 버림
  - `test_fill_before_drop`: 짧은 조각 둘이 짧은 끊김으로 이어져 0.5초 이상이 되면 남는다 (채우기 먼저, 버리기 나중)
  - `test_manual_overrides`: `present=[[1.0, 2.5]]` → `intervals == [(10,25)]`, `source == "manual"`, 검출기 호출 안 함(monkeypatch 로 YOLO 가 불리면 실패)
  - `test_roundtrip_json`, `test_settings_hash_changes_with_conf`

- [ ] **Step 2–4: 실패 확인 · 구현 · 통과** — `contact_sheet` 는 상단 타임라인 띠(구간 색칠) + 구간별 균등 간격 대표 프레임 격자. 단위 테스트는 합성 3초 영상(`cv2.VideoWriter` 로 tmp 에 생성)으로 PNG 생성만 확인.

- [ ] **Step 5: 커밋** — `feat(tune): fix presence time T with a reference detector`

---

### Task 4: 채점

**Files:**
- Create: `lumipet_tune/scoring.py`, `tests/tune/test_scoring.py`

**Interfaces:**
- Consumes: `Presence` (Task 3), `FrameCollector.rows` 형식과 `summarize` (`lumipet_nas/clip_report.py`)
- Produces:
  - `@dataclass VideoScore` 필드: `T_frames, correct_frames, mis_frames, miss_unknown_frames, miss_undetected_frames, n_records, n_mis_records, n_unknown_records, n_detections, mis_records_outside, mis_rate, miss_rate, correct_rate, se_mis, se_miss`
  - `score_video(rows: list[dict], summary: list[dict], presence: Presence, truth: str) -> VideoScore` — T = 0 이면 `ScoreError`

- [ ] **Step 1: 실패 테스트 작성** (합성 rows/summary, T = 프레임 1–100)
  - `test_all_correct`: 트랙 1 이 1–100 모두 정답 → mis 0, miss 0
  - `test_undetected_counts_as_miss`: 트랙이 1–60 만 → `miss_undetected_frames == 40`, `miss_rate == 0.4`
  - `test_unknown_track`: 트랙 요약 `is_known=False` → 그 프레임은 `miss_unknown_frames`
  - `test_overlap_counted_once`: 트랙 1, 2 가 같은 프레임을 덮고 둘 다 정답 → correct 는 합집합
  - `test_correct_and_wrong_same_frame_is_mis`: 같은 프레임에 정답 · 오답 트랙 → mis
  - `test_outside_T_wrong_record`: T 밖(프레임 120–130)에만 있는 오답 트랙 → `mis_records_outside == 1`, `mis_rate` 불변
  - `test_rates_sum_to_one`
  - `test_zero_T_raises`
  - `test_cluster_se_zero_when_single_cluster_uniform`, `test_cluster_se_positive_with_mixed_tracks`

- [ ] **Step 2–4** — 프레임별 판정은 rows 의 `frame_idx` 와 summary 의 트랙 라벨로. 군집 SE(스펙 §11 위임 결정): 클러스터 = T 안의 각 트랙(겹치면 낮은 track_id 에 귀속) + 미검출 연속 구간 하나씩. 비율 추정량 선형화 `se = sqrt(n/(n-1) · Σ_c (y_c − r·t_c)^2) / T` (y_c = 클러스터의 해당 결과 프레임 수, t_c = 클러스터 프레임 수, n = 클러스터 수; n < 2 면 0).

- [ ] **Step 5: 커밋** — `feat(tune): score a clip against fixed presence time`

---

### Task 5: 개체별 임계값 메모리 재계산

**Files:**
- Create: `lumipet_tune/thresholds.py`, `tests/tune/test_thresholds.py`

**Interfaces:**
- Produces: `identity_thresholds(store: EmbeddingStore, model_name: str, inspector: RegistrationQualityInspector, ratio: float) -> dict[str, float]` — `ExtractorModel._evaluate_and_save_profile` 와 같은 SQL · `QualityMetrics` 구성 · `other_embeddings` 로 `inspector.evaluate_identity` 를 부르되 **저장하지 않는다**. `inspector.identity_threshold_ratio` 를 호출 동안만 바꾸고 원복. `report.threshold is None` 인 개체는 결과에서 뺀다.

- [ ] **Step 1: 실패 테스트** — `tests/test_identity_threshold.py` 의 `_unit` 방식으로 tmp DB 에 3개체 × 5장 합성 임베딩 등록
  - `test_matches_stored_profile`: 같은 ratio 로 `_evaluate_and_save_profile` 을 돌린 DB 의 `get_identity_thresholds()` 와 일치 (`approx 1e-6`)
  - `test_ratio_moves_threshold_monotonic`: ratio 0.2 < 0.8 이면 모든 개체에서 임계값도 작다
  - `test_does_not_write`: 호출 전후 `get_identity_thresholds()` 동일, 파일 mtime 동일
  - `test_inspector_ratio_restored`

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): recompute identity thresholds in memory`

---

### Task 6: 실행기 · `runs.csv`

**Files:**
- Create: `lumipet_tune/runner.py`, `tests/tune/test_runner.py`, `tests/tune/fakes.py`

**Interfaces:**
- Consumes: Task 1 `TuneConfig.resolve`, Task 3 `Presence`, Task 4 `score_video`, Task 5 `identity_thresholds`
- Produces:
  - `TRACKER_KEYS: set[str]` (fasttrack.yaml 키)
  - `split_settings(settings: dict) -> tuple[dict, dict, float | None]` → (Config 키, 트래커 키, `identity_threshold_ratio`)
  - `write_tracker_yaml(base: Path, overrides: dict, dest: Path) -> Path`
  - `reset_tracker(yolo) -> None` — `yolo.reset_callbacks()` 후 `yolo.predictor = None` (Review Focus 1)
  - `class Runner(reid, tune_cfg: TuneConfig, out_dir: Path)`:
    - `run(run_id: str, stage: str, settings: dict, videos: list[Video], presences: dict[str, Presence], run_order: int) -> list[dict]` — 영상마다: cfg 적용 → `reset_tracker(reid.detector.model)` → `pipeline.predictor = ReIdPredictor(...)` → **그 뒤** `matcher.set_identity_thresholds(identity_thresholds(...))` (Review Focus 2) → `reid.predict(source, on_frame=FrameCollector)` → `summarize` → `score_video` → 행 append. 원래 cfg 값은 실행 후 복원
    - `settings_hash(settings) -> str` (정렬된 JSON 의 sha1 앞 12자)
  - `runs.csv` 열: `run_id, stage, run_order, video, split, cat, settings_hash, <설정 키들>, <VideoScore 필드>, sec, weights_md5, db_md5, presence_hash, git_commit, timestamp`
  - `load_runs(path) -> pd.DataFrame`
  - 요약 원본: `summaries/<run_id>/<video_stem>.csv` (`write_csv(..., SUMMARY_COLUMNS, ...)`)

- [ ] **Step 1: 실패 테스트** — `tests/tune/fakes.py` 에 `FakeReID`(cfg=SimpleNamespace, detector.model 에 `reset_callbacks`/`predictor` 기록, predict 가 미리 정한 rows 를 on_frame 으로 흘림)
  - `test_split_settings`: `track_buffer` → 트래커, `identity_threshold_ratio` → 세 번째, `conf` → Config
  - `test_tracker_yaml_overrides`: 기본 `fasttrack.yaml` 을 읽어 `track_buffer: 30` 만 바뀐 파일
  - `test_reset_tracker_called_per_video`: 영상 2편 → `reset_callbacks` 2회, `predictor is None` 상태로 predict 진입
  - `test_thresholds_set_after_predictor_built`: 호출 순서 기록으로 `ReIdPredictor` 생성 → `set_identity_thresholds` 순
  - `test_cfg_restored_after_run`
  - `test_resume_skips_same_hash`, `test_resume_conflict_raises` (같은 run_id · video, 다른 hash → `RunConflictError`)
  - `test_rows_written_with_counts`: `runs.csv` 에 `T_frames`, `mis_frames` 등 건수 열 존재

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): run one design point through the real pipeline`

---

### Task 7: 주효과 · 영상 간 검정 · 이질성

**Files:**
- Create: `lumipet_tune/effects.py`, `tests/tune/test_effects.py`

**Interfaces:**
- Consumes: `runs.csv` DataFrame(Task 6), `Design.coded`(Task 2)
- Produces:
  - `per_video_effects(df, coded, response: str, terms: list[str]) -> pd.DataFrame` — 열 `term, video, effect, se_within` (요인점 행만. effect = high 평균 − low 평균 = 대비 c_r = ±2/N 의 합; `se_within = sqrt(Σ c_r² se_r²)`, se_r 는 `se_mis`/`se_miss`)
  - `summarize_effects(pv: pd.DataFrame) -> pd.DataFrame` — 열 스펙 §6.2 표 그대로: `term, effect, ci_low, ci_high, std_effect, contribution, p, p_holm, sign_agree, n_videos, I2, Q, effect_sd, lenth_active, verdict`
    - 평균 효과 t 검정 df = n_videos − 1, CI 는 t 분포
    - Cochran Q / I² 는 `se_within` 역분산 가중. `se_within` 이 전부 0 이면 I² = NaN 으로 두고 `effect_sd` 만
    - `contribution` = 영상 블록 제거 후 SS_term / SS_(전체 − 블록), 전 영상 평균 반응으로 계산
    - Lenth PSE 는 영상 평균 효과들에 대해, ME = t(0.975, m/3)·PSE
    - Holm 보정은 **반응 × 항 전체**에 대해 한 번 — 그래서 `summarize_effects` 는 여러 반응을 받는 `summarize_all(pvs: dict[str, DataFrame])` 로 감싼다
    - verdict: `p_holm < 0.05` 또는 `lenth_active` → `active`; 그중 `I2 ≥ 0.5` 또는 `sign_agree / n_videos < 0.75` → `video_dependent`; 나머지 `undetermined`
  - `half_normal_points(effects: pd.Series) -> pd.DataFrame` (그림용)
  - `center_curvature(df, coded, response) -> dict` — 요인점 평균 − 중심점 평균, 중심점 반복 범위(결정성 표시용)
  - `run_summary(df) -> pd.DataFrame` — 실행별 `mis_rate`·`miss_rate` 의 영상 **단순 평균**(주)과 `T_frames` 가중 평균(참고, 열 이름 `*_tw`) (§4.5). 테스트 `test_run_summary_simple_and_weighted`: 영상 2편(T 10 · 90, mis 0.5 · 0.0) → 단순 0.25, 가중 0.05

- [ ] **Step 1: 실패 테스트** — 합성: 8영상 × res4(7인자) 설계, 반응 = 0.10 + 0.05·A − 0.03·B + 영상 블록 + 작은 잡음
  - `test_recovers_known_effects`: A 효과 ≈ +0.10 (high−low = 2×0.05), B ≈ −0.06 (`abs=0.005`)
  - `test_verdicts`: A, B → `active`; C → `undetermined`
  - `test_video_dependent`: D 효과를 영상 절반 +0.08, 절반 −0.08 → 평균 ≈ 0 이지만 `video_dependent` 아님(비유의) / 영상 6 개 +0.1, 2 개 −0.02 로 바꾸면 `video_dependent`
  - `test_holm_monotone`: `p_holm ≥ p` 모든 행
  - `test_block_effect_removed`: 영상 블록만 크고 인자 효과 0 → 모든 항 `undetermined`, contribution 합이 블록을 포함하지 않음
  - `test_center_points_not_used_as_error`: 중심점 3개가 완전히 같아도 결과 SE 가 0 이 되지 않는다 (영상 간 변동에서 나옴)
  - `test_effect_matches_ols`: 영상별 effect == 그 영상 요인점에 대한 OLS 계수 × 2 (statsmodels 대조)

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): estimate main effects across videos with heterogeneity`

---

### Task 8: 상호작용 · 다음 단계 후보

**Files:**
- Create: `lumipet_tune/interactions.py`, `tests/tune/test_interactions.py`

**Interfaces:**
- Consumes: Task 7 `per_video_effects`, `summarize_all`; Task 2 `alias_chains`
- Produces:
  - `interaction_terms(factors: list[str]) -> list[str]` — `"A:B"` 형식 모든 쌍
  - `factor_video_matrix(pv: pd.DataFrame) -> pd.DataFrame` — 행 term, 열 video, 값 effect (히트맵용)
  - `chain_effects(df, coded, response, chains) -> pd.DataFrame` — 사슬별 대표 대비의 효과 · verdict (사슬 내 항을 구분하지 않음을 `members` 열로 명시)
  - `next_stage_candidates(main: pd.DataFrame, chains: pd.DataFrame, max_factors: int = 4) -> list[dict]` — `{"factor", "reason"}`; reason ∈ `active_main`, `video_dependent`, `strong_alias_chain`. 효과 계층은 정렬에만 쓴다: 주효과 active 우선, 같은 등급이면 |std_effect| 내림차순. 사슬 효과가 active 인데 구성 인자의 주효과가 undetermined 여도 후보에 넣는다

- [ ] **Step 1: 실패 테스트**
  - `test_full_factorial_interaction_recovered`: 2^3 × 8영상, 반응에 +0.04·A·B → `A:B` active, `A:C` undetermined
  - `test_alias_chain_promotes_weak_parents`: res4 에서 C·D 상호작용만 큼(주효과 0) → C, D 가 `strong_alias_chain` 으로 후보
  - `test_candidates_ordered_and_capped`
  - `test_factor_video_matrix_shape`

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): analyse interactions and pick follow-up factors`

---

### Task 9: 반응표면 · 만족도 · 추천

**Files:**
- Create: `lumipet_tune/surface.py`, `tests/tune/test_surface.py`

**Interfaces:**
- Produces:
  - `fit_surface(df, coded, response: str, factors: list[str]) -> SurfaceModel` — 2차 모형(1차 + 2요인 곱 + 제곱) + 영상 고정효과, `statsmodels.GLM(family=Binomial(), var_weights=T_frames)` 를 `scale="X2"`(준이항)로. `SurfaceModel.predict(coded_grid: pd.DataFrame) -> pd.DataFrame` 열 `mean, pi_low, pi_high` (영상 효과는 평균으로 주변화, 구간은 링크 척도에서 계산 후 역변환)
  - `SurfaceModel.diagnostics -> dict`: `r2, r2_adj, r2_pred` (PRESS, 실행 하나 빼기), `lovo_rmse` (영상 하나 빼기), `needs_space_filling: bool` (= `r2_pred < 0.7` 또는 `lovo_rmse` > 반응 범위의 20%)
  - `desirability(value, target, upper) -> float` — `value ≤ target` → 1, `≥ upper` → 0, 사이 선형(가중 지수 1)
  - `composite(ds: dict[str,float], importance: dict[str,float]) -> float` — 가중 기하평균
  - `pareto_front(points: pd.DataFrame, a="mis_rate", b="miss_rate") -> pd.DataFrame` (둘 다 최소화)
  - `recommend(models: dict[str, SurfaceModel], factors, responses: dict[str, Response], grid_step: float = 0.05, robust: bool = False, per_video: pd.DataFrame | None = None) -> pd.DataFrame` — 행 3개 `candidate ∈ {max_D, mis_first, miss_first}` + 코드값 · 실제값 · 예측 · 구간 · D. `robust=True` 이면 영상별 예측 D 의 25 백분위를 최대화하는 `max_D_robust` 행 추가

- [ ] **Step 1: 실패 테스트**
  - `test_desirability_bounds`: (0,0,0.05)→1, (0.05,…)→0, (0.025,…)→0.5
  - `test_composite_zero_if_any_zero`
  - `test_pareto_front`: 지배되는 점 제거
  - `test_fit_recovers_quadratic_optimum`: CCF 2인자 × 6영상, 참 반응 = logistic(−3 + 0.8(x1−0.3)² + 0.8(x2+0.2)²) 형태 → `max_D` 최적이 (0.3, −0.2) 근처(`abs=0.1`)
  - `test_pi_contains_truth`: 위 데이터에서 예측구간이 참 평균을 포함
  - `test_needs_space_filling_flag`: 반응을 사인파로 바꾸면 `True`
  - `test_mis_first_respects_upper`: `mis_first` 후보의 예측 `mis_rate ≤ 0.05`

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): fit response surfaces and recommend settings`

---

### Task 10: 검증 판정

**Files:**
- Create: `lumipet_tune/verify.py`, `tests/tune/test_verify.py`

**Interfaces:**
- Produces (모두 `-> CheckResult(name: str, passed: bool, detail: dict)`; 단위 pp 는 %p):
  - `check_reproduce(observed: float, pred: float, pi: tuple[float,float], reproduce_pp)` — 구간 안 **그리고** |obs−pred| ≤ pp
  - `check_generalize(cand: pd.DataFrame, base: pd.DataFrame, noninferior_pp, improve_pp, worst_video_pp)` — 입력은 확인 영상별 `mis_rate, miss_rate`. 스펙 §6.5 ①②③
  - `check_reproducible(a: pd.DataFrame, b: pd.DataFrame, run_sd: float | None)` — 결정적이면 건수 열 완전 일치, 아니면 |차| ≤ 2·run_sd
  - `check_robust(corner_D: list[float], opt_D: float, robust_ratio)`
  - `check_video_sensitivity(loo_optima: pd.DataFrame, opt: pd.Series, radius: float = 0.1)` — 코드 척도에서 범위 ±10% = 코드값 ±0.2

- [ ] **Step 1: 실패 테스트** — 각 함수의 경계값: 정확히 2.0%p 는 통과, 2.01 은 실패 / 평균 1%p 악화는 통과, 1.01 실패 / 한 영상 5.01%p 악화 → ③ 실패 / 개선 없음 → ② 실패 / robust 0.9 경계

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): judge reproduction, generalisation and robustness`

---

### Task 11: 리포트 (그림 · 해석 문장 · Minitab · HTML)

> 착수 전 `dataviz` 스킬을 읽는다 (그림 색 · 마크 규칙).

**Files:**
- Create: `lumipet_tune/report/{__init__,figures,text,minitab,html}.py`, `tests/tune/test_report.py`

**Interfaces:**
- Consumes: Task 7–10 의 DataFrame/CheckResult, Task 3 `Presence`
- Produces:
  - `figures.py`: 스펙 §7.1 표의 그림마다 함수 하나, 시그니처 `plot_<name>(data..., out: Path) -> Path`. 이름: `baseline_bars, oat_bars, half_normal, effects_pareto, main_effects, effects_forest, interaction_lines, factor_video_heatmap, contour, overlaid_contour, desirability_profile, pareto_front, residuals, pi_vs_observed, confirm_bars, robust_points`
  - `text.py`: `describe_effect(row: pd.Series, factor: Factor, response: str) -> str` — 형식 고정: ``"`{name}` {low}→{high}: `{response}` 평균 {effect:+.1f}%p (95% CI {lo:.1f}–{hi:.1f}, p_holm {p}), 기여율 {c:.0f}%, {k}편 중 {s}편 같은 방향, I² {i:.0f}% → {verdict_ko}."`; verdict_ko: active→"유효", undetermined→"판별 불가", video_dependent→"영상에 따라 다름"; `describe_interaction`, `describe_check`, `executive_summary(...) -> str`
  - `minitab.py`: `write_worksheet(design: Design, df_runs, responses, out: Path, layout: Literal["mean","long"])` — 열 순서 `StdOrder, RunOrder, CenterPt, Blocks, <인자 실제값>, <인자>_coded, <반응>`; `mean` 은 영상 평균 1행/실행 (`Blocks=1`), `long` 은 영상별 행 (`Blocks` = 영상 번호)
  - `html.py`: `build_report(run_dir: Path) -> Path` — `stage*/analysis_*.csv` · `figures/*.png` 를 읽어 단계 순서로 조립, 첫머리 요약. 없는 단계는 "아직 실행하지 않음" 한 줄. 외부 CDN 없이 PNG 상대경로 참조

- [ ] **Step 1: 실패 테스트**
  - `test_describe_effect_exact_text`: 스펙 §6.2 예시 수치 입력 → 문장이 위 형식과 정확히 일치
  - `test_minitab_columns_mean_and_long`: 열 순서, `long` 행 수 = 실행 × 영상, `CenterPt` 값 집합 ⊆ {−1,0,1}
  - `test_all_figures_render`: 합성 데이터로 모든 `plot_*` 가 PNG 를 만든다 (`matplotlib.use("Agg")`)
  - `test_report_partial_stages`: stage1 만 있는 디렉터리 → HTML 에 stage1 그림 경로와 "아직 실행하지 않음" 포함

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): render figures, interpretations and Minitab worksheets`

---

### Task 12: 단계 오케스트레이션 · CLI

**Files:**
- Create: `lumipet_tune/stages.py`, `lumipet_tune/cli.py`, `tests/tune/test_stages.py`, `tests/tune/test_cli.py`

**Interfaces:**
- Consumes: 앞 태스크 전부
- Produces:
  - `stages.py`:
    - `stage_presence(cfg) -> dict[str, Presence]` — `presence/` 저장 + 확인 시트, 이미 있고 hash 같으면 건너뜀
    - `stage_check(cfg, runner) -> dict` — 영상 존재 · DB 라벨(`check_db_labels`) · T > 0 / T < 10초 경고 → 중심점 3회 → 결정성(건수 완전 일치 여부), 1회 평균 시간, **예상 소요 시간 = 1회 시간 × (선별 설계 행 수 + 2k)** 출력 → OAT(가장 짧은 튜닝 영상 1편)와 "두 극단 출력 동일" 인자 경고. 결과 `stage0_check/check.json`
    - `stage_screen(cfg, runner) -> None` — `screening_design` → 실행(RunOrder 순) → effects/interactions(chain) → `analysis_main.csv`, `analysis_chains.csv`, `candidates.json`, Minitab CSV, 그림
    - `stage_interact(cfg, runner, factors) -> None` — m ≤ 4 full, 아니면 foldover
    - `stage_optimize(cfg, runner, factors) -> None` — 고정 인자 값 규칙(§6.4: 1단계 active 인자 중 이번에 안 움직이는 것은 두 반응 D 가 큰 쪽 수준, 나머지 중심) → `rsm_design` → 실행 → `fit_surface` × 2 → `needs_space_filling` 이면 경고와 함께 `--space-filling lhs|optuna` 안내 → `recommend` → 후보 3개 실제 실행 → `check_reproduce`
    - `stage_confirm(cfg, runner) -> None` — confirm 영상에서 후보 + 기본값(중심) 실행, `check_generalize`, 같은 설정 재실행 `check_reproducible`, 최적점 주변 ±0.2(코드) 모서리 2^m `check_robust`, 튜닝 영상 하나 빼기 재최적화(모형 재적합만, 실행 없음) `check_video_sensitivity`
  - `cli.py`: `main(argv=None)`; argparse 하위 명령 `init PATH`, `presence CFG`, `check CFG`, `screen CFG [--design KIND]`, `interact CFG --factors a,b`, `optimize CFG --factors a,b [--rsm ccf|bbd] [--space-filling lhs|optuna] [--n N]`, `confirm CFG`, `report CFG`. `--factors` 생략 시 `candidates.json` 사용. 매 단계 끝에 `build_report` 호출
  - `optuna` 는 `--space-filling optuna` 일 때만 지연 import, 없으면 `pip install "lumipet-reid[tune-bo]"` 안내

- [ ] **Step 1: 실패 테스트** (FakeReID + 결정적 합성 응답: fake predict 가 cfg.conf 에 따라 미검출 프레임 수를 바꿈)
  - `test_check_reports_estimate_and_determinism`
  - `test_check_stops_on_zero_T` (Review Focus 4)
  - `test_screen_writes_outputs`: `analysis_main.csv`, `candidates.json`, `minitab_mean.csv`, `figures/effects_pareto.png`, `report.html`
  - `test_screen_runs_in_run_order`: fake 가 기록한 호출 순서 == RunOrder
  - `test_screen_resume_no_rerun`: 두 번째 호출 시 predict 호출 0
  - `test_cli_init_and_help`: `main(["init", tmp/"tune.yaml"])` 파일 생성, `main(["--help"])` SystemExit 0
  - `test_tune_not_imported_by_lumipet`: `import lumipet` 후 `sys.modules` 에 `lumipet_tune`, `statsmodels`, `pyDOE3` 없음

- [ ] **Step 2–4 · Step 5: 커밋** — `feat(tune): add lumipet-tune stages and CLI`

---

### Task 13: 문서 · 스모크 런

**Files:**
- Create: `docs/tune.md`
- Modify: `README.md` (`docs/tune.md` 링크 한 줄)

- [ ] **Step 1: `docs/tune.md`** — 설치, `tune.yaml` 작성법(인자 유형 · 파생 · 수준 선정 원칙), 단계별 명령과 각 산출물 읽는 법(스펙 §6–7 요약), Minitab 재분석 메뉴 경로(§7.2), 판정 어휘의 의미, 한계(기준 검출 누락 · 영상 수 5편 미만 경고)

- [ ] **Step 2: 스모크 런 (수동, GPU)** — 사용자 영상이 아직 없으므로 `datasets/cream_heroes` 의 짧은 단일 개체 영상 2편(`white_01`, `titi_01`; 정답 `white`, `titi`)과 인자 3개(`conf`, `vote_window`, `track_buffer`)로 `results/tune/smoke/` 에서 `init → presence → check → screen → optimize --factors conf,vote_window → confirm → report` 를 끝까지. 확인 항목:
  - `yolo26x.pt` 내려받기 성공, 확인 시트 PNG
  - 같은 설정 2회 결정성 결과 보고
  - `track_buffer` 를 바꾼 실행끼리 `n_records` 가 다를 수 있고, 같은 설정 2회는 동일 (Review Focus 1)
  - `report.html` 을 열어 모든 단계 표시, `minitab_long.csv` 행 수 = 실행 × 영상
  - 1회 실행 시간 기록
  - 스모크 산출물은 `results/` 아래(gitignore). 결과를 사용자에게 보고

- [ ] **Step 3: 전체 테스트** — `.venv/bin/python -m pytest -q` → 392 + 신규 전부 통과

- [ ] **Step 4: 커밋** — `docs(tune): add lumipet-tune guide`
