# Spec: Rebase upstream + Hard/Opsi/Commission hardening (2026-11-07)

- **Mã hiệu:** `FIX-REBASE-HARD-OPSI-001`
- **Ngày:** 2026-11-07
- **Tác giả:** Hermes Agent (theo yêu cầu Minh Thuận)
- **Trạng thái:** Approved design, chờ user review spec
- **Fork:** `AtelierMizumi/AzurLaneAutoScript-Continued`, branch `azdaily` local `049aa4c0` (17 commits chưa push lên `origin/azdaily` `5fdaa3ce`)
- **Upstream:** `LmeSzinc/AzurLaneAutoScript` master `8f83b597` (hơn 43 commits so với base `672aeed1` của fork)
- **Liên quan:** `docs/superpowers/specs/2026-11-04-issue-fleet-selection-normal-vs-hard.md` (FEAT-FLEET-001), báo cáo lần chạy cuối `/tmp/báo-cáo-opsi-hard-2026-11-07.md`

---

## 1. Mục tiêu

Ổn định hai task đang 0/3 qua đêm 07/11: **Hard 12-2** và **OpsiExplore Overview chọn map type**, đồng thời vá **Commission OCR EN**, bằng cách rebase toàn bộ upstream lên fork và hardening từng vòng chạy. Sau khi xong, Hard phải chạy đủ `remain` (thường 3) trong một task, Opsi không stuck `SELECT_ARCHIVE/ZONE_*`, Commission EN không còn `Name with unknown genre`.

**Không mục tiêu:** viết lại FleetScheduler, thay cơ chế commission gem, đổi oil floor 1000.

## 2. Bối cảnh & spike

- Log `2026-11-07_alas.txt`: Hard 16:39 `Remain=3`, 16:57 `Remain=2`, cả hai `MapDetectionError: not in_map` tại `fleet.py:899 map_control_init → camera.py:298 update → 120 _update_view` sau `[Loading] 8%/14%`.
- Ảnh error Hard (1794045451552, 1794044370861): battle với 10× Skill Activation chồng nhau, không phải loading đen. Camera chỉ tìm `IN_MAP`.
- Ảnh error Opsi (1794040433182): Overview với filter `Abyssal/Hidden/Secured/Explorable`, zone `F-Abyssal DANGEROUS Corrosion 6`. Kẹt chờ `SELECT_ARCHIVE/ZONE_DANGEROUS/ZONE_ARCHIVE`.
- Spike 07/11 19:37 qua `docker exec alas adb -s 192.168.240.112:5555 exec-out screencap -p` → **Dock REMOVE mode**, không phải campaign. Dock capacity 896/922, search `chap`, Selected 5/5. → Device đang ở trang Dock, cần về campaign trước khi test Hard.
- Waydroid 1280x720, serial 192.168.240.112:5555, container `alas` network host.
- `.git/FETCH_HEAD` root-owned do container ghi; đã fix bằng `chown -R 1000:1000 /work/.git; rm FETCH_HEAD`.

## 3. Phân tích upstream 43 commits

