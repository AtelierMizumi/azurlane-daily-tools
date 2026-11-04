# Issue & Implementation Plan: Chuẩn hóa cơ chế tự động chọn shipgirl / xếp đội hình (Fleet Selection) và điều hướng bản đồ giữa Normal Mode và Hard Mode / SP

- **Mã định danh Issue:** `FEAT-FLEET-001`
- **Tiêu đề:** Fix: Chuẩn hóa phân loại cơ chế xếp đội hình (Preset Formation vs Dedicated Slot Selection) và cơ chế điều hướng bản đồ (Traditional A-D Arrows vs Sidebar Part 1/Part 2) cho Event Daily và Main Chapters
- **Phân loại:** Bug / Architecture Improvement / Feature
- **Mức độ ưu tiên:** High (Ảnh hưởng trực tiếp đến tính năng tự động đổi tàu farm EXP / FleetScheduler, điều hướng map và độ ổn định khi đi Event Daily)
- **Tác giả / Reporter:** Thuận (@thuanc177)
- **Ngày lập:** 2026-11-04

---

## 1. Tóm tắt vấn đề (Executive Summary)

Hiện tại, hệ thống tự động hóa (`AzurLaneAutoScript` fork `azdaily` và module `FleetScheduler`) đang gặp sự nhầm lẫn nghiêm trọng trong việc xác định **cơ chế chọn tàu / xếp đội hình** và **cơ chế điều hướng bản đồ event** giữa các chế độ chơi:

1. **Normal Mode** (Main Campaign Normal 1-15, Event Normal A1-B3, Event tuyến tính T1-T3 / Part 1):
   - **Cơ chế game:** Người chơi **không thể** chạm vào từng slot tàu trên màn hình chuẩn bị xuất kích (Preparation Screen). Đội hình buộc phải được thiết lập trước ở màn hình **Formation 6 Fleets (编队 / 编成)** từ sảnh chính. Trên màn hình chuẩn bị trước khi vào ải, game chỉ cung cấp **menu dropdown** để chọn 1 trong 6 fleet đã lập sẵn.
2. **Hard Mode & SP Map** (Main Campaign Hard 1-13, Event Hard C1-D3, Event tuyến tính T4-T6 / Part 2, Event SP):
   - **Cơ chế game:** Không sử dụng 6 fleet cố định ở Formation. Mỗi ải Hard/SP có bảng xếp slot riêng biệt với **ràng buộc loại tàu (Hull Type)** và **chỉ số tối thiểu (Stat Requirements - FP, TRP, EVA, Avg Level)**. Người chơi chọn tàu bằng cách bấm trực tiếp vào từng slot trên màn hình chuẩn bị để mở Dock riêng cho slot đó.

### Triệu chứng lỗi hiện tại (Current Bug Symptoms):
- Trong `module/map/map_fleet_preparation.py`, code kiểm tra sai lầm `if Campaign_Event != 'campaign_main'` để gọi `FleetScheduler.apply_on_preparation()`.
  - Hậu quả: Khi chạy **Event Normal (A1-B3, T1-T3)**, hệ thống cố tìm các nút slot tàu `FLEET_1_BACKLINE_1`, `FLEET_1_VANGUARD_1` (vốn không tồn tại trên màn hình Normal prep) $\rightarrow$ timeout, warn, hoặc click nhầm vào các thành phần UI khác. Trong khi đó, đội hình lại không được xếp trước ở màn hình Formation.
  - Ngược lại, trong **Event Hard (C1-D3, T4-T6)** và **Main Hard**, hệ thống chưa hỗ trợ nhận diện và xử lý đúng các điều kiện khắt khe về Hull restriction và Stat check của Hard mode, dẫn đến upstream ALAS bỏ qua (`Hard Campaign. No fleet preparation`).

---

## 2. Bản chất cơ chế Game Azur Lane & Phân loại các dạng Event Map

### 2.1. So sánh cơ chế xếp đội hình: Normal Mode vs Hard Mode / SP

