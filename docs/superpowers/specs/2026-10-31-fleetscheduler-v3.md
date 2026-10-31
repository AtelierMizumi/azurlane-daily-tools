# FleetScheduler v3 — Dock đa trang, Fleet dropdown, Main 2-fleet, Dorm auto-fill

Ngày: 2026-10-31. Tiền đề: spec 2026-10-30-fleetscheduler-auto-assign.md (phase 1 + v2).
Nguồn phát hiện: live run 18:11 — `No candidate for ['iris','vichya'], row vanguard, level 70-100`
trong khi dock có tàu ≥70 ở trang sau.

## Root cause đã xác minh (3 agent khám phá 2026-10-31)

1. `_dock_assign` sort level **tăng dần** + `ShipScanner` chỉ OCR 14 card trang đầu
   (CARD_GRIDS 7×2) → tàu 70–100 nằm sau trang 1 không bao giờ thấy. Toàn codebase
   không có chỗ nào scroll dock; `Scroll` + asset `DOCK_SCROLL` (dock.py:32) tồn tại
   nhưng chưa dùng. Dock UI KHÔNG có filter level-tối-thiểu (chỉ `extra=not_level_max`).
2. Màn Formation chưa có asset drop-up 6 fleet (cả upstream). Template mẫu:
   `module/os/map_fleet_selector.py` (opener + drop-up + click row).
3. Hook `before_stage` fire cho Main nhưng chỉ đụng fleet có `Number` (5/6).
   Formation screen chỉ sửa được Flagship + Vanguard1 mỗi fleet.
4. Không có code nào biết tàu nào ở dorm; `Dock` mở từ dorm là dock chuẩn
   (DOCK_CHECK) → tái dùng được filter/scan/select.

## Phần 1 — Quét dock đa trang (ĐÃ CODE)

`scheduler.py`: `_dock_survey()` quét từng trang (sort **giảm dần luôn** để dải band
nổi lên đầu, CandidateSort chỉ quyết định pick trong Python), `next_page(page=1.0,
random_range=(0,0))` = kéo đúng 1 viewport (2 hàng = 454px, toán học từ Scroll:
L/(T−L) = V/(C−V)), `scanner.move((0,-454))` sau mỗi lượt, guard trang không
di chuyển (Δscroll < 0.02), DOCK_EMPTY + scroll-bar-disappear (Timer 2s), cap 8 swipe.
Record `DockShipRecord(ship, page, index)`; pick xong: nếu candidate ở trang cuối →
click luôn (button tươi), ngược lại `DOCK_SCROLL.set(position[page], random_range=(0,0))`
→ scan fresh → `match_record()` khớp tuple (level, emotion, rarity, fleet) → click;
lệch thì abort an toàn (dock_reset + dock_quit). Helpers thuần
`pick_candidate_record` / `match_record` để test offline (PASS trong container).

Rủi ro đã ghi nhận: lệch snap dọc giữa các trang làm OCR garble → candidate mất
(không sinh false-positive); verify-on-click chặn click nhầm; Cap dock lớn (>9 trang
sau filter) thì kết quả partial + warning.

## Phần 2 — Fleet dropdown trên Formation (asset đã chụp)

Screenshot thật 19:49 (`/tmp/cap3_dropup.png`, 1280×720): chip opener
"Surface Fleet | Fleet 1" đáy trái ≈ (25,645)-(355,705); drop-up 6 hàng
x≈(152,355), **Fleet 6 trên → Fleet 1 dưới**, y-center Fleet1≈607, spacing≈53.8,
hàng hiện tại highlight cam. Detect menu-open: đang cân nhắc color-count
(theo pattern `FleetSelector.bar_opened`) — cần sample thêm. Verify sau khi chọn:
`OCR_FLEET_INDEX` (đã có). Giữ arrow path làm fallback.

## Phần 3 — Main 2-fleet + alternate

- argument.yaml: `FarmFleet{1,2}.MainNumber` (int, 0=off, default 0) +
  `Rotation.AlternateFleets` (bool, default false). State luân phiên:
  `Rotation.AlternateState` (pattern ResearchState, persist qua cross_set).
