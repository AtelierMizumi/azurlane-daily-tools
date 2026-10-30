# FleetScheduler — Auto-assign fleet theo Faction cho farm EXP PR/DR

- **Ngày:** 2026-10-30
- **Status:** Đã triển khai phase 1 (commit fork `6674a2a2`) — offline verified; **live test chờ game rảnh** (xem §9)
- **Scope:** Native vào fork ALAS (`AzurLaneAutoScript-Continued`, branch `azdaily`), theo pattern commit `791c4944` (patch nhỏ, rebase được lên upstream).
- **Liên quan:** HANDOVER §8 roadmap P3 (research farm-exp); spec 2026-10-29 §1c (pivot: feature mới phải native ALAS GUI).

## 1. Bối cảnh & mục tiêu

Farm EXP PR/DR cần tàu **đúng faction** ở **slot đúng hàng** (Main/Vanguard), duy trì morale cao (+20% EXP) và rotate khi tàu chạm ngưỡng level. Hiện tại ALAS:

- Chỉ chọn **fleet index có sẵn** (`module/map/map_fleet_preparation.py` — `FleetOperator.ensure_to_be`).
- Chỉ thay được **slot 1 và 3** của mỗi hàng (`module/equipment/assets.py:39-46`, dùng bởi `gems_farming.py`) — thiếu **Flagship (backline 2)** và **vanguard giữa (vanguard 2)**.
- Không có khái niệm "fleet nào farm faction nào".

**Mục tiêu MVP:** task `FleetScheduler` native trong ALAS GUI, tự fill/rotate **các slot được chỉ định** (config per-slot) bằng in-game Dock filter; các slot carry (healer/tanker) `keep` nguyên vẹn.

**Non-goals (phase sau, không nằm trong spec này):**
- Dorm floor sync (tầng 1/2) — phase 2, cần assets mới nhiều nhất.
- Nhận diện tên tàu (không có ship-name OCR trong dock).
- Đọc tự động faction/position từ research project (MVP: user tự khai báo faction qua config).
- Đọc tiến độ EXP shipyard.

## 2. Nền tảng tái sử dụng (đã khảo sát 2026-10-30)

| Thành phần | Vị trí | Ghi chú |
|---|---|---|
| Filter panel Dock hoàn chỉnh | `module/retire/dock.py:174` `dock_filter_set(sort, index, faction, rarity, extra)` | multi-tick faction (`iron`, `sakura`...), index `main`/`vanguard`, sort `level`, extra `not_level_max` — **không cần tạo assets filter** |
| Scan card dock | `module/retire/scanner.py:44` `ShipScanner` | đọc level (`LevelOcr`), emotion, rarity, fleet badge (`TEMPLATE_FLEET_1..6`, scanner.py:207), status |
| Sort tăng/giảm dần | `module/retire/dock.py:72` `dock_sort_method_dsc_set` | |
| Mở dock từ slot fleet | `module/equipment/equipment.py:70` `ui_enter_ship(button, long_click=True)` | flow proven trong `gems_farming.py:496` (`get_common_rarity_dd`) và `tactical_class.py:629` |
| Chọn + confirm | `dock_select_one` → `dock_reset` → `dock_select_confirm` (dock.py:214-261) | |
| Hook sau sortie | `alas.py:599-609` (`SORTIE_TASKS`, commit `791c4944` của fork) | cắm trigger `AfterSortie` vào đây |
| Đăng ký task mới | `task.yaml` + `argument.yaml` + `config_generated.py` (append tay) + `i18n/en-US.json` + `alas.py` method + `SCHEDULER_PRIORITY` (`module/config/config_manual.py:11-37`) | pipeline regen chạy tự động lúc webui start (`config_updater.py:824`) |

**Chỉ thiếu:** 4 button slot — `FLEET_{1,2}_BACKLINE_2`, `FLEET_{1,2}_VANGUARD_2` — và module điều phối.

## 3. Cấu hình (native ALAS)

### task.yaml
Thêm task `FleetScheduler` vào menu nhóm chứa `Main` (đối chiếu khi mở file):
```yaml
FleetScheduler:
  - Scheduler
  - FarmFleet1
  - FarmFleet2
  - Rotation
```

### argument.yaml — group `FarmFleet1` / `FarmFleet2`
(Tên `FarmFleet*` để tránh trùng group `Fleet` hiện có của Campaign.)

6 select per fleet, options: `keep | eagle | royal | sakura | iron | sardegna | northern | iris | vichya | dragon` (mặc định `keep`; mở rộng faction sau nếu cần):