| Đặc điểm | Normal Mode (Preset Formation) | Hard Mode / SP Mode (Dedicated Slot) |
|---|---|---|
| **Ải áp dụng** | • Main Campaign Normal (Ch 1 - 15)<br>• Event Normal A1, A2, A3, B1, B2, B3<br>• Event linear T1, T2, T3 (Part 1) | • Main Campaign Hard (Ch 1 - 13)<br>• Event Hard C1, C2, C3, D1, D2, D3<br>• Event linear T4, T5, T6 (Part 2)<br>• Event ải SP (Special daily map) |
| **Giao diện chuẩn bị (Prep Screen)** | Dropdown chọn Fleet (Fleet 1 - 6), nút Clear, nút Role (Mob/Boss), Auto-Search toggle. **Không có slot tàu trực tiếp.** | Hiển thị trực tiếp 6 slot Main + 6 slot Vanguard trên màn hình. Mỗi slot có icon giới hạn loại tàu (BB, CV, CL, DD...). Cột chỉ số yêu cầu (Total Stat / Avg Lv). |
| **Cách chỉnh sửa thành viên** | **Bắt buộc từ bên ngoài** tại màn hình chính `Formation` (Main Menu $\rightarrow$ Fleet 1..6). | **Bấm trực tiếp vào từng slot** trên màn hình chuẩn bị ải để mở Dock cho slot đó. |
| **Ràng buộc loại tàu (Hull Type)** | Tự do (không bắt buộc loại tàu cụ thể, trừ giới hạn tự nhiên Backline/Vanguard). | Ràng buộc nghiêm ngặt theo từng slot (ví dụ: Slot 1 bắt buộc BB/BC, Slot 2 bắt buộc CV/CVL; Vanguard bắt buộc CA/CL). |
| **Ràng buộc chỉ số (Stat Limit)** | Không có. | Có (Tổng Pháo, Lôi, Không, Né tránh, Level trung bình...). Nếu không đạt, vạch cam hiển thị chưa đạt và nút Xuất kích bị khóa. |
| **Số lượt chạy** | Không giới hạn (tiêu hao dầu thông thường). | Hard chính: 3 lần/ngày; Event C/D/T4-T6: không giới hạn; Event SP: 1 lần/ngày (800 pts). |

---

### 2.2. So sánh 2 mô hình kiến trúc Event phổ biến

#### Mô hình 1: Event truyền thống (Major Events - ví dụ: *Light-Chasing Sea of Stars*)
- **Cấu trúc ải:** Chia thành 2 trang (2 Pages), mỗi trang gồm 3 stage Normal và 3 stage Hard tương ứng:
  - **Trang 1 (Page 1):** Normal gồm `A1, A2, A3` $\longleftrightarrow$ Hard gồm `C1, C2, C3`.
  - **Trang 2 (Page 2):** Normal gồm `B1, B2, B3` $\longleftrightarrow$ Hard gồm `D1, D2, D3`.
- **Khóa thời gian (Time-gate):** Trang 2 (B và D) thường bị khóa thời gian trong những ngày đầu của event và mở dần theo lịch.
- **Cơ chế điều hướng (UI Navigation):**
  - **Chuyển trang (Page 1 $\longleftrightarrow$ Page 2):** Sử dụng **mũi tên trái / phải** ở hai bên rìa màn hình bản đồ (`CHAPTER_PREV` / `CHAPTER_NEXT`).
  - **Chuyển độ khó (Normal $\longleftrightarrow$ Hard):** Sử dụng **nút gạt chuyển chế độ** (`MODE_SWITCH_1` / `MODE_SWITCH_2`) ở góc dưới bên trái hoặc bên phải bản đồ (A/B chuyển sang C/D).