Rebase target `origin/azdaily..upstream/master` (43 commits, PR #6123, #6120, #6116, #6112, #6109, #6104...). Chỉ 4 commit trực tiếp liên quan tới bug này, còn lại là island transport/production, không ảnh hưởng Hard/Opsi nhưng vẫn cần rebase để đồng bộ template.

| Commit | Nội dung | Liên quan |
|--------|----------|-----------|
| `60c6ce7c` Fix: handle shifted OpSi fog buttons | `MAP_GOTO_GLOBE_FOG` từ `appear_then_click(offset=(5,5))` → `match_template_color(offset=(200,5), threshold=40)`; reset interval timer đúng | **Opsi trực tiếp** — nút globe dời trái trong port, sáng hơn dưới fog |
| `6565f3b2` Fix: Remove month-end Abyssal cooldown | Bỏ `delay_abyssal()` sau clear, chỉ delay khi `get_os_reset_remain()==0` | Opsi Abyssal |
| `3472a64d` Fix: throttle EXP retries and confirm campaign exits | `handle_exp_info` throttle click 1s; `handle_in_stage` re-check `is_in_stage()` trước khi raise `CampaignEnd` | Hard/combat exit |
| `94dff685` Fix: [EN] support both Auto-Search title fonts | Thêm `AUTO_SEARCH_TITLE2.png` cho EN, area `(782,589,841,606)` | Auto-search EN |
| `e118928e` [JP] Opsi strategic search | Scroll/offset cho JP | Bỏ qua (máy EN) |

Các commit còn lại (island extractor season 5, dock templates, recipe, exchange, notify 2xx, TW transport) không sửa Hard/Opsi/Commission nhưng vẫn phải rebase vì `args.json`, `config_generated.py`, `i18n` overlap với fork.

## 4. Phân tích fork 36 files

`origin/azdaily..azdaily` 17 commits, 36 files, +3313 dòng. Patches giữ lại:

- `b065d342` Gem safeguard `GEM_PURCHASE_CHECK.png` + `handle_popup_confirm` → Cancel + `RequestHumanTakeover`. Giữ.
- `7c7a9193` Oil floor 1000 ở 6 chỗ (`run.py`, `coalition.py`, `auto_search_combat.py`, `event_hospital/combat.py`, `raid.py`, `action_point.py`). Giữ, không gây stop ở đây (oil 17809).
- `04657bef` Commission fill-pass + bỏ tab-flap. Giữ.
- `fb373d8f` `module/os/map.py` auto-search delay + GameBugError sau 4 lần. **Cần sửa lại** (xem §6.2).
- `297dfd30` GamePageUnknown → Restart. Giữ.
- `6674a2a2` + `7efe95ac` + FleetScheduler 771 dòng, `before_stage()` không truyền context. **Cần sửa lại** theo FEAT-FLEET-001.
- `791c4944` SORTIE_TASKS thiếu Hard/Opsi.

Conflict files khi rebase: `module/os/map.py`, `module/handler/assets.py`, `config/template.json`, `module/config/argument/*`, `module/config/i18n/*`, `module/config/config_generated.py`.

## 5. Root cause tổng hợp

1. **Hard:** OCR đọc đúng, nhưng `hard.py:46-47 for n in range(remain): self.campaign.run()` không có try/except từng vòng → 1 lỗi kill cả task. `camera.update` timeout 5.47s quá ngắn khi battle effect phủ màn. `FleetScheduler.before_stage()` gọi cho cả Hard (PRESET vs DEDICATED chưa phân loại) có thể làm lệch UI.
2. **Opsi:** Fog button shift chưa được vá (thiếu 60c6ce7c). Patch fork chỉ restart thay vì match đúng offset, nên 3 lần restart mới qua.
3. **Commission EN:** OCR genre/duration trả rác (`CK UAL SJI`, `{警}`, `Invalid duration: 2`) → `Failed to select commission: Y/DAILY RESOURCE EXTRACTION V`. Template EN cũ.
4. **Fleet classifier:** Spec FEAT-FLEET-001 chưa implement → Event Normal bị gọi `apply_on_preparation` nhầm, Hard bị skip prep.

## 6. Thiết kế giải pháp (4 phase)

### Phase 0 — Rebase (ưu tiên)

- Tạo branch tạm `tmp/rebase-upstream-2026-11-07` từ `azdaily`, rebase lên `upstream/master`.
- Sửa permission `.git/FETCH_HEAD` trước mỗi fetch.
- Resolve conflict theo thứ tự: `os/map.py` (lấy upstream fog, sau đó áp hardening fork), `handler/assets.py` (giữ cả `AUTO_SEARCH_TITLE2.png` EN lẫn `GEM_PURCHASE_CHECK.png`), `args.json/yaml` (merge thủ công, giữ 308 dòng args của FleetScheduler, nhận upstream i18n cleanup), `i18n` (lấy upstream rồi re-apply 282 dòng fork FleetScheduler).
- Sau rebase: `git diff upstream/master..tmp/rebase... --stat` phải còn đúng 36 files fork + 4 fix đã hợp nhất, không còn diff thừa.
- Không push lên origin khi chưa duyệt; chỉ checkpoint local.

**Test:** `cd AzurLaneAutoScript && python -m py_compile module/os/map.py module/hard/hard.py module/commission/commission.py` pass; `cd sidecar && uv run python -m unittest discover -v` pass.

### Phase 1 — Hard hardening + Classifier

**Files:**
- `AzurLaneAutoScript/module/hard/hard.py` — bọc `self.campaign.run()` trong try/except, retry 1 lần, log `remain` mỗi vòng, ghi `Storage`.
- `AzurLaneAutoScript/module/fleet_scheduler/scheduler.py` — thêm `classify_stage_fleet_mode(folder, stage, mode) -> Literal['preset','dedicated']` theo spec FEAT-FLEET-001 §4.1.
- `AzurLaneAutoScript/module/campaign/run.py` — `before_stage()` chỉ chạy khi `mode == 'preset'`; truyền `name, folder, mode`.
- `AzurLaneAutoScript/module/map/map_fleet_preparation.py` — chỉ gọi `apply_on_preparation` khi `dedicated`.

**Interfaces:**
- `classify_stage_fleet_mode(folder: str, stage_name: str, mode: str = 'normal') -> StageFleetMode`
- `FleetScheduler.before_stage(name: str, folder: str, mode: str) -> bool`
- `FleetScheduler.apply_on_preparation(role_fleets) -> bool` (giữ nguyên signature, chỉ gate ở caller)

**Test matrix:** Main 12-2 Hard → dedicated, skip Formation; Event T1 Normal → preset, assign_on_formation; Event T4 Hard → dedicated; SP → dedicated; Chapter 12 Normal → preset.

**Live verify:** Capture lại 12-2 via adb screencap trước `map_init`, xác nhận `is_in_map` trong 10s.

### Phase 2 — Opsi fog + auto-search tuning

- Rebase đã mang `60c6ce7c` (fog offset 200,5 threshold 40). Không revert.
- Trong `module/os/map.py`, hoàn tác gating `stuck_record_clear` chỉ khi ON → về upstream `stuck_record_clear()` khi `is_in_map()`. Giữ `auto_search_delay 3.5s` và `auto_search_click_count` log, nhưng nâng ngưỡng raise từ 4 → 6.
- `module/os_handler/enemy_searching.py`: `is_in_map` cũng dùng `offset=(200,5), threshold=40` cho `MAP_GOTO_GLOBE_FOG` (đã có sau rebase).
- Abyssal từ `6565f3b2` sau rebase đã đúng, không patch thêm.

**Test:** Replay log Opsi Overview screenshot (1794040433182) qua `appear` check offline; live capture Overview sau khi về main.

### Phase 3 — Commission EN crop

- Capture màn commission EN qua Waydroid: `docker exec alas adb -s 192.168.240.112:5555 exec-out screencap -p > /tmp/commission.png`
- Crop lại genre/duration template EN giống logic `sidecar/crop_templates.py` đã có.
- Cập nhật `assets/en/commission/` hoặc `module/commission/assets.py` nếu cần, kèm `module/commission/commission.py` nếu OCR threshold đổi.
- Chạy lại Commission scan offline trên ảnh chụp.

**Test:** `Name with unknown genre` không còn với ảnh mẫu; daily 4/4 running.

## 7. Global constraints

- Không push lên upstream LmeSzinc; chỉ push fork origin sau khi duyệt.
- Branch patch là `azdaily`; không sửa `origin/master` ở repo daily-tools.
- Resolution Waydroid 1280x720, serial từ config, không hardcode.
- Preflight dùng `docker exec alas adb`, không dùng host adb.
- Preflight `_clean_env()` giữ nguyên (tránh venv của uv làm hỏng binary `waydroid`).
- Armageddon: không xóa `log/error/` cũ tự động; chỉ đọc.

## 8. Review focus (5 lỗi dễ cắn)

1. Văn bản commission bị OCR sai token → user thấy commission không chạy dù slots trống. Test: ảnh EN mẫu phải parse đúng genre/duration.
2. Fog button sau rebase mà vẫn appear cũ → Opsi stuck lại ở SELECT_ARCHIVE. Test: template match offset 200,5 trên ảnh Overview.
3. Hard retry mà vẫn không `is_in_map` trong 10s → retry vòng lặp vô ích. Test: camera timeout log phải chỉ retry 1 lần rồi delay task.
4. Fleet classifier phân loại sai Event T1/T4 → apply sai hàm. Test: ma trận 5 case TC-FLEET-01..05.
5. Rebase conflict `args.json` mất config FleetScheduler → GUI thiếu mục. Test: `config_generated.py` import không lỗi, alas.json load được.

## 9. Test plan chi tiết

- Offline sidecar: `cd sidecar && uv run python -m unittest test_daily_config test_watchdog_serial test_alas_config test_log_parser test_preflight test_azurlane_daily test_alas_report -v` xanh.
- Offline ALAS compile: `python -m py_compile` cho các file sửa.
- Screenshot fixture: dùng 3 ảnh error cũ + ảnh spike mới làm regression fixture offline.
- Live capture: 1) Dock → campaign 12-2 (Hard) 2) Opsi Overview filter 3) Commission EN list. Mỗi bước chụp trước/sau, không chạy hết 3 map nếu chưa ổn.

## 10. Rollout

1. Rebase branch local → test → checkpoint (không push).
2. Hard + classifier → test → live capture 12-2.
3. Opsi tuning → test → live Overview.
4. Commission crop → test → live Commission.
5. Push fork lên origin/azdaily khi user nói push; không push upstream.

---

**Sign-off gate:** User đã duyệt design 4 phase ngày 07/11. Spec này vào `docs/superpowers/specs/2026-11-07-opsi-hard-rebase-design.md`. Tiếp theo là viết `docs/superpowers/plans/YYYY-MM-DD-opsi-hard-rebase.md` bằng writing-plans skill, rồi mới code.
