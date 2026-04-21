# Mổ Xẻ Game Thật: Merge Mansion

> Developer: Metacore | Platform: iOS, Android | Launch: 2020
> Genre: Casual / Merge Puzzle + Meta Narrative

---

## Mục lục

1. [Game Overview](#1-game-overview)
2. [Core Loop Analysis](#2-core-loop-analysis)
3. [Mechanic Breakdown](#3-mechanic-breakdown)
4. [Meta Layer — Renovation & Story](#4-meta-layer--renovation--story)
5. [Energy System & Board Management](#5-energy-system--board-management)
6. [Balance Analysis](#6-balance-analysis)
7. [Monetization Design](#7-monetization-design)
8. [Marketing & Storytelling](#8-marketing--storytelling)
9. [Bài học rút ra](#9-bài-học-rút-ra)

---

## 1. Game Overview

| Mục | Nội dung |
|---|---|
| **Title** | Merge Mansion |
| **Developer** | Metacore (Finland) |
| **Genre** | Casual / Merge Puzzle + Meta Narrative |
| **Platform** | iOS, Android |
| **Target Audience** | 25–45 tuổi, nữ là chủ yếu, thích story + decor |
| **Core Fantasy** | Khám phá bí mật gia đình + Phục hồi căn biệt thự |
| **USP** | Merge mechanic đơn giản + storyline bí ẩn cuốn hút cực mạnh |

---

## 2. Core Loop Analysis

### Inner Loop (giây)
```
Tap source → Nhận item → Merge 2 item cùng loại → Item cấp cao hơn
```

### Middle Loop (phút)
```
Dùng item → Hoàn thành Task → Nhận XP → Mở Task mới
```

### Outer Loop (ngày/tuần)
```
XP tăng → Level up → Mở Area mới trong Mansion → Story tiếp tục
Tham gia Event → Nhận item exclusive → Tiến trong leaderboard
```

### Sơ đồ đầy đủ

```
[Source/Generator]
      ↓ (tap, tốn energy)
[Item Level 1]
      ↓ (merge 2 cái giống nhau)
[Item Level 2]
      ↓ (merge tiếp)
[Item Level 3+]
      ↓ (dùng để hoàn thành Task)
[Task Complete] → [XP] → [Level Up] → [Unlock Area]
                                           ↓
                                    [Story cutscene]
                                           ↓
                                    [New Tasks]
```

---

## 3. Mechanic Breakdown

### Primary Mechanic
> **Merge 2 item cùng loại → tạo ra item cấp cao hơn**

```
Broom Lv1 + Broom Lv1 = Broom Lv2
Broom Lv2 + Broom Lv2 = Broom Lv3
...
Broom Lv6 = Item hoàn chỉnh dùng cho Task
```

### Merge Chain — Depth của mechanic

```
Lv1 → Lv2 (2 items)
Lv2 → Lv3 (4 items)
Lv3 → Lv4 (8 items)
Lv4 → Lv5 (16 items)
Lv5 → Lv6 (32 items)
```

> Để có 1 item Lv6 cần **32 item Lv1** — tạo cảm giác achievement khi merge được item cao.

### Source/Generator System

Không phải nhặt item ngẫu nhiên — **Generator sản xuất item**:

| Generator | Mô tả |
|---|---|
| **Basic Source** | Tap để nhận item Lv1, tốn 1 energy |
| **Leveled Source** | Merge source để tăng cấp → drop item cấp cao hơn |
| **Event Source** | Chỉ có trong event, drop item event |
| **Piggy Bank** | Trả coin/gem để mở, nhận nhiều item cùng lúc |

### Supercharge

```
Tốn 2 energy thay vì 1
    ↓
Chance nhận item cấp cao hơn từ source
    ↓
Risk/reward decision nhỏ mỗi tap
```

### Board Management

Board có **số ô giới hạn** (khoảng 20–24 ô):

```
Ô đầy → không tap source được → phải merge hoặc dùng item
    ↓
Board management = resource management thực sự
    ↓
Quyết định: giữ item này hay merge ngay?
```

---

## 4. Meta Layer — Renovation & Story

### Renovation System

```
Hoàn thành Task → Nhận XP
    ↓
Level up → Unlock renovation task mới trong Mansion
    ↓
Dùng item (từ merge board) → Complete renovation
    ↓
Animation đẹp: khu vực Mansion thay đổi trực quan
    ↓
Story snippet mở khóa
```

### Area Progression

```
Mansion chia thành nhiều Area (khu vực):
Garden → Garage → Kitchen → Living Room → ...

Mỗi Area:
- 5–15 renovation tasks
- Cần item cụ thể từ merge board
- Khi complete → cutscene story
- Unlock area tiếp theo
```

### Story — "Grandma's Secret"

Đây là **hook narrative mạnh nhất** của game:

```
Protagonist (Petra) thừa kế mansion từ bà ngoại (Ursula)
    ↓
Phát hiện mansion có bí mật ẩn giấu
    ↓
Bà ngoại Ursula có vẻ đang che giấu điều gì đó tối tăm
    ↓
Mỗi area unlock = thêm 1 mảnh bí ẩn
    ↓
Người chơi muốn biết bí mật → tiếp tục chơi
```

> Ursula trở thành **meme viral** — marketing dùng bà ngoại bí ẩn như hook chính.

### Tại sao Meta Layer của Merge Mansion mạnh hơn Royal Match?

| | Royal Match | Merge Mansion |
|---|---|---|
| Meta hook | Decor đẹp | Story bí ẩn + Decor |
| Emotional pull | Ownership | Curiosity + Ownership |
| Content depth | Visual thay đổi | Story + Visual thay đổi |
| Replay reason | "Xây tiếp" | "Biết bí mật gì tiếp theo" |

---

## 5. Energy System & Board Management

### Energy System

```
Max energy: 100
Recovery:   1 energy / 2 phút
Full refill: 3 giờ 20 phút
```

Mỗi tap source tốn **1 energy** → energy là resource giới hạn session.

### Event Energy (khác với main energy)

| Loại Energy | Recovery | Dùng cho |
|---|---|---|
| **Main Energy** | 1/2 phút | Main board |
| **Blue Energy** | 1/10 phút | Leaderboard events |
| **Purple Energy** | 1/20 phút | Lucky Catch event |

> Multiple energy types = multiple session gates = multiple monetization points.

### Board Full Scenario

```
Board đầy item
    ↓
Không tap source được
    ↓
Buộc phải:
  Option A: Merge item để giảm số lượng → tiếp tục
  Option B: Dùng item cho task → giảm số lượng
  Option C: Mua thêm board slot (gem)
```

> Board full là **designed friction** — tạo decision point và monetization opportunity.

### Energy Purchase Scaling

```
Lần mua đầu:  5 gems
Lần mua 2:   10 gems
Lần mua 3:   20 gems
...
Reset: ngày hôm sau về 5 gems
```

> Scaling tăng dần ngăn whale spam mua energy — bảo vệ balance game.

---

## 6. Balance Analysis

### MDA Analysis

| Tầng | Merge Mansion |
|---|---|
| **Mechanics** | Merge chain, energy tap, board management, task completion |
| **Dynamics** | Resource planning, board optimization, story gating |
| **Aesthetics** | Curiosity (story), satisfaction (merge), ownership (renovation) |

### Merge Chain Balance

**Vấn đề cần balance:**
- Merge chain quá ngắn → không satisfying
- Merge chain quá dài → người chơi mất kiên nhẫn

Metacore chọn **6 cấp** cho hầu hết item chains:
- Đủ để cảm thấy journey
- Không quá dài để gây frustration

### Task Difficulty Curve

```
Area 1: Task cần item Lv2–3 (dễ kiếm)
Area 2: Task cần item Lv3–4
Area 3: Task cần item Lv4–5
...
Late game: Task cần item Lv5–6 (cần nhiều energy + thời gian)
```

### Event Balance — "Lucky Catch" (unbeatable design)

Theo phân tích Machinations.io, Lucky Catch event của Merge Mansion được thiết kế để **không thể hoàn thành hoàn toàn nếu không chi tiền**:

```
Purple energy recovery: 1/20 phút
Số lượng item cần: X
Thời gian event: Y ngày
Energy free trong Y ngày < Energy cần để complete
    ↓
Gap được tính toán để push IAP
```

---

## 7. Monetization Design

### Currency System

| Currency | Kiếm bằng | Dùng để |
|---|---|---|
| **Gem** (hard) | Mua, đôi khi reward | Mua energy, board slot, items |
| **Coin** (soft) | Level up, task | Mua trong store phụ |

### Revenue Streams

| Nguồn | Cơ chế |
|---|---|
| **Energy IAP** | Mua thêm energy khi hết |
| **Gem Pack** | Pack gem nhiều mức giá |
| **Starter Pack** | Offer lớn cho người chơi mới |
| **Event Pass** | Battle pass cho event |
| **Board Expansion** | Mua thêm ô trên board |
| **Rewarded Ads** | Xem ad nhận energy/item |

### Conversion Funnel

```
[Day 1]   Chơi free → Hook bởi story Grandma
[Day 3]   Hết energy khi đang làm task quan trọng → Mua lần đầu
[Day 7]   Event xuất hiện → FOMO → Mua event pass
[Day 30+] Regular spender → Gem pack buyer
```

### Không có Lives System

Khác Candy Crush, Merge Mansion dùng **Energy** thay vì Lives:
- Energy tốn dần khi chơi (không phải khi thua)
- Không có "punishment" khi fail
- Chỉ có "time gate" — phải chờ energy recovery

---

## 8. Marketing & Storytelling

### Viral Marketing — Grandma Ursula

Metacore làm điều khác biệt: **marketing tập trung vào story, không phải gameplay**:

```
Gameplay ad truyền thống:  "Match 3! Collect items! Build!"
Merge Mansion ad:          "Tại sao bà tôi giấu điều này?"
                           "Grandma đang che giấu bí mật gì?"
```

Kết quả:
- Ads viral vì người xem tò mò về story
- Install rate cao hơn so với genre average
- Người chơi đã có emotional investment trước khi download

### Story làm retention tool

```
Người chơi chơi không phải vì merge mechanic hay renovation
→ Người chơi chơi vì muốn biết Grandma đang giấu gì
→ Story = retention hook mạnh nhất
```

---

## 9. Bài học rút ra

| Bài học | Chi tiết |
|---|---|
| **Story > Mechanic trong casual** | Narrative hook giữ người chơi lâu hơn gameplay thuần |
| **Curiosity là emotion mạnh nhất** | Bí ẩn chưa được giải → người chơi tiếp tục |
| **Board limit = designed tension** | Constraint tạo decision-making thực sự |
| **Multiple energy = multiple sessions** | Mỗi energy type tạo thêm 1 lý do login |
| **Marketing = storytelling** | Sell story trước, sell gameplay sau |
| **Merge chain depth = achievement feeling** | Lv6 item từ 32 item Lv1 = cảm giác accomplishment |
| **Event là monetization engine** | Events tạo FOMO + limited content + push IAP |
| **Board expansion monetization** | Không chặn bằng lives → chặn bằng space |

---

## Nguồn tham khảo

- [Merge Mansion Monetization Strategy - Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/merge-mansion-monetization)
- [Why Merge Could Be the New Match-3 - GameRefinery](https://www.gamerefinery.com/why-merge-could-be-the-new-match3/)
- [Merge Mansion Game Analysis - LinkedIn](https://www.linkedin.com/pulse/merge-mansion-game-analysis-1-daniele-siena)
- [Merge Mansion & Grandma's Secrets - Apptamin](https://www.apptamin.com/blog/merge-mansion-and-grandmas-secrets-why-is-it-so-effective%E2%8E%AE-case-study/)
- [Why Lucky Catch Event Is Unbeatable - Machinations.io](https://machinations.io/articles/why-the-lucky-catch-event-in-merge-mansion-is-unbeatable)
- [Casual Gaming Review: Merge Mansion - Medium](https://k-e-ressman.medium.com/casual-gaming-review-merge-mansion-6c769d26535a)