#### Mô hình 2: Event tuyến tính / Sidebar Tabs (ví dụ: *Tempesta and the Fountain of Youth*, *Tempesta and the Corridor of Fog*)
- **Cấu trúc ải:** Không dùng cách đặt tên A/B/C/D và không có nút switch Normal/Hard truyền thống. Thay vào đó, toàn bộ sự kiện được tổ chức qua **menu thanh dọc bên trái (Left Sidebar Navigation Tabs)**:
  - Tab **`Part 1`:** Chứa 3 ải Normal ban đầu: `T1`, `T2`, `T3` (cơ chế Normal: Preset Formation).
  - Tab **`Part 2`:** Chứa 3 ải Hard tiếp theo: `T4`, `T5`, `T6` (cơ chế Hard: Dedicated Slot, có Oil Cost Cap, chỉ số hạn chế).
  - Tab **`SP`:** Ải đặc biệt hàng ngày (Special Stage: Dedicated Slot, 800 event points, 1 lần/ngày).
  - Tab **`EX`:** Ải thử thách bảng xếp hạng (Extra Challenge).
- **Cơ chế điều hướng (UI Navigation):**
  - **Không có mũi tên trái/phải** chuyển trang.
  - Việc chuyển giữa Normal và Hard chính là hành động **chọn giữa tab `Part 1` và tab `Part 2`** trên thanh menu dọc bên trái.

![Giao diện Tempesta Part 2 (T4, T5, T6)](/home/thuanc177/.t3/userdata/attachments/fc948704-fae9-4a71-a97e-105188b2045d-c6ce5e75-41b0-4d10-aa61-78b1307a47f6.png)
*Hình 1: Giao diện thực tế của Event Tempesta với menu thanh dọc bên trái gồm Part 1, Part 2 (đang chọn), SP, EX và các ải T4, T5, T6.*

---

### 2.3. Tổng hợp 6 dạng bố cục bản đồ (Map Layouts) trong Azur Lane (Tra cứu Wiki)

| STT | Dạng Event Map | Đại diện tiêu biểu | Cấu trúc phân chia ải | Cơ chế điều hướng (UI Navigation) | Cơ chế chọn tàu (Fleet Selection) |
|:---:|---|---|---|---|---|
| **1** | **Major Events (Truyền thống)** | *Light-Chasing Sea of Stars*, *Northern Overture* | **2 Trang (Pages)**:<br>• Page 1: `A1..A3` (Normal) $\leftrightarrow$ `C1..C3` (Hard)<br>• Page 2: `B1..B3` (Normal) $\leftrightarrow$ `D1..D3` (Hard)<br>• Thêm ải: `SP` (daily) & `EX` | • Mũi tên lật trang (`CHAPTER_PREV` / `CHAPTER_NEXT`) giữa Page 1 & 2.<br>• Nút gạt switch (`MODE_SWITCH`) giữa Normal $\leftrightarrow$ Hard. | • **A / B**: Preset Formation.<br>• **C / D & SP**: Dedicated Slot. |
| **2** | **Linear / Sidebar Tab Events** | *Tempesta*, *To Love-Ru Collab* | **Menu thanh dọc bên trái (Left Sidebar Tabs)**:<br>• `Part 1`: `T1..T3` (Normal)<br>• `Part 2`: `T4..T6` (Hard, có Oil Cap)<br>• `SP` (daily) & `EX` | • Không có mũi tên lật trang, không có nút switch Normal/Hard.<br>• Chạm vào các Tab dọc bên trái: `Part 1`, `Part 2`, `SP`, `EX`. | • **Part 1 (T1..T3)**: Preset Formation.<br>• **Part 2 (T4..T6) & SP**: Dedicated Slot. |
| **3** | **Collab Multi-Tier / Gathering** | *Atelier Ryza Collab* | **2 Nhánh ải song song**:<br>• Nhánh Story: `T1..T5, TS` (Normal cốt truyện)<br>• Nhánh Gathering: `TH1..TH5` (Khai thác nguyên liệu)<br>• `A.SP` (daily) & `EX` | • Chuyển đổi giữa mạch Story (T) và bãi thu thập nguyên liệu (TH).<br>• Tương tác các điểm thu thập nguyên liệu trên map. | • **T1..T5**: Preset Formation.<br>• **TH1..TH5 & A.SP**: Dedicated Slot. |
| **4** | **Mini-Events / SP Single-Track** | *Virtual Tower*, *Universe in Unison (Muse)* | **Bản đồ 1 trang duy nhất (Single-track)**:<br>• Chuỗi map chạy thẳng: `SP1` $\rightarrow$ `SP2` $\rightarrow$ `SP3` $\rightarrow$ `SP4` (hoặc `SP5`).<br>• Ải cao cấp: `ESP` / `μSP` (daily) & `EX`. | • Tất cả ải hiển thị trên cùng một bản đồ.<br>• Mở khóa tuần tự từng ải sau khi clear ải trước. | • **SP1..SP3**: Preset Formation.<br>• **SP4 / SP5 / ESP / μSP**: Dedicated Slot. |
| **5** | **Server Raid / Joint Operation** | *Crosswave*, *Fight On, Royal Maids!* | **Không có map ô cờ (No Grid Map)**!<br>• Giao diện sảnh Raid với thanh HP Boss toàn server (100% $\rightarrow$ 0%).<br>• Các nút độ khó chọn trực tiếp: `Easy`, `Normal`, `Hard`, `EX`. | • Bấm thẳng vào nút độ khó (`Easy`/`Normal`/`Hard`/`EX`) để vào trận đấu boss.<br>• Có 15 vé Bonus Sorties mỗi ngày. | • Boss Fleets riêng biệt theo từng mức độ khó. |
| **6** | **Coalition Battle (Đa hạm đội)** | *Light & Shadow Fashion Shoot!* | **2 Chế độ**:<br>• Solo Challenge (1 Fleet)<br>• Coalition Battle: Triển khai nhiều Fleet cùng lúc (`Hard`: 3 fleet, `SP`: 4 fleet, `EX`: 5 fleet!). | • Chọn chế độ Solo hoặc Coalition $\rightarrow$ Chọn mức độ khó (Easy, Normal, Hard, SP, EX). | • Multi-fleet Dedicated Slot: Xếp liên hoàn từ 3 đến 5 đội hình độc lập. |

