# Phân Tích Nhóm 1: Match / Link Hoa

> Các game dùng mechanic match, link, sort hoa theo màu/loại

---

## Mục lục

1. [Blossom Blast Saga (King)](#1-blossom-blast-saga-king)
2. [Blossom Sort (Zeromaze / Smart Imagine)](#2-blossom-sort-zeromaze--smart-imagine)
3. [Blossom Arranger](#3-blossom-arranger)
4. [Flower Matching Game](#4-flower-matching-game)
5. [So sánh tổng thể Nhóm 1](#5-so-sánh-tổng-thể-nhóm-1)
6. [Pattern & Insight cho Nhóm 1](#6-pattern--insight-cho-nhóm-1)

---

## 1. Blossom Blast Saga (King)

> Developer: King | Launch: 2015 | Genre: Casual Linker Puzzle

### Game Overview

| Mục | Nội dung |
|---|---|
| **Mechanic gốc** | Link chain (không phải swap) |
| **Theme** | Hoa nở — colorful, cheerful |
| **Từ King** | Cùng team Candy Crush, Farm Heroes Saga |
| **Đặc biệt** | Link thay vì swap — cảm giác khác hẳn match-3 |

### Core Mechanic — Link Chain

```
KHÔNG phải swap 2 ô
→ Vẽ đường link qua các bud cùng màu (≥3)
→ Release → Bud lớn dần → Khi đủ size → BLOOM (nổ hoa)
→ Bloom kích hoạt cascade sang hoa kế bên
```

**Khác biệt cốt lõi với Candy Crush:**

| | Candy Crush | Blossom Blast |
|---|---|---|
| Input | Swap 2 ô | Vẽ chain qua nhiều ô |
| Feedback | Match ngay → nổ | Grow dần → Bloom |
| Agency | Chọn vị trí swap | Chọn path dài/ngắn |
| Depth | Combo special candy | Cascade bloom chain |

### Bloom Cascade System

```
Link 3+ bud cùng màu → Bud grow thêm 1 size
Bud đạt full size → BLOOM
Bloom → Các bud kề bên grow +1 size
Nếu bud kề đã full → Chúng cũng BLOOM
→ Chain reaction tự nhiên
```

**Super Bloom:**
```
Link đủ dài → Tạo Super Bloom
Super Bloom → Toàn bộ bud xung quanh nổ cùng lúc
→ Visual đẹp, satisfying cao nhất trong game
```

### 4 Level Types

| Type | Objective | Yếu tố thú vị |
|---|---|---|
| **Score** | Đạt điểm tối thiểu trong N moves | Tối ưu chain dài để score cao |
| **Bud** | Bloom tất cả big bud trên board | Phải plan sequence bloom |
| **Weed** | Xóa hết cỏ dại bằng cách bloom quanh nó | Spatial planning |
| **Flower** | Bloom đúng loại hoa theo thứ tự yêu cầu | Thêm constraint màu sắc |

### Blocker & Obstacle

| Blocker | Cách xử lý |
|---|---|
| **Weed** | Bloom hoa kề bên để xóa |
| **Ice** | Cần bloom nhiều lần để phá |
| **Locked bud** | Không thể link trực tiếp, bloom xung quanh |

### Monetization (Công thức King)

```
5 lives → Hết → Chờ 30 phút/life
    ↓
Gần thắng hết moves → Mua +5 moves (Gold)
    ↓
World gate: Cần invite bạn hoặc trả Gold để mở
```

Power-ups:
- **Shovel** — xóa 1 bud bất kỳ
- **Extra Moves** — +5 moves
- **Bomb** — nổ vùng nhỏ

### Điểm mạnh / yếu

| Điểm mạnh | Điểm yếu |
|---|---|
| Link mechanic tạo cảm giác mới lạ | Ít người biết (shadow của Candy Crush) |
| Cascade bloom rất satisfying | Monetization giống hệt Candy Crush → predictable |
| 4 level type đa dạng | Không có meta layer mạnh |
| Visual hoa đẹp, colorful | Lives system gây frustration |

---

## 2. Blossom Sort (Zeromaze / Smart Imagine)

> Developer: Zeromaze | Revenue: ~$60K/ngày | Genre: Sort Puzzle

### Game Overview

| Mục | Nội dung |
|---|---|
| **Mechanic gốc** | Sort hoa vào bình đúng loại |
| **Doanh thu** | $60K IAP/ngày + $20K ads/ngày = ~$80K/ngày |
| **Ranking** | Top 6 match-pair category by revenue |
| **Đặc biệt** | Revenue rất cao so với download (chỉ 20K/ngày) |

### Core Mechanic — Flower Sorting

```
Board có nhiều bình (pot) + nhiều hoa rải rác
    ↓
Tap hoa → Tap bình phù hợp → Hoa vào bình
    ↓
Điền đủ 1 bình cùng loại hoa → Clear
    ↓
Clear hết board → Level complete
```

**Điểm khác biệt:**
- Hoa có thể **di chuyển tự do** (không rigid như Water Sort)
- Không cần đặt theo thứ tự — chỉ cần đúng loại
- Less punishing hơn Water Sort → relaxed hơn

### Mechanic Evolution (sau Level 30)

```
Level 1–30:   Sort cơ bản
Level 30+:    Line match mechanic thêm vào
              → Phải tạo line 3 hoa cùng loại để clear
              → Tăng complexity mà không thay đổi core
```

### Obstacle System

| Obstacle | Level xuất hiện | Cách xử lý |
|---|---|---|
| **Butterfly** | Level trung | Block pot — không thể dùng pot đó |
| **Plastic wrap** | Level cao | Wrap hoa — không dùng được hoa đó cho đến khi unwrap |
| **Locked pot** | Level cao | Cần key để mở |

### Meta Layer (học từ Royal Match)

Blossom Sort **copy blueprint Royal Match**:
```
Complete level → Nhận Star
Star → Decorate virtual room
Room complete → Mở room mới
```

Thêm:
- **Collectible album** — thu thập hoa các loại
- **Short events** — limited time
- Kết hợp: sort puzzle + decoration + collection

### Monetization

```
Revenue split: 75% IAP / 25% Ads
```

| Nguồn | Cơ chế |
|---|---|
| **Power-ups** | Hammer (xóa 1 hoa), Shuffle, Extra time |
| **Level skip** | Trả gem bỏ qua level khó |
| **Lives** | Mua thêm khi hết |
| **Ads** | Rewarded ad để nhận power-up miễn phí |

**Key insight về revenue:**
> 20K download/ngày nhưng $80K/ngày → ARPU = $4/user/ngày
> Cực kỳ cao cho casual mobile → do Wall design tốt + IAP conversion hiệu quả

### Điểm mạnh / yếu

| Điểm mạnh | Điểm yếu |
|---|---|
| Revenue/user rất cao | Mechanic không quá sáng tạo |
| Meta layer học đúng từ Royal Match | Nhiều clone tương tự trên store |
| Obstacle system tạo depth tốt | Difficulty spike sau level 30 gây frustrated |
| Visual hoa sạch, đẹp | Lives system gây churn |

---

## 3. Blossom Arranger

> Developer: G4F | Genre: Casual Sort/Match

### Game Overview

| Mục | Nội dung |
|---|---|
| **Mechanic** | Sort và match hoa thành bó hoa (bouquet) |
| **Tone** | Rất relaxed, không timer |
| **Target** | Người thích floral arrangement, không cần reflex |

### Core Mechanic

```
Nhiều hoa rải rác trên board
    ↓
Tap để chọn hoa cùng loại
    ↓
Match đủ nhóm → Tạo thành bouquet đẹp
    ↓
Clear board → Level complete
```

**Đặc trưng:**
- Không có timer → stress-free hoàn toàn
- Visual bouquet đẹp sau khi complete → satisfaction từ visual
- Đơn giản hơn Blossom Sort nhiều

### Điểm mạnh / yếu

| Điểm mạnh | Điểm yếu |
|---|---|
| Cực kỳ relaxed | Quá đơn giản → thiếu depth |
| Visual bouquet đẹp | Không có meta layer |
| Phù hợp non-gamer | Retention thấp |

---

## 4. Flower Matching Game

> Developer: Indie | Genre: Casual Match

### Core Mechanic

```
Board có nhiều hoa dạng card
    ↓
Flip 2 card → Nếu cùng loại → Match → Xóa
    ↓
Clear hết board → Win
```

Về bản chất là **Memory/Pair Match** với theme hoa.

**Không có gì đặc biệt** — mechanic cũ nhất trong casual gaming, chỉ đổi skin sang hoa.

---

## 5. So sánh tổng thể Nhóm 1

| Tiêu chí | Blossom Blast | Blossom Sort | Blossom Arranger | Flower Matching |
|---|---|---|---|---|
| **Mechanic gốc** | Link chain | Sort vào bình | Match thành bouquet | Flip pair |
| **Độ phức tạp** | Cao | Trung bình | Thấp | Rất thấp |
| **Timer/Pressure** | Moves limit | Có timer (optional) | Không | Không |
| **Meta layer** | Không | Có (Royal Match style) | Không | Không |
| **Revenue** | Trung bình | ~$80K/ngày | Thấp | Rất thấp |
| **Innovation** | Cao (link vs swap) | Thấp (clone) | Thấp | Không có |
| **Audience** | Casual gamer | Casual gamer | Non-gamer | Non-gamer |

---

## 6. Pattern & Insight cho Nhóm 1

### Pattern chung

```
Flower theme → Input gesture đơn giản (tap/link/sort)
→ Visual reward rõ ràng (hoa nở, bouquet tạo thành)
→ Sound satisfying (pop, bloom)
→ No violence, no stress → broad audience
```

### Insight quan trọng

**1. Link > Swap về cảm giác**
> Blossom Blast chứng minh: vẽ chain dài hơn cảm giác thoải mái và visual hơn swap 2 ô

**2. Sort mechanic đang hot**
> Water Sort → Flower Sort → Blossom Sort: genre sort đang grow mạnh 2023–2024

**3. Revenue không đến từ lượng download**
> Blossom Sort: 20K download → $80K/ngày
> Candy Crush: Millions download → Revenue từ volume
> → Niche sort game có thể monetize rất sâu với ít user

**4. Meta layer là bắt buộc để D30 retention**
> Blossom Arranger không có meta → churn nhanh
> Blossom Sort copy Royal Match blueprint → retention tốt hơn nhiều

**5. Flower theme chưa có "killer mechanic"**
> Candy Crush có Special Candy combo
> Helix Jump có Fireball
> Blossom Blast gần nhất với Bloom Cascade
> → Nhóm này chưa có mechanic đủ sáng tạo để define thể loại

---

## Nguồn tham khảo

- [Blossom Blast Saga - Macworld Review](https://www.macworld.com/article/227055/blossom-blast-saga-applies-the-powerful-candy-crush-formula-to-exploding-flowers.html)
- [Blossom Blast Saga - Gamezebo Review](https://www.gamezebo.com/reviews/blossom-blast-saga-review-flower-power/)
- [Blossom Blast Onboarding Analysis - Dori Adar](https://www.doriadar.com/2015/12/14/blossom-blast-sagas-formula-of-hooking-users-part-1-onboarding/)
- [Blossom Sort $60K/Day - Gamigion](https://www.gamigion.com/blossom-sort-by-zeromaze-scaled-to-60k-a-day/)
- [Blossom Blast Saga Wiki - Fandom](https://blossomblast.fandom.com/wiki/Blossom_Blast_Saga)