| Arg | Slot tương ứng | Mặc định |
|---|---|---|
| `Backline1` | backline trái | keep |
| `Flagship` | backline giữa (nhân x1.5 EXP) | keep |
| `Backline3` | backline phải | keep |
| `Vanguard1` | vanguard đầu (vị trí tanker) | keep |
| `Vanguard2` | vanguard giữa | keep |
| `Vanguard3` | vanguard cuối | keep |

Faction của slot quyết định filter; **hàng tàu tự suy từ vị trí slot** (backline → `index='main'`, vanguard → `index='vanguard'`).

### argument.yaml — group `Rotation`

| Arg | Kiểu | Mặc định | Ý nghĩa |
|---|---|---|---|
| `CandidateSort` | select | `level_asc` | Chọn tàu thấp level trước (kéo level) hoặc `level_desc` (max EXP/trận) |
| `RotateLevel` | int | `100` | Swap-out khi tàu trong slot đạt level này; `0` = chỉ fill slot trống |
| `LevelMin` | int | `1` | Candidate phải ≥ level này (vd 70 cho tàu nuôi dorm) |
| `EmotionMin` | int | `0` | Candidate phải có emotion ≥ ngưỡng |
| `AfterSortie` | bool | `false` | Re-check ngay sau mỗi task sortie |
| `SwapEquipment` | bool | `false` | Tháo equipment tàu bị swap-out (dùng `module/equipment/equipment_change.py`) |

### default.yaml / override.yaml / i18n
- `default.yaml`: `FleetScheduler.Scheduler.Enable: false` (opt-in).
- `i18n/en-US.json`: tên + help cho task, group, arg (pattern `CheckAfterSortie` trong commit `791c4944`).
- `config_generated.py`: append tay 1 dòng/arg (file generated, upstream regen sẽ giữ vì source là argument.yaml).

## 4. Module design

`module/fleet_scheduler/` — `scheduler.py` (class `FleetScheduler`), `assets.py` (4 slot button + OCR area level slot, khai báo tay geometric — xem §5).

### run() flow
1. Nếu không slot nào `!= keep` → kết thúc.
2. `ui_ensure(page_fleet)` → màn Fleet preparation.
3. Với mỗi fleet được cấu hình (Fleet 1 trước, Fleet 2 sau), với mỗi slot auto:
   - OCR level hiện tại của card slot; nếu **có tàu và level < `RotateLevel`** → bỏ qua (không churn).
   - Nếu slot trống hoặc level ≥ `RotateLevel` → **assign flow** (dưới).
4. `config.task_delay(...)` theo Scheduler.

### assign flow cho 1 slot (tái dùng primitives gems_farming)
1. `ui_enter_ship(slot_button, long_click=True)` → dock mở cho slot đó.
2. `dock_filter_set(sort='level', index='main'|'vanguard', faction=<slot>, extra='not_level_max')` + `dock_sort_method_dsc_set(CandidateSort == level_desc)`.
3. `ShipScanner(level=LevelMin, emotion=EmotionMin, status='free')` quét trang đầu (14 card); **bỏ qua card có fleet badge ∈ {1, 2}** (đang trực farm); chọn card đầu tiên theo sort (tie-break: emotion cao hơn).
4. Không có candidate → log WARN, đóng dock, slot giữ nguyên.
5. `dock_select_one(candidate.button)` → `dock_reset()` → `dock_select_confirm()`.
6. Nếu `SwapEquipment` → tháo đồ tàu vừa bị thay.
7. `handle_dock_cards_loading()` quanh mọi bước scan.

### Trigger & tích hợp chéo
- **AfterSortie:** mở rộng hook `alas.py:599-609` — nếu `cross_get('FleetScheduler.Rotation.AfterSortie')` → `cross_set('FleetScheduler.Scheduler.NextRun', datetime.now())`.
- **SCHEDULER_PRIORITY:** chèn `FleetScheduler` ngay trước `Main` (xếp đội hình trước khi sortie; rotation sau sortie do hook đảm nhiệm).
- `alas.py`: method `def fleet_scheduler(self)` dispatch sang module mới.
- **Emotion config:** phase 1 chỉ document khuyến nghị (`Emotion_Fleet1Recover = dormitory_floor_2`, tàu farm nằm dorm tầng 2 — user xếp tay 1 lần). Tự động hoá dorm là phase 2.

## 5. Assets mới — 2 chiến lược