---

## 3. Phân tích hiện trạng Codebase & Nguyên nhân gốc rễ (Root Cause)

### 3.1. Sai lầm phân loại trong `module/campaign/run.py`
Tại dòng 394 của `CampaignRun.run()`:
```python
# Azdaily fork: FleetScheduler refreshes the shipyard research
# target cache and, for main chapters, arranges farm fleets on the
# formation screen before entering the map (the select-fleet popup
# does not allow member editing there).
try:
    from module.fleet_scheduler.scheduler import FleetScheduler
    FleetScheduler(self.config, device=self.device).before_stage()
except Exception as e:
    logger.warning(f'FleetScheduler before_stage error: {e}')
```
- `before_stage()` được gọi không có tham số `name` hay `mode` của ải hiện tại.
- Mọi logic nhận biết chỉ phụ thuộc vào `self.config.Campaign_Event`.

### 3.2. Giả định sai trong `module/fleet_scheduler/scheduler.py`
Tại hàm `before_stage()`:
```python
folder = getattr(self.config, 'Campaign_Event', '')
number_arg = 'MainNumber' if folder == 'campaign_main' else 'Number'
fleets = self.farm_fleets(self.config.data, number_arg=number_arg)
...
if folder == 'campaign_main':
    fleets = self._alternate_order(fleets)
    return self.assign_on_formation(fleets)
return False
```
- **Lỗi 1:** Đánh đồng `folder == 'campaign_main'` với "ải dùng màn hình Formation". Nếu người dùng đi Main Hard (`mode='hard'`), màn hình Formation không áp dụng được cho Main Hard!
- **Lỗi 2:** Bỏ qua toàn bộ Event Normal (`folder != 'campaign_main'`), trả về `False` ngay lập tức, không thực hiện `assign_on_formation` cho Event A/B hay T1-T3 (Part 1).

