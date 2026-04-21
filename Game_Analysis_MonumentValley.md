# Mổ Xẻ Game Thật: Monument Valley

> Developer: ustwo games | Platform: iOS, Android | Launch: 2014
> Genre: Puzzle / Art Game | Model: Premium ($3.99)

---

## Mục lục

1. [Game Overview](#1-game-overview)
2. [Core Loop Analysis](#2-core-loop-analysis)
3. [Mechanic Breakdown](#3-mechanic-breakdown)
4. [Level Design Philosophy](#4-level-design-philosophy)
5. [Balance & Difficulty](#5-balance--difficulty)
6. [Monetization Design](#6-monetization-design)
7. [Art & Audio Design](#7-art--audio-design)
8. [Bài học rút ra](#8-bài-học-rút-ra)

---

## 1. Game Overview

| Mục | Nội dung |
|---|---|
| **Title** | Monument Valley |
| **Developer** | ustwo games (UK) |
| **Genre** | Puzzle / Art Game |
| **Platform** | iOS, Android |
| **Target Audience** | Adults, non-gamer, design enthusiast, 20–40 tuổi |
| **Core Fantasy** | Khám phá thế giới kiến trúc bí ẩn, đẹp như tranh |
| **USP** | Impossible architecture puzzle + visual art trải nghiệm |
| **Model** | Premium — $3.99 (không có ads, không có IAP) |
| **Inspiration** | M.C. Escher, Japanese prints, minimalist 3D |

---

## 2. Core Loop Analysis

### Inner Loop (giây — chậm, có chủ đích)
```
Quan sát level → Thử rotate/slide element → Ida di chuyển → Khám phá path mới
```

### Middle Loop (phút)
```
Enter level → Khám phá kiến trúc → Tìm ra Aha moment → Dẫn Ida đến đích → Level complete
```

### Outer Loop (giờ)
```
Hoàn thành chapter → Xem story snippet → Mở chapter mới → Khám phá toàn bộ game
```

### Đặc điểm quan trọng

Monument Valley **không có** outer loop phức tạp:
- Không có progression system
- Không có currency
- Không có daily reward
- **Chỉ có story + puzzle** — và đó là đủ

---

## 3. Mechanic Breakdown

### Primary Mechanic
> **Rotate và slide các phần kiến trúc để tạo path cho Ida đi qua**

Người chơi chỉ có 2 loại action:
1. **Tap vị trí** → Ida đi đến đó (nếu có đường)
2. **Hold & Rotate/Slide lever** → thay đổi cấu trúc level

---

### Mechanic Cốt Lõi: Impossible Architecture

Đây là **innovation lớn nhất** của game:

```
Isometric 3D view với góc nhìn cố định
    ↓
2 mặt phẳng tách biệt trong 3D có thể "kết nối" trong 2D
    ↓
Ida có thể đi giữa 2 mặt phẳng này dù physically impossible
```

**Ví dụ:**
```
Nhìn thẳng:          Thực tế 3D:
   ___                  ___
  |   |                |   |  ← tầng cao
  |___|                     
  |   |  ← trông       |   |  ← tầng thấp (cách nhau)
  |___|    như nối

Nhưng Ida vẫn đi được vì 2D view thấy chúng nối liền
```

> Toàn bộ puzzle xây dựng trên nguyên tắc này.

---

### Secondary Mechanics (theo level)

ustwo thiết kế mỗi level có **1 mechanic trung tâm mới**:

| Level | Mechanic mới |
|---|---|
| Level 1 | Tap đi cơ bản |
| Level 2 | Button trigger cơ chế |
| Level 3 | Sliding wall |
| Level 4 | Walk on walls (defy gravity) |
| Level 5+ | Rotating tower, totem companion, perspective flip |

#### Totem Companion (từ Chapter 3)

- NPC đi cùng Ida
- Đứng trên button để giữ cơ chế
- Ida và Totem phải phối hợp
- Tạo "co-op puzzle" trong 1 người chơi

---

### Constraint Design

ustwo tự áp đặt constraint cứng:

```
1. Mọi góc nhìn phải là bội số của 30° hoặc 120° hoặc thẳng đứng
2. Mỗi màn phải đẹp như 1 tác phẩm nghệ thuật treo tường
3. Không có text instruction — tutorial phải visual-only
4. Không có cách thua vĩnh viễn — mọi move đều reversible
```

> Constraint tạo ra nhất quán về aesthetic mà trở thành identity của game.

---

## 4. Level Design Philosophy

### "Every Screen Is Art"

ustwo yêu cầu mỗi screenshot từ bất kỳ điểm nào trong level **phải đẹp như poster**:

```
Thay vì thiết kế puzzle rồi thêm art
→ ustwo thiết kế art trước, rồi tìm puzzle ẩn bên trong
```

Điều này tạo ra trải nghiệm hoàn toàn khác biệt.

### Không có Wrong Move

```
Thử sai → Không bị phạt → Thử lại
    ↓
Không có lives, không có timer, không có game over
    ↓
Player cảm thấy safe để explore tự do
```

> Monument Valley target **người không chơi game** — design zero-frustration là bắt buộc.

### Tutorial = Level Design

Không có popup tutorial. Thay vào đó:
- Level 1 chỉ có path thẳng → dạy tap
- Level 2 có button hiển thị rõ ràng → dạy interact
- Level 3 có slider kèm visual indicator → dạy rotate

**Học bằng làm, không học bằng đọc.**

### Mechanic Escalation Per Chapter

```
Chapter 1–3  : Giới thiệu impossible architecture cơ bản
Chapter 4–6  : Walk on walls, gravity flip
Chapter 7–8  : Totem companion coordination
Chapter 9–10 : Full combination — mọi mechanic dùng cùng lúc
```

---

## 5. Balance & Difficulty

### Difficulty Model

Monument Valley không dùng difficulty curve truyền thống:

```
Candy Crush model:     Easy → Hard → Wall → Easy...
Monument Valley model: Novel → More Novel → Even More Novel
```

Thay vì tăng **độ khó** → tăng **sự mới lạ**.

### "Aha Moment" Design

Mỗi level được thiết kế xung quanh **1 Aha moment**:

```
Người chơi stuck → Nhìn lại từ góc độ khác → "À!" → Solution hiện ra
    ↓
Cảm giác thỏa mãn = tự mình tìm ra, không phải được chỉ đường
```

> Đây là nguồn satisfaction duy nhất của game — không có score, không có coin.

### MDA Analysis

| Tầng | Monument Valley |
|---|---|
| **Mechanics** | Tap, rotate, slide, impossible geometry |
| **Dynamics** | Perspective shift, Aha moment, spatial reasoning |
| **Aesthetics** | Wonder, discovery, calm, artistic appreciation |

### Solvability Guarantee

ustwo playtested từng puzzle để đảm bảo:
1. Luôn có đúng 1 solution (hoặc vài solution đều valid)
2. Solution không đòi hỏi pixel-perfect timing
3. Không có puzzle bị stuck vĩnh viễn

---

## 6. Monetization Design

### Premium Model — Không có IAP

```
Trả $3.99 một lần → Chơi toàn bộ game → Không có gì để mua thêm
```

### Tại sao Premium hoạt động với Monument Valley?

| Lý do | Chi tiết |
|---|---|
| **Art game** | Người mua vì muốn trải nghiệm hoàn chỉnh |
| **No frustration** | Không có chỗ để monetize frustration |
| **Word of mouth** | Người chơi recommend vì game "thuần khiết" |
| **Target audience** | Non-gamer sẵn sàng trả tiền như mua app |
| **Press/Award** | Apple Game of the Year → massive exposure |

### DLC Model

- **Forgotten Shores** (Chapter 8 DLC) — $1.99
- **Monument Valley 2** — game riêng, $4.99
- Không có loot box, không có subscription

### Doanh thu

- 26 triệu download trong 2 năm đầu
- Doanh thu thực tế không public nhưng đủ để làm sequel
- Monument Valley 2 ra 2017, cũng nhận Apple GOTY

---

## 7. Art & Audio Design

### Visual Design

```
Isometric 3D
+ Pastel color palette
+ Flat shading (không có texture phức tạp)
+ Impossible geometry từ M.C. Escher
= Aesthetic hoàn toàn độc đáo
```

### Grid Constraint

Mọi góc trong game đều tuân thủ **isometric 30° grid**:
- Tạo visual consistency tuyệt đối
- Mọi góc camera đều "đẹp" tự động
- Puzzle solution luôn trông elegant

### Audio Design

- Soundtrack ambient inspired by **Brian Eno**
- Âm thanh kiến trúc khi rotate — có pitch riêng
- Tạo **synaesthetic experience** — nghe âm thanh khi thấy kiến trúc di chuyển
- Không có music mạnh, không có sfx chiến đấu — hoàn toàn thiền

### Color per Chapter

Mỗi chapter có **palette màu riêng**:
```
Chapter 1: Warm sunset orange
Chapter 2: Deep blue/purple
Chapter 3: Soft green/teal
...
```

Tạo journey cảm xúc theo màu sắc qua toàn game.

---

## 8. Bài học rút ra

| Bài học | Chi tiết |
|---|---|
| **Constraint = creativity** | 30° grid tự tạo ra aesthetic identity |
| **Art-first design** | Đẹp trước → puzzle sau → trải nghiệm khác biệt |
| **Zero punishment = non-gamer friendly** | Không có cách thua = mở rộng audience |
| **1 mechanic/level = clarity** | Không overwhelm, mỗi level để lại 1 insight |
| **Aha moment > Score** | Satisfaction nội tại mạnh hơn external reward |
| **Premium viable nếu đúng game** | Không phải mọi game đều cần freemium |
| **Tutorial visual-only** | Không cần text = works across all languages |
| **Audio as puzzle hint** | Âm thanh thay đổi khi rotate giúp spatial reasoning |

---

## So sánh với 2 game kia

| Tiêu chí | Candy Crush | Subway Surfers | Monument Valley |
|---|---|---|---|
| **Genre** | Casual Match-3 | Hyper Casual Runner | Premium Puzzle |
| **Session** | 10–20 phút | 2–5 phút | 15–40 phút |
| **Monetization** | Freemium IAP | Ads + IAP | Premium one-time |
| **Retention hook** | Lives + Meta | Score + Events | Story + Art |
| **Difficulty** | Wall-based | Speed-based | Novel-based |
| **Target** | Broad casual | Hyper casual | Art/non-gamer |
| **Failure** | Thua level | Chết = restart | Không có failure |

---

## Nguồn tham khảo

- [Critical Play: Monument Valley - Medium](https://medium.com/game-design-fundamentals/critical-play-monument-valley-696efabf4e2e)
- [Monument Valley Design Analysis - Nate Bauer](https://nabauer.com/monument-valley-design-analysis/)
- [Designing Monument Valley - Game Developer](https://www.gamedeveloper.com/design/designing-the-surprise-mobile-game-hit-i-monument-valley-i-)
- [Monument Valley: Visual Design & Mechanics - CleverWasteOfTime](https://cleverwasteoftime.com/monument-valley-visual-design-mechanics-and-player-experience/)
- [Game Design Inspiration: Monument Valley - Krasamo](https://www.krasamo.com/game-design-inspiration-monument-valley-i-and-ii/)