- `farm_fleets(config_data, number_arg='Number'|'MainNumber')`; formation path
  (campaign_main) đọc MainNumber, event path giữ Number. `_has_research_slot`
  xét cả hai key.
- Alternate: mỗi `before_stage` hoán đổi thứ tự xử lý group 1↔2 (group xử lý trước
  được chọn candidate trước); lưu `AlternateState` = group vừa đi trước.
- Slot trên formation: chỉ Flagship + Vanguard1 (FORMATION_SLOTS đã chặn).

## Phần 4 — Dorm auto-fill (v1: tầng đang dùng)

- Flow: page_dorm (links có sẵn) → `dorm_view_reset` → detect slot trống
  (`np.std < ngưỡng`, pattern EMPTY_SLOT_STD) → click slot → dock mở (DOCK_CHECK)
  → tái dùng `_dock_survey` + filter theo faction FarmFleet → select → confirm
  (check_button màn dorm) → lặp đến đầy/hết tàu. V1 KHÔNG gỡ tàu đã trong dorm.
- State: `Rotation.DormState` JSON chỉ để log. Emotion per-ship vẫn đọc từ dock.
- Asset cần: anchor slot tầng đang dùng + DORM_FLOOR_CHECK — chụp thụ động
  khi task Dorm của ALAS chạy (20:53) hoặc user mở dorm 30s.

## Kiểm chứng & vận hành

- py_compile (PYTHONPYCACHEPREFIX=/tmp), unit test trong container
  (`docker exec -i -e PYTHONPATH=... alas python -`), regen config khi đổi
  argument.yaml, live test theo checklist: (1) sortie EventA với Vanguard1=research
  → log nhiều trang + pick đúng; (2) đổi fleet 5→6→1 qua dropdown; (3) 1 sortie
  Main với MainNumber=1/2 + AlternateFleets; (4) dorm thiếu tàu → auto-fill.
- Bind mount: code mới active NGAY khi container restart — ALAS chạy từ 02:33
  hôm nay đã load code cũ trong RAM, chỉnh file không ảnh hưởng process đang chạy.
- Gotcha adb: khi container dừng, host adb SDK chiếm 5037 (kill-server trước khi
  start lại container).

## Bổ sung 2026-10-31 tối: six-slot Formation arrangement (commit fork bfc3efcc)

Probe thật 21:07-21:20: **tap TẤT CẢ 6 platform trên màn Formation đều mở dock
1-slot** ("Select characters to Deploy: 0/1", có REMOVE, Sort/Lv filter, badge
FLEET trên card) — không chỉ 2 hotspot upstream biết. Fleetbuilding (mở bằng nút
"Fleetbuildi" (165,88) từ Formation) CHỈ là màn xem + gear tips (tap card mở
"Training Tips", nút Go to Dock không điều hướng khi probe) — KHÔNG phải màn sửa
thành viên. 4 anchor mới (file=None, đo từ screenshot 1280x720): BACKLINE_1
(315,330,375,385), BACKLINE_3 (720,275,780,325), VANGUARD_2 (710,480,770,530),
VANGUARD_3 (920,415,980,465); flagship = giữa hàng trên (đã có), vanguard L→R =
slot 1→3. FORMATION_SLOTS giờ đủ 6 slot → main path xếp được mọi slot cấu hình.

## Dorm mới (Train/Rest) — CHƯA code, cần demo picker

Game dorm 2026: tab Train (5 slot, +EXP theo giờ) / Rest (5 slot, hồi morale),
slot 6 khóa, Comfort/Supplies/Floors 1F. Probe: tap tàu → SELECTED + nút REMOVE
(bấm REMOVE lần 1 chỉ bỏ chọn); flow đặt tàu vào slot trống CHƯA rõ (mọi slot
đang full). Cần user demo 30s: gỡ 1 tàu khỏi Rest → tap slot trống → chụp
picker (xem có phải dock chuẩn để tái dùng _dock_assign hay picker riêng).