### 3.3. Xung đột tại `module/map/map_fleet_preparation.py`
Tại hàm `FleetPreparation.fleet_preparation()`:
```python
if getattr(self.config, 'Campaign_Event', 'campaign_main') != 'campaign_main':
    from module.fleet_scheduler.scheduler import FleetScheduler
    FleetScheduler(self.config, device=self.device).apply_on_preparation(
        role_fleets=(self.config.Fleet_Fleet1, self.config.Fleet_Fleet2))
```
- **Lỗi 3:** Gọi `apply_on_preparation()` cho tất cả các Event maps mà không quan tâm ải đó là Normal hay Hard.
- Khi vào Event Normal (A1-B3, T1-T3), `apply_on_preparation()` cố tìm `_slot_button(role, suffix)`. Do giao diện Event Normal là thanh dropdown giống Main Normal, các button slot này không tồn tại, gây lỗi hoặc click loạn xạ.
- Khi vào Hard mode, upstream ALAS lại có đoạn:
```python
self.map_is_hard_mode = h1 or h2 or h3
if self.map_is_hard_mode:
    logger.info('Hard Campaign. No fleet preparation')
    return False
```
ngăn hoàn toàn việc xếp tàu tự động trên Hard mode.

---

## 4. Thiết kế giải pháp kỹ thuật (Technical Architecture & Solution Design)

### 4.1. Bộ phân loại chế độ ải chuẩn mực (`StageFleetModeClassifier`)
Tạo một cơ chế chuẩn để xác định chính xác một ải là **PRESET_FORMATION** (Normal) hay **DEDICATED_HARD_SLOT** (Hard/SP):

```python
from enum import Enum

class StageFleetMode(Enum):
    PRESET_FORMATION = 'preset_formation'  # Dùng Formation 6 fleet ngoài sảnh + dropdown chọn fleet
    DEDICATED_SLOT = 'dedicated_slot'      # Bấm slot tàu trực tiếp trên màn hình Prep, có hull/stat check

def classify_stage_fleet_mode(folder: str, stage_name: str, mode: str = 'normal') -> StageFleetMode:
    """
    Xác định chế độ xếp đội hình chuẩn cho một ải.
    
    Args:
        folder (str): Tên folder chiến dịch (vd: 'campaign_main', 'event_20231026_cn').
        stage_name (str): Tên ải viết thường (vd: '7-2', 'a1', 'b3', 'c2', 'd3', 't1', 't6', 'sp').
        mode (str): 'normal' hoặc 'hard'.
    """
    stage_name = stage_name.lower().strip()
    
    # 1. Ải SP luôn là Dedicated Slot
    if 'sp' in stage_name:
        return StageFleetMode.DEDICATED_SLOT
        
    # 2. Main Campaign
    if folder == 'campaign_main':
        if mode == 'hard':
            return StageFleetMode.DEDICATED_SLOT
        return StageFleetMode.PRESET_FORMATION
        
    # 3. Event Maps
    # Event truyền thống (như Light-Chasing Sea of Stars):
    # A1..A3, B1..B3 = Normal (Preset)
    # C1..C3, D1..D3 = Hard (Dedicated)
    if stage_name.startswith(('a', 'b')):
        return StageFleetMode.PRESET_FORMATION
    if stage_name.startswith(('c', 'd')):
        return StageFleetMode.DEDICATED_SLOT
        
    # Event tuyến tính / sidebar (như Tempesta):
    # T1..T3 (Part 1) = Normal (Preset)
    # T4..T6 (Part 2) = Hard (Dedicated)
    if stage_name in ('t1', 't2', 't3', '1', '2', '3'):
        return StageFleetMode.PRESET_FORMATION
    if stage_name in ('t4', 't5', 't6', '4', '5', '6'):
        return StageFleetMode.DEDICATED_SLOT

    # Collab gathering (Atelier Ryza):
    if stage_name.startswith('th'):
        return StageFleetMode.DEDICATED_SLOT
        
    # Fallback theo mode khai báo
    return StageFleetMode.DEDICATED_SLOT if mode == 'hard' else StageFleetMode.PRESET_FORMATION
```

---

### 4.2. Luồng xử lý cho Normal Mode (Preset Formation Flow)

**Áp dụng:** Main Normal (1-15), Event Normal (A1-B3, T1-T3 / Part 1).

