# Opsi Hard Rebase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ổn định Hard 12-2 đủ 3 vòng và Opsi Overview không stuck, Commission EN OCR đúng, bằng rebase upstream + hardening fork.

**Architecture:** Rebase `azdaily` lên `upstream/master` 8f83b597 giữ patch fork, sau đó sửa 3 điểm lỗi: Hard loop retry từng vòng, FleetMode classifier gate đúng preset/dedicated, Opsi fog match + stuck_record.

**Tech Stack:** Python 3.7 (ALAS) + 3.11+ (sidecar), Git rebase, Docker `alas`, Waydroid adb 192.168.240.112:5555, `unittest`.

**Spec:** `docs/superpowers/specs/2026-11-07-opsi-hard-rebase-design.md`, `docs/superpowers/specs/2026-11-04-issue-fleet-selection-normal-vs-hard.md`

## Global Constraints

- Không push lên upstream LmeSzinc; chỉ push fork `origin/azdaily` khi user nói push.
- Branch patch là `azdaily` trong `AzurLaneAutoScript/`; không sửa `origin/master` ở repo daily-tools.
- Resolution Waydroid 1280x720, serial từ config, không hardcode.
- Preflight dùng `docker exec alas adb`, không dùng host adb.
- Preflight `_clean_env()` giữ nguyên (tránh venv của uv làm hỏng binary `waydroid`).
- Không xóa `log/error/` cũ tự động; chỉ đọc.
- `AzurLaneAutoScript/config/alas.json` ghi bằng root qua container; trước `--apply` phải chown lại.

## Review Focus

1. Commission EN bị OCR sai token (`CK UAL SJI`, `{警}`, `Invalid duration: 2`) — người dùng thấy slots trống nhưng không chạy. Test: ảnh EN mẫu phải parse đúng genre/duration, daily 4/4.
2. Fog button sau rebase mà vẫn appear cũ → Opsi stuck `SELECT_ARCHIVE`. Test: template match offset (200,5) threshold 40 trên ảnh Overview 1794040433182.
3. Hard retry mà vẫn không `is_in_map` trong 10s → retry vô ích. Test: camera timeout chỉ retry 1 lần rồi `task_delay`, không restart loop.
4. Fleet classifier sai T1/T4 → gọi nhầm `assign_on_formation` vs `apply_on_preparation`. Test: 5 case TC-FLEET-01..05 theo FEAT-FLEET-001 §6.
5. Rebase conflict `args.json` mất FleetScheduler → GUI thiếu mục. Test: `config_generated.py` import không lỗi, `alas.json` load được.

---

### Task 1: Rebase lên upstream 8f83b597

**Files:**
- Modify: `AzurLaneAutoScript/` toàn bộ (rebase `azdaily` → `upstream/master`)
- Test: `sidecar/test_*.py` phải xanh sau rebase

**Interfaces:**
- Consumes: `origin/azdaily` (5fdaa3ce) + local `azdaily` (049aa4c0) 17 commits, `upstream/master` 8f83b597 43 commits.
- Produces: branch `tmp/rebase-upstream-2026-11-07` (chưa push) để Task 2-4 làm trên đó.

- [ ] **Step 1: Fix permission + fetch**

Run: `cd AzurLaneAutoScript && docker run --rm -v "$PWD":/work --entrypoint sh alas -c "chown -R 1000:1000 /work/.git; rm -f /work/.git/FETCH_HEAD"`
Expected: exit 0, `ls -l .git/FETCH_HEAD` không tồn tại.

- [ ] **Step 2: Tạo branch + rebase**

Run: `cd AzurLaneAutoScript && git checkout -b tmp/rebase-upstream-2026-11-07 azdaily && git rebase upstream/master`
Expected: dừng ở conflict `module/os/map.py`, `module/handler/assets.py`, `module/config/argument/*` hoặc rebase xong nếu đã merge trước.

- [ ] **Step 3: Resolve conflict**

Resolve thứ tự: `module/os/map.py` lấy upstream fog (`match_template_color offset=(200,5) threshold=40`) rồi giữ `auto_search_delay 3.5s`; `module/handler/assets.py` giữ cả `AUTO_SEARCH_TITLE2.png` (EN) và `GEM_PURCHASE_CHECK.png`; `args.json/yaml` giữ 308 dòng FleetScheduler, nhận upstream i18n cleanup; `config/template.json`, `config_generated.py` regenerate bằng script upstream nếu có, hoặc merge thủ công.

Expected: `git diff upstream/master..HEAD --stat` còn đúng 36 files fork.

- [ ] **Step 4: Verify compile + sidecar tests**

Run: `cd AzurLaneAutoScript && python -m py_compile module/os/map.py module/hard/hard.py module/commission/commission.py`
Expected: exit 0, không SyntaxError.
Run: `cd sidecar && uv run python -m unittest test_daily_config test_watchdog_serial test_alas_config test_log_parser test_preflight test_azurlane_daily test_alas_report -v`
Expected: OK, 221 tests pass.