**A (chính):** suy geometric từ button anh em cùng hàng — `BACKLINE_2` = vùng giữa `BACKLINE_1` và `BACKLINE_3` (cùng y-range, cùng size); tương tự `VANGUARD_2` giữa `VANGUARD_1`/`VANGUARD_3`. Khai báo tay trong `module/fleet_scheduler/assets.py` theo cú pháp Button hiện có, area copy theo đúng server (cn/en/jp/tw) từ sibling. Có sẵn `TEMPLATE_FLEET_1..6` để loại tàu đã trong fleet.

**B (fallback):** chạy container ALAS + `ui_ensure(page_fleet)` qua adb của Waydroid → `screencap` 1280x720 → `dev_tools/button_extract.py` sinh assets chuẩn.

Verify bằng screenshot trước khi bật live.

## 6. Test plan

1. **Config regen:** chạy webui 1 lần → kiểm tra `args.json`/`menu.json`/i18n merge đúng, GUI hiện task mới với đủ 14 args.
2. **Live happy path** (Waydroid, client EN): cấu hình `FarmFleet1.Vanguard2 = iron`, `RotateLevel = 100`; chạy task → xác nhận chọn đúng tàu Iron Blood vanguard, level thấp nhất chưa max, không đụng slot keep, log rõ candidate đã chọn.
3. **Rotation:** đặt `RotateLevel` thấp hơn level tàu hiện có → chạy lại → confirm swap xảy ra và tàu mới có level trong khoảng `[LevelMin, RotateLevel)`.
4. **Không đủ candidate:** filter faction cho kết quả rỗng → WARN, không crash, dock đóng sạch.
5. **Regression:** `GemsFarming` + `Main` chạy bình thường (module mới chỉ thêm, hook chỉ thêm 1 nhánh if).
6. **Sau sortie:** bật `AfterSortie` → chạy 1 trận Main → xác nhận `FleetScheduler` được gọi ngay sau đó.

## 7. Rủi ro

- **Click slot giữa sai toạ độ** → verify screenshot trước; fallback chiến lược B.
- **Fleet badge template miss** → tàu đang trong fleet bị chọn lại: rủi ro thấp (badge template upstream ổn định); hậu quả nhẹ (swap vô nghĩa 1 lần).
- **Server client khác EN** → area per-server copy từ sibling; nếu thiếu PNG server đó → chiến lược B.
- **Fork có 6 file WIP chưa commit** (resilience patches) → commit tách trước khi bắt đầu feature (cần xác nhận của user).

## 8. Các bước triển khai

0. Commit WIP resilience trong fork thành commit riêng *(chờ user xác nhận)*.
1. Config skeleton: task.yaml, argument.yaml, default.yaml, i18n, config_generated.py → regen, verify GUI.
2. Slot buttons (§5-A) + `module/fleet_scheduler/` (assets, scheduler).
3. `alas.py`: method dispatch + SCHEDULER_PRIORITY + mở rộng hook AfterSortie.
4. Live test theo §6, chụp screenshot minh chứng.
5. Cập nhật docs: HANDOVER §8 (P3 status), §9 (danh sách patch fork), HUONG-DAN nếu cần.
6. Commit lên branch `azdaily` (commit message tiếng Anh, pattern "Add: ..." như upstream).

## 9. Kết quả triển khai phase 1 (2026-10-30)

Commit fork `6674a2a2`, kèm 2 commit WIP resilience trước đó (`297dfd30` login/restart, `fb373d8f` OpSi). So với thiết kế ban đầu, khi đụng code thật có 4 điều chỉnh — tất cả theo hướng đơn giản hóa:

1. **Không cần task chạy độc lập và không cần trigger AfterSortie.** Điểm tiếp cận đúng là màn **fleet preparation** (xuất hiện ở mỗi lần vào stage, có đủ 12 slot + đã được `gems_farming` hard mode chứng minh có thể click từng slot). Hook cắm vào `FleetPreparation.fleet_preparation()` — fleet được sửa **ngay trước mỗi trận**, nên trigger sau sortie là thừa.
2. **Task `FleetScheduler` là config-holder** (pattern `EventGeneral`: không có group `Scheduler` trong task.yaml) — không bao giờ được schedule, không cần method trong `alas.py`, không cần SCHEDULER_PRIORITY. Config đọc cross-task qua `deep_get(self.config.data, 'FleetScheduler.…')` (pattern của `CheckAfterSortie`).
3. **Cắt `SwapEquipment` khỏi v1** (tàu farm thường mang đồ rẻ; tránh thêm failure mode).
4. **Slot-2 buttons là click-anchor thuần** (`file=None`, suy toạ độ từ slot 1/3 cùng hàng — spacing 102px) + phát hiện slot trống bằng **độ phẳng ảnh** (`np.std` < 12, cùng trick với `FleetOperator.in_use`). Không cần chụp PNG.