1. **Giai đoạn trước khi vào ải (`before_stage`):**
   - Xác định fleet index mà người dùng đã chỉ định chạy ải (ví dụ `Fleet_Fleet1 = 5` hoặc `FarmFleet1.Number = 5`).
   - Chuyển hướng về màn hình chính $\rightarrow$ vào `page_fleet` (Formation screen).
   - Chọn Fleet tương ứng thông qua dropdown hoặc swipe.
   - Gọi `assign_on_formation(fleets)`:
     - Kiểm tra từng slot được chỉ định trong config (`Backline1`, `Flagship`, `Vanguard1`, `Vanguard2`, `Vanguard3`...).
     - Nếu cần rotate hoặc fill slot trống: mở dock của slot đó, filter faction/research, chọn tàu đạt chuẩn và xác nhận.
2. **Giai đoạn chuẩn bị xuất kích (`fleet_preparation`):**
   - Khi giao diện Prep Bar hiện lên, hệ thống chỉ cần dùng `FleetOperator.ensure_to_be(index)` để đảm bảo dropdown Fleet 1/Fleet 2 chọn đúng số fleet đã xếp ở Formation.
   - **Tuyệt đối không** cố chạm vào các slot tàu trên màn hình này.

---

### 4.3. Luồng xử lý cho Hard Mode & SP Map (Dedicated Slot Flow)

**Áp dụng:** Main Hard (1-13), Event Hard (C1-D3, T4-T6 / Part 2), Event SP.

1. **Giai đoạn trước khi vào ải (`before_stage`):**
   - Bỏ qua bước vào Formation sảnh chính (vì Formation sảnh chính không có tác dụng với Hard/SP mode).
2. **Giai đoạn chuẩn bị xuất kích (`fleet_preparation`):**
   - Mở màn hình chuẩn bị của ải Hard/SP.
   - Đọc danh sách các slot cần điều chỉnh từ `FleetScheduler` config.
   - **Kiểm tra ràng buộc loại tàu (Hull Type):**
     - Mỗi slot trong Hard mode chỉ chấp nhận một số hull nhất định (ví dụ: Flagship chỉ nhận BB/BC). Khi mở Dock từ slot đó, game đã tự filter hull hoặc hệ thống phải tôn trọng hull của slot đó.
   - **Thực hiện chọn tàu cho slot:**
     - Chạm vào slot tàu $\rightarrow$ mở Dock.
     - Lọc theo faction yêu cầu + level hợp lệ.
     - Chọn tàu $\rightarrow$ Confirm.
   - **Kiểm tra chỉ số (Stat Satisfaction Check):**
     - Đọc trạng thái `is_hard_satisfied()` (vạch cam hiển thị trên thanh điều kiện chỉ số).
     - Nếu chưa thỏa mãn chỉ số (chưa đủ Stat): cảnh báo người chơi hoặc có cơ chế bù tàu có chỉ số cao (high level / high stat) vào các slot `keep`.

---

## 5. Kế hoạch triển khai chi tiết (Implementation Phases)

### Phase 1: Chuẩn hóa phân loại & Refactor điều kiện kích hoạt
- **Mục tiêu:** Tách biệt hoàn toàn luồng Preset vs Dedicated, sửa các điểm bug gây gọi nhầm hàm.
- **Các bước:**
  1. Tạo hàm phân loại `classify_stage_fleet_mode(folder, stage_name, mode)` và tích hợp vào module map/campaign.
  2. Cập nhật `CampaignRun.run()`: truyền đầy đủ ngữ cảnh (`name`, `folder`, `mode`) vào `FleetScheduler.before_stage()`.
  3. Cập nhật `FleetScheduler.before_stage()`: nếu `StageFleetMode == PRESET_FORMATION` $\rightarrow$ thực hiện `assign_on_formation()`, kể cả khi đó là Event A/B hay T1-T3 (Part 1).
  4. Cập nhật `FleetPreparation.fleet_preparation()`: chỉ gọi `apply_on_preparation()` khi `StageFleetMode == DEDICATED_SLOT`. Nếu là `PRESET_FORMATION`, chỉ thực hiện chọn dropdown fleet.