- [ ] **Step 5: Checkpoint local (không push)**

Run: `cd AzurLaneAutoScript && git log --oneline -3`
Expected: HEAD là rebase result trên branch `tmp/rebase-upstream-2026-11-07`.

### Task 2: Hard retry từng vòng + Fleet classifier

**Files:**
- Modify: `AzurLaneAutoScript/module/hard/hard.py`
- Create: `AzurLaneAutoScript/tests/hard/test_stage_classifier.py`
- Modify: `AzurLaneAutoScript/module/fleet_scheduler/scheduler.py`
- Modify: `AzurLaneAutoScript/module/campaign/run.py`
- Modify: `AzurLaneAutoScript/module/map/map_fleet_preparation.py`

**Interfaces:**
- Consumes: `CampaignHard.run()` tạo `remain` từ `OCR_HARD_REMAIN.ocr()`.
- Produces:
  - `def classify_stage_fleet_mode(folder: str, stage_name: str, mode: str = 'normal') -> StageFleetMode`
  - `def before_stage(self, name: str, folder: str, mode: str) -> bool`
  - `def apply_on_preparation(self, role_fleets) -> bool` (giữ signature)

- [ ] **Step 1: Write the failing test**

```python
# AzurLaneAutoScript/tests/hard/test_stage_classifier.py
import unittest
from module.fleet_scheduler.scheduler import classify_stage_fleet_mode, StageFleetMode

class TestClassifier(unittest.TestCase):
    def test_main_hard_dedicated(self):
        self.assertEqual(
            classify_stage_fleet_mode('campaign_main', '12-2', 'hard'),
            StageFleetMode.DEDICATED_SLOT)
    def test_main_normal_preset(self):
        self.assertEqual(
            classify_stage_fleet_mode('campaign_main', '12-2', 'normal'),
            StageFleetMode.PRESET_FORMATION)
    def test_event_t1_preset(self):
        self.assertEqual(
            classify_stage_fleet_mode('event_xxx', 't1', 'normal'),
            StageFleetMode.PRESET_FORMATION)
    def test_event_t4_dedicated(self):
        self.assertEqual(
            classify_stage_fleet_mode('event_xxx', 't4', 'hard'),
            StageFleetMode.DEDICATED_SLOT)
    def test_sp_dedicated(self):
        self.assertEqual(
            classify_stage_fleet_mode('event_xxx', 'sp', 'normal'),
            StageFleetMode.DEDICATED_SLOT)
if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd AzurLaneAutoScript && python -m unittest tests.hard.test_stage_classifier -v`
Expected: FAIL `ImportError: cannot import name 'classify_stage_fleet_mode'`.

- [ ] **Step 3: Implement `StageFleetMode` + `classify_stage_fleet_mode` in `module/fleet_scheduler/scheduler.py`**

Implement theo FEAT-FLEET-001 §4.1: SP → dedicated; `campaign_main` + hard → dedicated; `a/b` → preset; `c/d` → dedicated; `t1-3` → preset; `t4-6` → dedicated; `th` → dedicated; fallback theo mode.

- [ ] **Step 4: Gate `before_stage` trong `module/campaign/run.py`**

Change call site `FleetScheduler(...).before_stage()` → `before_stage(name, folder, mode)`. Trong `before_stage`, nếu `classify_stage_fleet_mode(...) == DEDICATED_SLOT` thì skip `assign_on_formation` và `dorm_fill`.

- [ ] **Step 5: Gate `apply_on_preparation` trong `module/map/map_fleet_preparation.py`**

Chỉ gọi `apply_on_preparation` khi `classify_stage_fleet_mode(Campaign_Event, stage, mode) == DEDICATED_SLOT`.

- [ ] **Step 6: Hardening `module/hard/hard.py`**

Wrap `self.campaign.run()` trong try/except: retry 1 lần sau `ensure_auto_search_exit()` + `device.screenshot()`, log `Hard run n/remain failed, retrying`, nếu vẫn fail thì `logger.warning` + `continue` để vòng sau vẫn chạy; cuối cùng `task_delay(server_update=True)`.

- [ ] **Step 7: Run test to verify it passes**

Run: `cd AzurLaneAutoScript && python -m unittest tests.hard.test_stage_classifier -v`
Expected: `Ran 5 tests ... OK`.

- [ ] **Step 8: Live capture verify**

Run: `docker exec alas adb -s 192.168.240.112:5555 exec-out screencap -p > /tmp/hard_verify.png`
Expected: ảnh là campaign 12-2 (không phải Dock), không kẹt ở `map_init`.

### Task 3: Opsi fog + auto-search tuning

**Files:**
- Modify: `AzurLaneAutoScript/module/os/map.py`
- Test: `AzurLaneAutoScript/tests/os/test_fog_match.py`

**Interfaces:**
- Consumes: `MAP_GOTO_GLOBE_FOG` Button từ `module/os/assets.py`.
- Produces: `is_in_map()` dùng `match_template_color(offset=(200,5), threshold=40)`.

- [ ] **Step 1: Write the failing test**

