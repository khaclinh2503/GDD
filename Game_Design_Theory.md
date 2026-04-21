# Game Design Theory — Casual / Hyper Casual / Puzzle

> Tài liệu lý thuyết nền trước khi mổ xẻ game thật.

---

## Mục lục

1. [GDD là gì & Tại sao cần nó](#1-gdd-là-gì--tại-sao-cần-nó)
2. [Cấu trúc GDD Chi Tiết](#2-cấu-trúc-gdd-chi-tiết)
3. [Core Loop Theory](#3-core-loop-theory)
4. [Mechanic Theory](#4-mechanic-theory)
5. [Balance Theory](#5-balance-theory)

---

## 1. GDD là gì & Tại sao cần nó?

### Định nghĩa

GDD (Game Design Document) là **bản thiết kế toàn diện** của một game — giống như bản vẽ kỹ thuật của kiến trúc sư trước khi xây nhà.

Nó trả lời 3 câu hỏi cốt lõi:
- Game này **là gì**? (concept, genre, platform)
- Game này **chơi như thế nào**? (mechanics, rules, progression)
- Game này **cảm giác như thế nào**? (art direction, tone, UX)

### GDD dùng để làm gì?

| Đối tượng | Dùng GDD để... |
|---|---|
| Designer | Giữ vision nhất quán |
| Dev | Biết cần code cái gì |
| Artist | Biết cần làm asset gì |
| Producer | Estimate scope & timeline |

### Các loại GDD

| Loại | Độ dài | Dùng khi |
|---|---|---|
| **One-pager** | 1 trang | Pitch idea nhanh |
| **Concept Doc** | 3–5 trang | Hyper casual / casual mobile |
| **Full GDD** | 20–100+ trang | Game phức tạp, PC/console, mid-core |

### GDD "sống" hay "chết"?

GDD không phải tài liệu viết 1 lần rồi thôi. Nó phải **cập nhật liên tục** theo từng playtest, từng sprint.

> GDD phản ánh game **đang là gì** — không phải game **tưởng tượng ban đầu**.

---

## 2. Cấu trúc GDD Chi Tiết

### Cấu trúc tổng quan

```
GDD
├── 1. Game Overview
├── 2. Core Gameplay (Loop, Win/Lose, Actions)
├── 3. Mechanics (Primary + Secondary)
├── 4. Progression System
├── 5. Difficulty & Balance
├── 6. UI/UX Flow
├── 7. Monetization
└── 8. Art Direction
```

---

### 1. Game Overview

Phần ngắn nhất nhưng quan trọng nhất — ai đọc cũng phải hiểu ngay.

| Mục | Ví dụ |
|---|---|
| Title | Stack Smash |
| Genre | Hyper Casual |
| Platform | iOS / Android |
| Target Audience | 13–35 tuổi, casual player |
| Core Loop | Tap để cắt stack, gom điểm, lên level |
| Unique Selling Point | Vật lý stack đổ tự nhiên, satisfying |

---

### 2. Core Gameplay

**a. Core Loop** — vòng lặp hành động cơ bản nhất
```
Action → Feedback → Reward → Action (lặp lại)
```
> Ví dụ Candy Crush: Match 3 → Nổ kẹo → Điểm/Progress → Match tiếp

**b. Win / Lose Condition**
> Win: Dọn sạch board | Lose: Hết moves

**c. Player Actions**
> Tap, Swipe, Hold, Drag, Tilt...

---

### 3. Mechanics

| Tầng | Là gì | Ví dụ (Candy Crush) |
|---|---|---|
| **Primary Mechanic** | Hành động chính | Match 3 viên kẹo cùng màu |
| **Secondary Mechanic** | Hỗ trợ primary | Booster, combo, special candy |

> Secondary mechanic tạo độ sâu mà không phá vỡ sự đơn giản của primary.

---

### 4. Progression System

Trả lời câu hỏi: **Người chơi tiến về đâu?**

- Level progression (phổ biến nhất ở casual/puzzle)
- Score/leaderboard (phổ biến ở hyper casual)
- Meta progression (unlock skin, nhân vật, world)

---

### 5. Difficulty & Balance

Cần ghi rõ trong GDD:
- Difficulty curve trông như thế nào
- Đâu là điểm "tutorial", "easy", "hard", "wall"
- Cơ chế điều chỉnh độ khó (dynamic difficulty?)

---

### 6. UI/UX Flow

```
Splash Screen → Main Menu → Level Select → Gameplay → Win/Lose Screen → (tiếp tục)
```

---

### 7. Monetization

| Loại | Ví dụ |
|---|---|
| Ads (hyper casual chủ yếu) | Interstitial, Rewarded video |
| IAP | Remove ads, booster, lives |
| Battle Pass | Casual / mid-core |

---

### 8. Art Direction

- Visual style (flat, 2.5D, pixel...)
- Color palette
- References (game tham chiếu)
- Sound / music tone

---

## 3. Core Loop Theory

### Định nghĩa

Core Loop là **vòng lặp hành động nhỏ nhất** mà người chơi thực hiện liên tục trong game.

> Nếu game là một cỗ máy — Core Loop là **động cơ** của nó.

### Cấu trúc cơ bản

```
Challenge → Action → Outcome → Feedback → Reward → New Challenge
```

### 3 Tầng Loop (Meta Loop Structure)

```
OUTER LOOP  (Macro)  — Mục tiêu dài hạn (ngày/tuần)
     ↑
MIDDLE LOOP (Meso)   — Session, level, run (phút)
     ↑
INNER LOOP  (Micro)  — Hành động cơ bản (giây)
```

### Ví dụ theo thể loại

#### Hyper Casual — Stack Ball
| Tầng | Nội dung |
|---|---|
| Inner Loop | Tap → bóng rơi → phá tầng |
| Middle Loop | Phá hết tầng → qua level |
| Outer Loop | Unlock skin mới / beat high score |

#### Casual — Candy Crush
| Tầng | Nội dung |
|---|---|
| Inner Loop | Swap 2 kẹo → match → nổ |
| Middle Loop | Dọn sạch board → qua level |
| Outer Loop | Tiến qua world map / unlock nội dung mới |

#### Puzzle — Monument Valley
| Tầng | Nội dung |
|---|---|
| Inner Loop | Rotate/tap → di chuyển nhân vật |
| Middle Loop | Giải puzzle → qua màn |
| Outer Loop | Khám phá toàn bộ story |

### Công thức Loop tốt — 4 yếu tố bắt buộc

| Yếu tố | Giải thích | Nếu thiếu |
|---|---|---|
| **Clear Goal** | Người chơi biết mình đang làm gì | Confuse, bỏ game |
| **Immediate Feedback** | Phản hồi ngay lập tức (visual, sound) | Cảm giác game "chết" |
| **Variable Reward** | Phần thưởng không đoán trước được | Nhàm chán nhanh |
| **Escalating Challenge** | Thách thức tăng dần | Quá dễ → bỏ |

> **Variable Reward** là yếu tố gây nghiện nhất — não người thích bất ngờ hơn phần thưởng cố định.

### So sánh Loop theo thể loại

| | Hyper Casual | Casual | Puzzle |
|---|---|---|---|
| Inner loop speed | Rất nhanh (1–3s) | Trung bình (5–15s) | Chậm (30s–vài phút) |
| Độ phức tạp action | Cực đơn giản | Trung bình | Phức tạp |
| Nguồn reward chính | Score, visual effect | Star, progress | "Aha moment" |
| Session length | 1–3 phút | 5–15 phút | 10–30 phút |

### Lỗi phổ biến khi thiết kế Loop

- **Loop quá dài** → người chơi không cảm thấy progress
- **Reward quá dễ đoán** → mất cảm giác surprise
- **Feedback yếu** → hành động không có "punch"
- **Không có outer loop** → người chơi chơi 1–2 ngày rồi nghỉ

---

## 4. Mechanic Theory

### Định nghĩa

Mechanic là **quy tắc và hành động** định nghĩa cách người chơi tương tác với game.

> Nếu Core Loop là động cơ — Mechanic là các **bánh răng** bên trong.

### Phân loại Mechanic

#### Tầng 1: Primary / Secondary / Tertiary

| Loại | Là gì | Ví dụ (Angry Birds) |
|---|---|---|
| **Primary** | Hành động chính, lặp đi lặp lại | Kéo dây cung → bắn chim |
| **Secondary** | Bổ trợ, tạo chiều sâu | Chim đặc biệt (bomb, split, speed) |
| **Tertiary** | Meta layer, ngoài gameplay | Upgrade, collect feather, event |

> Rule: Primary phải **cực đơn giản**. Secondary mới được phức tạp.

#### Tầng 2: Phân loại theo kiểu tương tác

| Nhóm | Mechanic | Game ví dụ |
|---|---|---|
| **Input** | Tap, Swipe, Hold, Drag, Tilt | Flappy Bird, Alto's Adventure |
| **Physics** | Gravity, bounce, momentum | Angry Birds, Stack Ball |
| **Pattern** | Match, sort, connect | Candy Crush, Royal Match |
| **Spatial** | Di chuyển, xoay, đặt vị trí | Monument Valley, Tetris |
| **Resource** | Thu thập, quản lý, tiêu thụ | Hay Day, Merge games |
| **Timing** | Chính xác thời điểm | Piano Tiles, Fruit Ninja |

### Mechanic phổ biến theo thể loại

#### Hyper Casual
```
Tap to action     — Helix Jump, Stack
Swipe to move     — Crossy Road
Hold to charge    — Golf Clash
Drag to aim       — Angry Birds (đơn giản hóa)
Avoid obstacles   — Subway Surfers
```

#### Casual
```
Match-3           — Candy Crush, Royal Match
Merge             — Merge Mansion
Bubble shoot      — Bubble Witch
Blast/Pop         — Homescapes
Connect dots      — Flow Free
```

#### Puzzle
```
Slide puzzle      — Unblock Me
Logic grid        — Monument Valley
Physics puzzle    — Cut the Rope
Word/Number       — Wordle, 2048
Sokoban           — Push box style
```

### Nguyên tắc thiết kế Mechanic tốt

**1. Easy to learn, hard to master**
> Học trong 3 giây, master trong hàng giờ.

**2. Meaningful choice**
> Mỗi action của người chơi phải tạo ra sự khác biệt. Không có "nút vô nghĩa".

**3. Consistent rules**
> Nếu block đỏ thì nổ — thì block đỏ phải **luôn luôn** nổ. Không exception bí ẩn.

**4. Clear feedback**
```
Action → Visual feedback + Sound feedback + Score/Progress feedback
```

**5. Mechanic drip (giới thiệu dần dần)**
> Không dump hết mechanic ngay level 1. Mỗi level/màn giới thiệu 1 yếu tố mới.

### Mechanic Drip — Ví dụ Candy Crush

```
Level 1–10   : Match 3 cơ bản
Level 11–20  : Chocolate blocker
Level 21–30  : Jelly layer
Level 31+    : Licorice, conveyor belt...
```

### Mechanic Interaction

```
Mechanic A + Mechanic B = Kết quả thú vị bất ngờ
```

> Ví dụ: Gravity (A) + Bounce (B) = Trajectory puzzle hay hơn từng phần riêng lẻ

---

## 5. Balance Theory

### Định nghĩa

Balance là việc **điều chỉnh các thông số** trong game để tạo ra trải nghiệm vừa thách thức, vừa thỏa mãn — không quá dễ, không quá khó.

> Game mất balance = người chơi bỏ game.

### Framework 1: MDA (Mechanics → Dynamics → Aesthetics)

```
MECHANICS  →  DYNAMICS  →  AESTHETICS
(Rules)       (Behavior)    (Feeling)
```

| Tầng | Là gì | Ví dụ (Candy Crush) |
|---|---|---|
| **Mechanics** | Quy tắc cố định | Match 3 = xóa kẹo |
| **Dynamics** | Hành vi phát sinh khi chơi | Chain reaction, combo |
| **Aesthetics** | Cảm xúc người chơi | Satisfying, hồi hộp, thỏa mãn |

> Khi balance sai Mechanics → Dynamics bị phá → Aesthetics biến mất → người chơi bỏ game.

### Framework 2: Difficulty Curve

```
Độ khó
  |                          /
  |                    /----
  |              /----
  |        /----
  |   /---
  |--
  +--------------------------------→ Thời gian / Level

  Tutorial → Easy → Medium → Hard → Wall → Spike
```

#### Các điểm quan trọng trên curve

| Điểm | Là gì | Nếu sai |
|---|---|---|
| **Tutorial zone** | 3–5 level đầu, không thể thua | Quá khó → người chơi uninstall ngay |
| **Honeymoon zone** | Dễ, satisfying, gây nghiện | Quá ngắn → mất hook |
| **Challenge zone** | Tăng dần, có thể thua nhưng retry | Quá dốc → frustration |
| **Wall** | Điểm chặn có chủ đích (monetization) | Quá sớm → toxic, quá muộn → mất doanh thu |
| **Spike** | Tăng đột ngột tạm thời rồi giảm | Quá nhiều spike → burn out |

### Framework 3: Flow Theory (Csikszentmihalyi)

```
Trục Y: Độ khó game
Trục X: Skill người chơi

  Cao |  Anxiety (quá khó)
      |    \
      |     \  FLOW ZONE
      |      \-----------
      |                  \
      |                   \ Boredom (quá dễ)
  Thấp|______________________
       Thấp              Cao
```

> Mục tiêu của balance: **giữ người chơi trong Flow Zone càng lâu càng tốt.**

### Balance theo thể loại

#### Hyper Casual
```
- Session ngắn → difficulty tăng NHANH (mỗi 10–15s)
- Thua không đau (restart ngay)
- Không có "Wall" cứng — chủ yếu score-based
- Balance chính: tốc độ tăng khó vs thời gian giữ người chơi
```

#### Casual
```
- Level design từng màn riêng biệt
- "Wall" có chủ đích ở level 15–20, 50, 100...
- Lives system tạo friction → push monetization
- Balance chính: số moves/thời gian vs độ khó puzzle
```

#### Puzzle
```
- Mỗi puzzle phải CÓ lời giải (tránh impossible puzzle)
- "Aha moment" phải xuất hiện đủ thường xuyên
- Không có randomness — balance = thiết kế logic
- Balance chính: số bước giải vs số gợi ý cần thiết
```

### Economy Balance

```
EARN (kiếm)  ←→  SPEND (tiêu)  ←→  SINK (mất vĩnh viễn)
```

| | Ví dụ |
|---|---|
| **Earn** | Coin từ level, daily reward, achievement |
| **Spend** | Mua booster, extra moves, lives |
| **Sink** | Booster dùng xong hết, lives hồi theo thời gian |

> Earn > Spend quá nhiều → không cần IAP → mất doanh thu
> Earn < Spend quá nhiều → cảm giác bị "bóc lột" → bỏ game

### Dynamic Difficulty Adjustment (DDA)

Game tự động điều chỉnh độ khó dựa trên hành vi người chơi:

```
Thua 3 lần liên tiếp → tự động giảm số chướng ngại vật
Thắng 5 lần liên tiếp → tự động tăng tốc độ
```

> Candy Crush, Royal Match đều dùng DDA ẩn — người chơi không biết nhưng cảm thấy "game hiểu mình".

### Tóm tắt Balance Theory

```
Balance
├── MDA Framework      → thiết kế từ Mechanics ra Feeling
├── Difficulty Curve   → Tutorial → Honeymoon → Challenge → Wall
├── Flow Theory        → giữ người chơi trong Flow Zone
├── Economy Balance    → Earn / Spend / Sink cân bằng
└── DDA               → tự động điều chỉnh theo hành vi
```

---

## Tổng kết Lý Thuyết Nền

| Phần | Nội dung chính |
|---|---|
| GDD | Blueprint của game, cần update liên tục |
| Cấu trúc GDD | 8 phần từ Overview đến Art Direction |
| Core Loop | 3 tầng Micro/Meso/Macro, 4 yếu tố bắt buộc |
| Mechanic | Primary/Secondary, phân loại theo tương tác, drip dần |
| Balance | MDA + Difficulty Curve + Flow + Economy + DDA |

---

*Tiếp theo: Mổ xẻ game thật — bắt đầu với Candy Crush*