### Phase 2: Hoàn thiện logic chọn tàu trong Hard Mode & SP
- **Mục tiêu:** Xử lý an toàn khi đổi tàu trong Hard/SP mode mà không vi phạm Hull Type và Stat Limit.
- **Các bước:**
  1. Kiểm tra tọa độ chính xác của các slot trên màn hình Hard Preparation (Fleet 1 Mob & Fleet 2 Boss).
  2. Bổ sung cơ chế bảo vệ: nếu slot sau khi chọn tàu làm `is_hard_satisfied() == False` $\rightarrow$ rollback hoặc cảnh báo an toàn, không cố xuất kích dẫn đến lỗi kẹt giao diện.
  3. Hỗ trợ nút "Recommend" (Tự động đề xuất của game) như một phương án dự phòng khi slot thiếu tàu đạt chuẩn chỉ số.

### Phase 3: Điều hướng bản đồ Event (Traditional Arrow Navigation vs Sidebar Navigation)
- **Mục tiêu:** Nhận diện và chuyển tab mượt mà cho cả 2 loại event.
- **Các bước:**
  1. Trong `campaign_ensure_chapter`: đối với event dạng Tempesta, kiểm tra sự hiện diện của Sidebar Tabs (`Part 1`, `Part 2`, `SP`, `EX`) thay vì chỉ dùng `CHAPTER_PREV` / `CHAPTER_NEXT`.
  2. Bổ sung assets / button area cho các tab `Part 1`, `Part 2`, `SP`, `EX` bên trái màn hình.

---

## 6. Ma trận kiểm thử (Test Plan & Verification Matrix)

| Test Case ID | Kịch bản thử nghiệm | Chế độ | Hành vi mong đợi |
|---|---|---|---|
| `TC-FLEET-01` | Chạy ải Main Chapter 12-4 Normal | `PRESET_FORMATION` | Ghé màn Formation ngoài sảnh, xếp fleet 5/6, vào ải chọn dropdown Fleet 5. Không click slot prep. |
| `TC-FLEET-02` | Chạy ải Event T1/T2/T3 (Part 1) hoặc A1/B1 | `PRESET_FORMATION` | Ghé màn Formation ngoài sảnh, xếp fleet 5/6 theo faction config, vào ải chọn dropdown Fleet 5. Không click slot prep. |
| `TC-FLEET-03` | Chạy ải Event T4/T5/T6 (Part 2) hoặc C1/D1 | `DEDICATED_SLOT` | Bỏ qua Formation sảnh; vào thẳng prep ải, bấm slot mở Dock, chọn tàu đúng hull/faction, kiểm tra vạch cam chỉ số thỏa mãn trước khi bấm Sortie. |
| `TC-FLEET-04` | Chạy ải Event SP daily | `DEDICATED_SLOT` | Nhận diện là SP, thao tác trực tiếp trên màn hình Prep của SP map. |
| `TC-FLEET-05` | Chạy Main Hard (ví dụ 11-4 Hard) | `DEDICATED_SLOT` | Không ghé Formation sảnh; tôn trọng cơ chế Hard mode của ải chính. |

---

## 7. Tài liệu & Tham chiếu
- Wiki Event Tempesta: https://azurlane.koumakan.jp/wiki/Tempesta_and_the_Fountain_of_Youth#tabber-T1
- Wiki Event Light-Chasing Sea of Stars: https://azurlane.koumakan.jp/wiki/Light-Chasing_Sea_of_Stars
- Ảnh chụp màn hình giao diện Tempesta: `/home/thuanc177/.t3/userdata/attachments/fc948704-fae9-4a71-a97e-105188b2045d-c6ce5e75-41b0-4d10-aa61-78b1307a47f6.png`
- Spec gốc FleetScheduler v1: `docs/superpowers/specs/2026-10-30-fleetscheduler-auto-assign.md`
- Spec FleetScheduler v3: `docs/superpowers/specs/2026-10-31-fleetscheduler-v3.md`
- Module mã nguồn:
  - `module/campaign/run.py`
  - `module/campaign/campaign_ui.py`
  - `module/map/map_fleet_preparation.py`
  - `module/fleet_scheduler/scheduler.py`
