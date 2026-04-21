# Mổ Xẻ Game Thật: Royal Match

> Developer: Dream Games | Platform: iOS, Android | Launch: 2021
> Genre: Casual / Match-3 Puzzle | Revenue 2024: $1.4 tỷ

---

## Mục lục

1. [Game Overview](#1-game-overview)
2. [Core Loop Analysis](#2-core-loop-analysis)
3. [Mechanic Breakdown](#3-mechanic-breakdown)
4. [Level Design & Progression](#4-level-design--progression)
5. [Meta Layer — Castle Decoration](#5-meta-layer--castle-decoration)
6. [Balance Analysis](#6-balance-analysis)
7. [Monetization Design](#7-monetization-design)
8. [Royal Match vs Candy Crush — So sánh](#8-royal-match-vs-candy-crush--so-sánh)
9. [Bài học rút ra](#9-bài-học-rút-ra)

---

## 1. Game Overview

| Mục | Nội dung |
|---|---|
| **Title** | Royal Match |
| **Developer** | Dream Games (Turkey) |
| **Genre** | Casual / Match-3 Puzzle |
| **Platform** | iOS, Android |
| **Target Audience** | 25–45 tuổi, casual player, thích decor/building |
| **Core Fantasy** | Giải puzzle → Xây dựng & trang trí lâu đài hoàng gia |
| **USP** | Match-3 sạch, ít frustration + meta layer decoration hấp dẫn |
| **Revenue** | $1.4 tỷ năm 2024 — top-grossing mobile game |

---

## 2. Core Loop Analysis

### Inner Loop (giây)
```
Quan sát board → Chọn match → Tap → Kích hoạt → Cascade
```

### Middle Loop (phút)
```
Vào level → Match để đạt objective → Hoàn thành → Nhận Star → Qua level
```

### Outer Loop (ngày/tuần)
```
Dùng Star → Hoàn thành Castle Task → Mở decoration mới → Mở Area mới
```

### Sơ đồ 3 tầng
```
[OUTER]  Castle Area ──→ Decorate Room ──→ Mở Area mới
              ↑
[MIDDLE] Level ──→ Objective ──→ Win ──→ Nhận Star
              ↑
[INNER]  Match ──→ Booster ──→ Cascade ──→ Clear
```

---

## 3. Mechanic Breakdown

### Primary Mechanic
> **Match ≥3 cùng màu để clear objective trong giới hạn moves**

Giống Candy Crush nhưng **sạch hơn** — board không bị overwhelm bởi quá nhiều loại blocker cùng lúc.

---

### Secondary Mechanics — Power-ups (tạo bằng match pattern)

| Power-up | Cách tạo | Hiệu ứng |
|---|---|---|
| **Rocket** | Match 4 thẳng hàng | Xóa cả hàng hoặc cột |
| **TNT** | Match 5 hình T/L | Nổ vùng 5x5 |
| **Propeller** | Match 4 hình vuông 2x2 | Bay đến vị trí cần nhất, xóa |
| **Light Ball** | Match 5 thẳng hàng | Xóa toàn bộ 1 màu (giống Color Bomb) |

#### Combo Power-up

| Combo | Kết quả |
|---|---|
| Rocket + Rocket | Xóa 1 hàng + 1 cột cùng lúc |
| Rocket + TNT | TNT nổ 3 hàng + 3 cột |
| TNT + TNT | Nổ vùng cực lớn |
| Light Ball + bất kỳ | Toàn bộ candy màu đó biến thành power-up tương ứng |

> **Điểm khác biệt lớn với Candy Crush:** Trong lúc cascade đang chạy, người chơi vẫn có thể match tiếp — tăng agency và tốc độ gameplay.

---

### Secondary Mechanics — Blockers

Royal Match giới thiệu blocker **chậm hơn và rõ ràng hơn** Candy Crush:

| Blocker | Mô tả |
|---|---|
| **Box** | Cần hit 1 lần để xóa |
| **Crate** | Cần hit 2 lần |
| **Stone** | Không thể match trực tiếp, chỉ xóa bằng power-up |
| **Egg** | Ủ qua N moves để nở |
| **Mail** | Cần đưa xuống đáy board |

---

### Tertiary Mechanics — Boosters (trước level)

| Booster | Hiệu ứng |
|---|---|
| **Arrow** | Đặt sẵn Rocket trên board |
| **Cannon** | Đặt sẵn TNT trên board |
| **Jester Hat** | +2 moves |
| **Royal Hammer** | Xóa 1 ô bất kỳ trong level |

#### Butler's Gift (từ level 32)
> Thắng liên tiếp N level → nhận booster miễn phí cho level tiếp theo.
> Càng streak dài → booster càng mạnh.

---

## 4. Level Design & Progression

### Các loại Objective

| Objective | Mô tả |
|---|---|
| **Clear items** | Xóa số lượng item nhất định (grass, flower...) |
| **Collect** | Thu thập candy/item rơi xuống đáy |
| **Remove blocker** | Phá hết box/crate/stone |
| **Multi-objective** | Kết hợp 2–3 mục tiêu cùng lúc |

### Board Design Philosophy

Dream Games thiết kế board với nguyên tắc:
1. **Mỗi level có 1 ý tưởng trung tâm** — không nhét quá nhiều mechanic cùng lúc
2. **Visual clarity** — người chơi nhìn là hiểu ngay cần làm gì
3. **Tutorial tích hợp** — level đầu của mechanic mới luôn có solution path rõ ràng

### Mechanic Drip

```
Level 1–10   : Match cơ bản, Rocket
Level 11–20  : TNT xuất hiện
Level 21–30  : Propeller, combo power-up
Level 31–50  : Blocker đa tầng, multi-objective
Level 51+    : Board shape phức tạp, time-limited elements
```

---

## 5. Meta Layer — Castle Decoration

Đây là điểm **khác biệt lớn nhất** của Royal Match so với Candy Crush.

### Vòng lặp Meta

```
Win level → Nhận 1 Star
     ↓
Dùng Star hoàn thành Castle Task (1–3 stars/task)
     ↓
Chọn decoration option (thường có 2–3 lựa chọn)
     ↓
Animation xây dựng/trang trí đẹp mắt
     ↓
Mở task mới trong area
     ↓
Hoàn thành hết area → Mở area mới
```

### Tại sao Meta Layer hiệu quả?

| Lý do | Chi tiết |
|---|---|
| **Ownership** | Người chơi cảm thấy lâu đài là "của mình" |
| **Visual progress** | Thấy kết quả ngay lập tức sau mỗi level |
| **Choice** | Chọn decoration tạo cảm giác sáng tạo cá nhân |
| **Infinite content** | King thêm area liên tục → không bao giờ hết việc làm |
| **Pull để chơi tiếp** | "Chỉ cần 1 star nữa là xong căn phòng này" |

---

## 6. Balance Analysis

### Difficulty Philosophy

Royal Match chủ đích **ít frustrating hơn Candy Crush**:

```
Candy Crush: Khó → Rất khó → Wall dài → Easy (spike mạnh)
Royal Match: Khó vừa → Khó hơn chút → Relief → Khó vừa (curve mượt hơn)
```

### Flow Zone Design

Dream Games nhắm đến việc giữ người chơi trong **challenge zone** nhiều hơn:
- Ít "impossible level" kiểu Candy Crush
- Wall có nhưng không kéo dài nhiều ngày
- Nếu thua 3+ lần: game ngầm cho board setup thuận lợi hơn (DDA)

### MDA Analysis

| Tầng | Royal Match |
|---|---|
| **Mechanics** | Match, power-up, cascade, blocker rules |
| **Dynamics** | Power-up combo, chain clear, streak reward |
| **Aesthetics** | Thỏa mãn, elegant, cảm giác hoàng gia/sang trọng |

### Butler Streak System

```
Thắng 1 level → Butler mang quà nhỏ
Thắng 3 liên tiếp → Quà lớn hơn
Thắng 5 liên tiếp → Booster mạnh cho level tiếp

Thua → Reset streak → Bắt đầu lại
```

> Streak system tạo **loss aversion** — người chơi không muốn phá streak → retry nhiều hơn.

---

## 7. Monetization Design

### Model tổng quan

```
Free to Play
    ↓
Lives System (5 lives, hồi 30 phút/1 life)
    ↓
Coin là hard currency (mua bằng tiền thật)
    ↓
Dùng Coin mua: Extra Moves / Boosters / Lives
```

### Revenue Streams

| Nguồn | Cơ chế |
|---|---|
| **Coin IAP** | Pack coin nhiều mức giá |
| **Extra Moves** | +5 moves khi gần thắng |
| **Royal Pass** | Battle pass $7.99–$9.99/tháng |
| **Event Offers** | Bundle giảm giá trong limited-time event |
| **Starter Pack** | Offer đặc biệt cho người chơi mới |
| **Rewarded Ads** | Xem ad lấy thêm lives/coin |

### Royal Pass ($219/năm — tier cao nhất)

- Unlock exclusive decoration
- Coin bonus hàng ngày
- Extra moves không giới hạn trong 1 số level
- Đây là subscription model cao cấp nhất trong match-3

### Conversion Funnel

```
[Day 1]  Chơi free → Thấy meta layer → Muốn xây tiếp
[Day 3]  Gặp level khó → Hết lives → Mua lives lần đầu (thường là pack nhỏ)
[Day 7]  Quen chi tiêu → Mua coin pack lớn hơn
[Day 30] Subscriber Royal Pass → Retention cực cao
```

---

## 8. Royal Match vs Candy Crush — So sánh

| Tiêu chí | Candy Crush | Royal Match |
|---|---|---|
| **Launch** | 2012 | 2021 |
| **Difficulty** | Có wall cứng, spike mạnh | Mượt hơn, ít frustration |
| **Agency** | Chờ cascade xong mới match được | Match được trong lúc cascade |
| **Meta layer** | World map đơn giản | Castle decoration sâu |
| **Social** | Friends leaderboard | Ít social hơn |
| **Monetization** | Lives + Extra moves | Lives + Extra moves + Royal Pass |
| **Ads** | Nhiều | Ít hơn, rewarded chủ yếu |
| **Revenue model** | IAP focused | IAP + Subscription |
| **Feel** | Colorful, chaotic | Clean, elegant, hoàng gia |
| **Revenue 2024** | ~$500M | ~$1.4 tỷ |

> Royal Match **học từ sai lầm của Candy Crush** và cải tiến từng điểm friction.

---

## 9. Bài học rút ra

| Bài học | Chi tiết |
|---|---|
| **Meta layer tăng D30 retention mạnh** | Người chơi có lý do quay lại ngoài puzzle |
| **Ít frustration = nhiều tiền hơn** | Dream Games chứng minh bằng $1.4B |
| **Agency trong gameplay** | Cho phép match trong cascade = cảm giác control tốt hơn |
| **Streak system tạo loss aversion** | Butler gift khuyến khích retry tự nhiên |
| **Clean UI/UX là lợi thế** | Ít noise → focus vào gameplay |
| **Subscription > one-time IAP** | Royal Pass tạo recurring revenue ổn định |

---

## Nguồn tham khảo

- [Game Analysis of Royal Match - Medium](https://medium.com/@ekinmelissezer/game-analysis-for-royal-match-and-toon-blast-9c4bff8ef48b)
- [Design Deep Dive: Royal Match - Unity LevelUp](https://medium.com/ironsource-levelup/design-deep-dive-02-royal-match-948f7af96f04)
- [Design Decisions That Made Royal Match Top-Grossing - Cubix](https://www.cubix.co/blog/the-design-decisions-that-made-royal-match-a-top-grossing-game/)
- [Royal Match Revenue Analysis - Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/royal-match-analysis)
- [Royal Match Deep Dive - Naavik](https://naavik.co/deep-dives/royal-match/)
- [Funovus: What Designers Can Learn From Royal Match](https://www.funovus.com/blogs/royal-match-dominates-match-3-what-can-all-designers-learn/)
