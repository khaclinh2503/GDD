# Mổ Xẻ Game Thật: Helix Jump

> Developer: Voodoo | Platform: iOS, Android | Launch: 2018
> Genre: Hyper Casual | Downloads: 800 triệu+

---

## Mục lục

1. [Game Overview](#1-game-overview)
2. [Core Loop Analysis](#2-core-loop-analysis)
3. [Mechanic Breakdown](#3-mechanic-breakdown)
4. [Difficulty & Balance](#4-difficulty--balance)
5. [Progression System](#5-progression-system)
6. [Monetization Design](#6-monetization-design)
7. [Voodoo Design Philosophy](#7-voodoo-design-philosophy)
8. [Bài học rút ra](#8-bài-học-rút-ra)

---

## 1. Game Overview

| Mục | Nội dung |
|---|---|
| **Title** | Helix Jump |
| **Developer** | Voodoo |
| **Genre** | Hyper Casual |
| **Platform** | iOS, Android |
| **Target Audience** | Tất cả mọi người, 10–40 tuổi |
| **Core Fantasy** | Thả bóng xuống, cảm giác satisfying khi xuyên qua gap |
| **USP** | 1 mechanic duy nhất, feedback cực satisfying, replayable vô hạn |
| **Downloads** | 800 triệu+ kể từ 2018 |

---

## 2. Core Loop Analysis

### Inner Loop (3–5 giây)
```
Nhìn gap → Swipe xoay tower → Bóng rơi qua gap → Visual/sound feedback
```

### Middle Loop (30 giây — 1 level)
```
Start → Xoay tower → Bóng xuống từng tầng → Hết tầng → Level complete
```

### Outer Loop (phiên chơi)
```
Chơi nhiều level → Nhận coin từ mission → Unlock skin mới
```

### Đặc điểm cốt lõi

- **Average level length: ~30 giây** — đây là số Voodoo chủ đích thiết kế
- Restart cực nhanh — tap 1 cái là chơi lại ngay
- Không có loading, không có animation dài

---

## 3. Mechanic Breakdown

### Primary Mechanic
> **Swipe trái/phải để xoay cái tower. Bóng tự rơi xuống. Đưa bóng qua các gap để xuống tầng dưới.**

Đây là toàn bộ mechanic. Không có gì thêm ở core.

```
Player control: XOÁ TOWER (không phải bóng)
Bóng:          Tự động rơi xuống theo trọng lực
Gap:           Chỗ hở trên mỗi tầng — bóng phải đi qua
Platform:      Phần đặc của tầng — bóng chạm vào = game over
```

### Tại sao "xoay tower thay vì điều khiển bóng" là genius?

```
Nếu điều khiển bóng: → Cần precision cao → Frustrating
Nếu xoay tower:      → Gap di chuyển lại gần bóng → Cảm giác control tốt hơn
                        → Cùng 1 kết quả nhưng dễ hơn về mặt cảm giác
```

### Secondary Mechanic — Color System

| Màu | Ý nghĩa |
|---|---|
| **Màu thường** | Platform bình thường — chạm vào = chết |
| **Màu đỏ/tối** | Platform nguy hiểm — KHÔNG được chạm |
| **Fireball mode** | Khi bóng xuyên qua nhiều tầng liên tiếp → bốc lửa → có thể phá platform |

### Fireball Mode — Streak Mechanic

```
Bóng rơi qua gap liên tiếp không chạm platform
    ↓
Streak đủ dài → Bóng bốc lửa (Fireball)
    ↓
Trong trạng thái Fireball: bóng phá được platform bình thường
    ↓
Cảm giác power rush + visual satisfying cực mạnh
```

> Fireball tạo ra **unexpected reward** — người chơi không chủ đích tạo ra nhưng khi xảy ra thì cực satisfying.

### Platform Variations (tăng dần theo level)

| Loại platform | Mô tả |
|---|---|
| **Standard** | Gap cố định, bóng rơi qua |
| **Narrow gap** | Gap nhỏ hơn → cần chính xác hơn |
| **Moving platform** | Tầng xoay chậm → gap di chuyển |
| **Multi-gap** | Nhiều gap nhỏ → chọn cái nào |
| **Red zone** | Vùng đỏ rộng → ít gap hơn |

---

## 4. Difficulty & Balance

### Difficulty Model

```
Độ khó
  |                               /\/\
  |                          /\/\/
  |                     /\/\/
  |                /\/\/
  |           /\/\/
  |      /\/\/
  |_/\/\/
  +----------------------------------------→ Level
  
  Gap size giảm dần + Moving platform xuất hiện + Red zone nhiều hơn
```

### 3 Parameters Voodoo điều chỉnh

```
1. Gap size      — gap nhỏ hơn = khó hơn
2. Platform màu  — red zone nhiều hơn = ít chỗ an toàn hơn
3. Platform speed — tầng xoay nhanh hơn = khó predict hơn
```

### Balance Key Insight

> "Average level length là ~30 giây để engage người chơi nhanh"

Voodoo test kỹ:
- Level quá ngắn (<15s) → không satisfying khi thắng
- Level quá dài (>60s) → frustrating khi thua
- **30 giây là sweet spot** → cảm giác invested nhưng không đau khi restart

### Difficulty vs Restart Rate

```
Quá khó → nhiều restart → ad impression nhiều → revenue tăng ngắn hạn
Quá khó → frustration → uninstall → revenue mất dài hạn

Voodoo balance: đủ khó để retry, không khó đến mức uninstall
```

---

## 5. Progression System

### Không có level-based progression truyền thống

Helix Jump dùng **score-based progression**:
- Không có "Level 1, Level 2" rõ ràng
- Board generate **ngẫu nhiên** trong khuôn khổ difficulty tăng dần
- Người chơi track bằng **số tầng đã vượt qua** trong session

### Coin & Skin System

```
Chơi game → Hoàn thành Mission → Nhận Coin
Coin → Unlock Ball skin (27 skin)
Skin: 100% cosmetic, không ảnh hưởng gameplay
```

### Mission Types

| Mission | Ví dụ |
|---|---|
| Score | Vượt qua 50 tầng trong 1 run |
| Streak | Tạo Fireball mode 3 lần |
| Session | Chơi 5 game trong ngày |
| Survive | Không chết trong 20 tầng liên tiếp |

---

## 6. Monetization Design

### Model — Ads-heavy (chuẩn Voodoo)

```
Hoàn toàn free
    ↓
Không có lives, không có energy
    ↓
Chơi bao nhiêu cũng được
    ↓
Revenue = Ads
```

### Ad Placement

| Loại Ad | Thời điểm |
|---|---|
| **Interstitial** | Sau mỗi N lần chết/level |
| **Rewarded** | Xem ad để nhận thêm coin / tiếp tục run |
| **Banner** | Màn hình game over (ít intrusive) |

### Tại sao không có IAP lớn?

Helix Jump là **ad-monetized game** thuần túy:
- Target audience quá rộng → IAP conversion rate thấp
- Session cực ngắn → Giá trị per-user không đủ để push IAP
- Thay vào đó: **nhiều user × nhiều ad** = revenue

### Revenue Model so sánh

```
Candy Crush:    ít user cao giá trị → IAP heavy
Helix Jump:     nhiều user thấp giá trị → Ad heavy
```

---

## 7. Voodoo Design Philosophy

Voodoo là publisher hyper casual lớn nhất thế giới. Helix Jump là game định nghĩa triết lý của họ:

### "Snackable Game" Framework

Voodoo định nghĩa snackable game cần:

```
1. Understand in 3 seconds      — không cần tutorial
2. First session < 2 minutes    — hook ngay
3. Restart in 1 tap             — zero friction
4. Satisfying feedback          — visual + sound mạnh
5. "One more try" feeling       — không bao giờ cảm thấy "đủ rồi"
```

### Prototype → Test → Kill nhanh

Voodoo không invest nhiều vào 1 game. Họ:
1. Prototype trong 1–2 tuần
2. Chạy CPI test (cost per install)
3. Nếu CPI > threshold → kill ngay
4. Nếu CPI tốt → build full → publish

> Helix Jump pass test với CPI cực thấp → được build full.

---

## 8. Bài học rút ra

| Bài học | Chi tiết |
|---|---|
| **1 mechanic đủ tốt là đủ** | Helix Jump chỉ có 1 mechanic nhưng 800M downloads |
| **Xoay thế giới thay vì xoay nhân vật** | Inversion of control tạo cảm giác easier + unique |
| **30 giây là session sweet spot** | Vừa đủ invested, vừa đủ fast để retry |
| **Unexpected reward > expected reward** | Fireball mode tạo surprise rush mà không break gameplay |
| **Feedback là vũ khí chính** | Satisfying sound + visual > complexity |
| **Randomized layout = replayable vô hạn** | Không bao giờ chơi 2 run y hệt nhau |
| **Zero friction restart** | Mỗi giây delay sau death = churn risk |

---

## Nguồn tham khảo

- [Top 10 Hyper-Casual Mechanics - Ejaw](https://ejaw.net/top-10-hyper-casual-mechanics/)
- [How to Make Hyper-Casual Games - Mainleaf](https://mainleaf.com/how-to-make-hyper-casual-games/)
- [Timelines to Build Games Like Helix Jump - Antier Solutions](https://www.antiersolutions.com/blogs/how-hypercasual-games-like-helix-jump-are-built-development-timelines-scope-and-strategy/)
- [Snackability: How to Make a Snackable Game - Voodoo Blog](https://blog.voodoo.io/articles/how-to-make-a-snackable-game)
- [Helix Jump Tips & Strategy - LevelWinner](https://www.levelwinner.com/helix-jump-voodoo-cheats-tips-hints-get-super-high-score/)