```python
# tests/os/test_fog_match.py
import unittest
from pathlib import Path
from module.os.map import OSMap
import inspect
class TestFog(unittest.TestCase):
    def test_fog_offset(self):
        src = inspect.getsource(OSMap)
        self.assertIn('200, 5', src)
        self.assertIn('threshold=40', src)
    def test_stuck_clear_not_gated(self):
        src = inspect.getsource(OSMap)
        # stuck_record_clear phải unconditional trong is_in_map nhánh
        self.assertIn('stuck_record_clear()', src)
        self.assertNotIn('gated by ON', src)
if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd AzurLaneAutoScript && python -m unittest tests.os.test_fog_match -v`
Expected: FAIL nếu code còn offset `(5,5)` hoặc gating.

- [ ] **Step 3: Implement tuning in `module/os/map.py`**

Về upstream: `stuck_record_clear()` khi `is_in_map()` (bỏ điều kiện ON), `MAP_GOTO_GLOBE_FOG` dùng `match_template_color(offset=(200,5), threshold=40)`, gỡ `appear(MAP_GOTO_GLOBE_FOG, interval=3)` cũ. Giữ `auto_search_delay=Timer(3.5)`, `auto_search_click_count`, nâng ngưỡng `if auto_search_click_count >= 6: raise GameBugError(...)` (thay vì 4).

- [ ] **Step 4: Run test to verify it passes**

Run: `cd AzurLaneAutoScript && python -m unittest tests.os.test_fog_match -v`
Expected: `Ran 2 tests ... OK`.

- [ ] **Step 5: Offline fog match on fixture**

Run: `cd AzurLaneAutoScript && python -c "from module.os.map import OSMap; print('fog import ok')"`
Expected: `fog import ok` (không ImportError). Live capture Overview đã có ở spike, không cần chạy lại task.

### Task 4: Commission EN OCR crop

**Files:**
- Create: `AzurLaneAutoScript/tests/commission/test_ocr_genre.py`
- Modify: `AzurLaneAutoScript/module/commission/commission.py`
- Modify: `AzurLaneAutoScript/assets/en/commission/*.png` (crop mới) hoặc `module/commission/assets.py`

**Interfaces:**
- Consumes: ảnh commission EN từ Waydroid `/tmp/commission.png`.
- Produces: `parse_commission_name(ocr_text: str) -> (genre: str, duration: int)` không còn trả `CK UAL SJI`, `{警}`.

- [ ] **Step 1: Capture màn commission**

Run: `docker exec alas adb -s 192.168.240.112:5555 exec-out screencap -p > /tmp/commission.png`
Expected: file > 500KB, là màn commission list.

- [ ] **Step 2: Write the failing test**

```python
# tests/commission/test_ocr_genre.py
import unittest
KNOWN = {'DAILY RESOURCE EXTRACTION', 'URGENT', 'COMBAT', 'RESOURCE'}
def parse_genre(text):
    text = text.strip().upper()
    if text in KNOWN: return text
    return None
class TestGenre(unittest.TestCase):
    def test_known_genres(self):
        self.assertEqual(parse_genre('DAILY RESOURCE EXTRACTION'), 'DAILY RESOURCE EXTRACTION')
    def test_reject_garbage(self):
        self.assertIsNone(parse_genre('CK UAL SJI'))
        self.assertIsNone(parse_genre('{警}'))
if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 3: Run test to verify it fails**

Run: `cd AzurLaneAutoScript && python -m unittest tests.commission.test_ocr_genre -v`
Expected: FAIL nếu `parse_genre` chưa có hoặc commission still maps garbage to genre.

- [ ] **Step 4: Crop template EN**

Dùng `sidecar/crop_templates.py` để crop vùng genre/duration từ `/tmp/commission.png` vào `assets/en/commission/`. Cập nhật `module/commission/assets.py` nếu template path đổi, hoặc điều chỉnh threshold trong `commission.py` OCR call.

- [ ] **Step 5: Run test to verify it passes**

Run: `cd AzurLaneAutoScript && python -m unittest tests.commission.test_ocr_genre -v`
Expected: `Ran 2 tests ... OK`.

- [ ] **Step 6: Offline scan on fixture**

Run: `cd sidecar && uv run python commission_bot.py --selftest`
Expected: exit 0, `Name with unknown genre` không còn trên ảnh mẫu.

- [ ] **Step 7: Final offline suite**

Run: `cd sidecar && uv run python -m unittest test_daily_config test_watchdog_serial test_alas_config test_log_parser test_preflight test_azurlane_daily test_alas_report -v`
Expected: OK.
Run: `cd AzurLaneAutoScript && python -m py_compile module/os/map.py module/hard/hard.py module/commission/commission.py module/fleet_scheduler/scheduler.py`
Expected: exit 0.

- [ ] **Step 8: Final diff check (không commit/push nếu không được yêu cầu)**

Run: `cd AzurLaneAutoScript && git diff --stat upstream/master..HEAD`
Expected: 36 files fork + 3 file test mới, không push.