Verification đã làm: py_compile/yaml/json OK; regen config trong container OK (args.json, menu.json, i18n merge, `config_generated.py` khớp tay-append); test logic trong container OK (`slot_plan` đọc đúng config giả, 8 slot button resolve đúng toạ độ). Container ALAS đang chạy code mới (bind mount).

**Còn lại — live test (§6)**, điều kiện tiên quyết: game rảnh, không có người chơi tay. Kịch bản: đặt `FarmFleet1.Vanguard3 = iron` (hoặc faction user có tàu thấp level) → chạy 1 task sortie bất kỳ trong ALAS → xác nhận ở log `Fleet scheduler` chọn đúng tàu, slot keep nguyên vẹn; sau đó thử `RotateLevel` thấp hơn level hiện có để verify rotation. Rủi ro cần quan sát: (a) toạ độ slot-2 tự suy — kiểm tra dock mở đúng slot; (b) ngưỡng `EMPTY_SLOT_STD = 12` — xem log `std` khi slot trống/đầy; (c) event/W15 có thể lệch layout — hook chỉ an toàn trên layout chuẩn.

## 10. Live test 2026-10-30 đêm + v2 "research-aware" (commit fork `7efe95ac`)

**Phát hiện từ live test (quan trọng nhất): màn "Select Fleet" của ải chính KHÔNG cho bấm vào tàu để thay** — người dùng xác nhận: ải event mới xếp được trong giao diện chọn ải, ải chính phải xếp từ màn Formation (page_fleet) ngoài main. Điều chỉnh kiến trúc:

- **Path B (ải chính):** xếp qua Formation screen — switch fleet bằng OCR_FLEET_INDEX + FLEET_NEXT/PREV, rồi dùng 2 hotspot cố định `FLEET_ENTER_FLAGSHIP` / `FLEET_ENTER` (slot 2/5) mở dock chuẩn (dock tự lọc hull theo slot). Chỉ 2 slot này khả dụng trên path B → config slot `Flagship` + `Vanguard1`.
- **Path A (event):** giữ nguyên 6 slot trên prep screen, gate theo `Campaign_Event != 'campaign_main'` và chỉ áp dụng cho role mà fleet số được gán khớp `FarmFleetN.Number`.
- **Farm fleet theo SỐ fleet** (`FarmFleet1.Number`=5, `FarmFleet2.Number`=6 mặc định theo yêu cầu người dùng) — fleet không nằm trong cấu hình không bao giờ bị đụng.
- **Slot option `research`** + module `research.py`: chọn tàu theo target shipyard đang farm. Reader (đã chạy thật end-to-end): tìm badge đỏ **WORKING** trên face bar (tàu đang tích EXP, không phụ thuộc index), click vào đó, OCR số EXP requirement màu xanh (cnocr + green letter extraction, fuzzy-match 1M/1.2M/2M/2.4M) → phase → factions/row từ bảng ROSTER 47 tàu PR1-9 + DR (wiki, đã đối chiếu in-game; lưu ý: thứ tự face bar series 9 khác wiki — Orage ở face 4).
- **Sự cố đã xử lý:** (1) process one-shot zombie sống sau TaskStop, giữ config stale trong RAM và save đè config người dùng nhiều lần (fleet bị revert [5,6,2]→[1,2,0] hai lần) — đã kill và rút bài học: không để one-shot sống sót, kiểm tra /proc trước mỗi run; (2) blind-click sau khi fail mở dock từng bấm nhầm popup mua dầu 50 gems — đã Cancel kịp, không mất gì, và code đã sửa (enter-dock fail → abort ngay).
- **Kết quả chạy thật cuối (v2e/v2f):** chain research-read → fleet-switch → dock → filter → scan → decision chạy đúng; "No candidate" là ĐÚNG vì dock chỉ có 10×lv1 + 3×lv59 Iris/Vichya vanguard (LevelMin=70) — tàu dorm chưa đủ 70. Slot `FarmFleet1.Vanguard1='research'` GIỮ NGUYÊN: khi tàu dorm vượt 70, sortie kế tiếp sẽ tự swap.
- **Còn lại:** event path chưa live-test; tình cờ phát hiện GUI form stale có thể ghi đè config (user cần refresh trang GUI trước khi sửa).
