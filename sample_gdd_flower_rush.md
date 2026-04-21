# Game Design Document: Flower Rush

## 1. Game Overview

**Title:** Flower Rush
**Genre:** Casual Tap / Reflex Puzzle
**Platform:** iOS, Android
**Target Audience:** Nữ 20–40 tuổi, thích game nhẹ nhàng nhưng có challenge

**Core Fantasy:**
Người chơi cảm thấy nhanh tay, khéo léo khi sắp xếp hoa đúng lúc — như một người florist chuyên nghiệp đang xử lý đơn hàng trong giờ cao điểm.

**USP:**
Flower Rush là game đầu tiên kết hợp **reflex tap + flower sorting** — người chơi phải sắp xếp hoa vào bình đúng màu trước khi timer hết. Không relaxed. Có áp lực thật sự.

**Positioning:**
Khác biệt hoàn toàn với tất cả flower game hiện tại (đều relaxed, no pressure). Flower Rush mang excitement vào flower theme chưa ai làm.

---

## 2. Core Gameplay / Core Loop

### Inner Loop (giây)
```
Hoa rơi từ trên xuống → Tap hoa → Chọn bình đúng màu → Hoa vào bình → Score tăng
```

### Middle Loop (phút — 1 session)
```
Start level → Hoa rơi ngày càng nhanh → Combo streak → Level clear → Star rating
```

### Outer Loop
```
Clear level → Nhận star → Dùng star mở level mới → Unlock hoa mới / bình mới
```

---

## 3. Mechanic Breakdown

### Primary Mechanic: Tap & Sort
- Hoa rơi từ đỉnh màn hình theo cột
- Người chơi tap hoa để "catch" rồi tap bình phù hợp
- Mỗi bình chứa tối đa 5 hoa cùng màu → khi đầy → Clear + điểm thưởng
- Nếu hoa sai màu vào bình → penalty (mất 1 HP hoặc mất thời gian)

### Combo System (Secondary Mechanic)
- Sort đúng 3 hoa liên tiếp → x2 multiplier
- Sort đúng 5 hoa liên tiếp → x3 multiplier + visual effect đẹp (hoa nở rộ)
- Combo break khi sort sai → về x1

### Special Flowers
- **Golden Flower** (hiếm): Sort vào bất kỳ bình nào → bonus score lớn
- **Bomb Flower**: Nếu không catch trong 2 giây → nổ, mất 1 HP

### Blocker
- **Thorn Flower**: Phải tap 2 lần mới catch được
- **Sleeping Flower**: Không rơi — block 1 slot trên board

---

## 4. Progression System

### Level Structure
- Mỗi world có 20 level
- Dự kiến 5 world khi launch (100 level)
- Level 1–20: Tutorial & basic mechanics
- Level 21–40: Thêm Bomb Flower, tốc độ tăng
- Level 41–60: Thêm Thorn Flower, nhiều màu hơn (5 màu thay vì 3)
- Level 61–80: Board phức tạp hơn, nhiều cột hoa
- Level 81–100: Full difficulty, all mechanics active

### Star Rating per Level
- 1 sao: Complete (không thua)
- 2 sao: Score đạt 70% target
- 3 sao: Score đạt 100% target trong time limit

### Unlock System
- 3 sao → Unlock cosmetic (new vase skin)
- Complete world → Unlock new flower type trong collection

---

## 5. Balance & Difficulty

### Difficulty Curve
- Spike & Relief pattern: Mỗi 5 level có 1 "relief level" (timer dài hơn, ít màu hơn)
- Tốc độ hoa rơi tăng 10% mỗi 5 level
- Số màu hoa: 3 → 4 → 5 → 6 (thêm 1 màu mỗi world)

### Fail State
- 3 HP mỗi level
- Mất HP khi: hoa sai bình, bomb flower nổ
- Hết HP → Fail → Retry hoặc xem ad để continue với 1 HP

---

## 6. Monetization

### Revenue Model: Hybrid (IAP + Ads)

**Lives System:**
- 5 lives tổng
- Mất 1 life khi fail level
- Refill: 1 life / 30 phút (tự nhiên) hoặc xem ad (1 life miễn phí) hoặc mua gem

**IAP:**
- Gem pack: $0.99 / $2.99 / $9.99
- No Ads: $3.99 vĩnh viễn
- Starter Pack ($1.99): 50 gem + 10 lives + exclusive vase skin

**Rewarded Ads:**
- Continue sau khi fail (xem ad → +1 HP)
- Nhận x2 reward sau level
- Unlock daily free gift

---

## 7. Art Direction

**Visual Style:** Bright, colorful, slightly cartoonish
- Màu sắc vibrant nhưng không quá neon
- Hoa có animation nở khi được sort đúng
- UI clean, minimal — không che gameplay

**Sound Design:**
- Background: Upbeat acoustic nhẹ (không phải lo-fi)
- SFX: Pop khi tap, bloom sound khi clear bình, streak sound khi combo
