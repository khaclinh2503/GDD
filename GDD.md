# GAME DESIGN DOCUMENT — HOA
> **Version:** 1.6 | **Ngày:** 2026-04-21 | **Studio:** Mây Game | **Trạng thái:** Review — Ready for Development

---

## Mục lục

1. [Thông tin dự án](#1-thông-tin-dự-án)
2. [Vision & Pillars](#2-vision--pillars)
3. [Target Audience](#3-target-audience)
4. [Tổng quan gameplay](#4-tổng-quan-gameplay)
5. [Core Mechanics](#5-core-mechanics)
6. [Vòng lặp gameplay](#6-vòng-lặp-gameplay)
7. [Hệ thống hoa & độ hiếm](#7-hệ-thống-hoa--độ-hiếm)
8. [Hệ thống nâng cấp](#8-hệ-thống-nâng-cấp)
9. [Hệ thống tiền tệ & Economy](#9-hệ-thống-tiền-tệ--economy)
10. [Monetization](#10-monetization)
11. [LiveOps & Sự kiện](#11-liveops--sự-kiện)
12. [UI/UX & User Flow](#12-uiux--user-flow)
13. [Art & Audio Direction](#13-art--audio-direction)
14. [Kỹ thuật & Platform](#14-kỹ-thuật--platform)
15. [Kế hoạch phát triển](#15-kế-hoạch-phát-triển)
16. [KPIs & Success Metrics](#16-kpis--success-metrics)
17. [Mở rộng tương lai](#17-mở-rộng-tương-lai)

---

## 1. Thông tin dự án

| Trường | Giá trị |
|---|---|
| **Tên game** | Hoa |
| **Thể loại** | Hyper Casual / Hybrid Casual |
| **Nền tảng** | Facebook Instant Game · Google Play · Apple App Store |
| **Orientation** | Portrait (9:16) |
| **Engine** | Unity 2022 LTS |
| **Thời gian dự án** | 1 tháng MVP · Gia hạn theo roadmap |
| **Studio** | Mây Game |
| **Target audience** | Nữ giới 13–35 tuổi (mở rộng mọi đối tượng) |

---

## 2. Vision & Pillars

### 2.1 Vision Statement

> **"Một trải nghiệm thư giãn, dễ chơi – nơi người chơi được tận hưởng vẻ đẹp của những loài hoa và cảm giác sở hữu bộ sưu tập độc đáo."**

### 2.2 Game Pillars

| Pillar | Mô tả |
|---|---|
| 🌸 **Thư giãn** | Gameplay không áp lực, nhịp độ nhẹ nhàng, âm thanh ASMR-like |
| 🌺 **Sưu tập** | Cảm giác "hoàn thiện bộ sưu tập" là động lực cốt lõi |
| ⚡ **Quick Session** | Ván ngắn 1–5 phút, phù hợp mobile casual |
| 📈 **Progression** | Luôn có thứ để unlock, upgrade, hướng tới |
| 🤝 **Cộng đồng** | Chia sẻ vườn hoa, tặng bạn bè, so sánh thành tích |

### 2.3 Competitive Positioning

| Game | Điểm chung | Điểm khác biệt của HOA |
|---|---|---|
| Merge Mansion | Casual, nữ giới | HOA có session rõ ràng hơn, không merge |
| Garden Scapes | Vườn + puzzle | HOA đơn giản hơn, không có narrative puzzle |
| Flower Collector | Thu hoa | HOA có progression sâu hơn (chậu, vườn, sự kiện) |

---

## 3. Target Audience

### 3.1 Primary Persona — "Linh"

- **Tuổi:** 22 · Sinh viên / nhân viên văn phòng
- **Thói quen chơi:** 5–15 phút/lần · 3–5 lần/ngày trong thời gian chờ đợi
- **Động lực:** Thu thập hoa đẹp, hoàn thiện album, khoe vườn với bạn bè
- **Pain point:** Không muốn bị ép mua, không thích game quá phức tạp

### 3.2 Secondary Persona — "Hương"

- **Tuổi:** 35 · Nhân viên văn phòng có con nhỏ
- **Thói quen chơi:** 10–20 phút/ngày · Chủ yếu tối sau 9pm
- **Động lực:** Xả stress, cảm giác thư giãn, thành tích nhỏ mỗi ngày
- **Pain point:** Không có nhiều thời gian, dễ bỏ cuộc nếu quá khó

---

## 4. Tổng quan gameplay

Người chơi **tap/kéo để thu thập hoa** xuất hiện ngẫu nhiên trong một khung thời gian cố định. Mỗi hoa cho điểm, xu và hạt giống. Điểm cuối ván xác định rank và phần thưởng. Tích lũy tài nguyên để nâng cấp, mở khóa hoa mới và trang trí vườn.

**One-line pitch:** *"Flappy Bird meets Pokémon GO – nhưng với hoa và vườn riêng."*

---

## 5. Core Mechanics

### 5.1 Thu thập hoa (Tap Mechanic)

- Hoa xuất hiện ngẫu nhiên trên màn hình, di chuyển nhẹ nhàng (float hoặc rơi)
- Người chơi **tap** vào hoa để thu thập — thao tác đơn giản nhất
- Hoa biến mất sau **2–4 giây** nếu không được tap (độ khó tăng theo tier ván)
- **Miss penalty:** Không mất điểm nhưng mất cơ hội combo
- **Combo reset rule (QUY TẮC VÀNG):** Miss bất kỳ 1 hoa nào → **reset về x1 ngay lập tức**, không có grace period, không phân biệt tier hoa

#### 5.1.1 Difficulty Curve trong ván (Scaling)

Độ khó tăng dần theo thời gian để tạo cảm giác "build up":

| Phase | Thời gian | Spawn rate (tappable) | Hoa tappable max | Decorative petals | Tốc độ | Ghi chú |
|---|---|---|---|---|---|---|
| Warm-up | 0–30s | 1 hoa/0.8s | 4 | 8–10 | Rất chậm | Ván 1 phút luôn ở phase này |
| Normal | 30s–3min | 1 hoa/0.5s | 6 | 12–15 | Chậm | Ván 3 phút dừng ở đây |
| Rush | 3min–5min | 1 hoa/0.3s | 8 | 15–20 | Trung bình | Ván 5 phút đạt tới đây |

> **Chế độ chơi:** 3 mode — 1 phút / 3 phút / 5 phút. Không có 10 phút (có thể mở sau).
> **Design rationale:** Số hoa tappable ở mức 4–8 để map luôn "đầy" nhưng không làm quá tải. Decorative petals layer tạo cảm giác vườn hoa thực sự.

Spawn rate = tốc độ xuất hiện hoa mới (giảm = nhiều hoa hơn).

- **Combo x2–x3:** Spawn rate tăng tạm thời (reward skill)
- **Fever Mode:** Spawn rate x3 trong 5 giây, hoa xuất hiện liên tục không có khoảng trống

#### 5.1.2 Flower Spawn Behavior & Game Feel

**Tutorial (FTE) — Chỉ 1 loài hoa:**
- **Loài hoa:** Hoa Cúc (Tier Thường, màu trắng/vàng)
- **Lý do:** Giảm cognitive load, player tập trung học tap + combo, không bị phân tâm bởi nhiều loại hoa
- **Spawn:** 1 hoa xuất hiện mỗi 2 giây, tốc độ rất chậm
- **Hoa chỉ rơi từ trên xuống** (không có random position) — dễ dự đoán, dễ tap

**Bàn chơi thật — Multi-flower:**
- **Số hoa tappable đồng thời:** 4–8 (tùy phase, xem bảng 5.1.1)
- **Khi 1 hoa biến mất** (tap hoặc rơi xuống đáy) → hoa mới spawn ngay sau ~0.3s để không có khoảng trống chết
- **Spawn tối thiểu:** Luôn có ít nhất 3 hoa tappable trên màn hình

#### 5.1.2b Layered Composition — 3 Lớp để map luôn "đầy hoa"

Để tránh cảm giác trống, màn chơi thật có **3 lớp hiển thị** (parallax depth):

| Lớp | Tên | Mô tả | Interact | Số lượng |
|---|---|---|---|---|
| **L1 — Foreground** | Tappable Flowers | Hoa chính, size đầy đủ, rõ nét | ✅ Tap để collect | 4–8 (theo phase) |
| **L2 — Mid-layer** | Decorative Petals | Cánh hoa nhỏ bay, mờ nhẹ (opacity 70%), size 50% | ❌ Không tap được | 8–20 (theo phase) |
| **L3 — Background** | Atmospheric Particles | Cánh hoa rất mờ bay chậm, tạo không khí | ❌ Không tương tác | 10–15 liên tục |

**Decorative Petals (L2):**
- Cánh hoa nhỏ (petals lẻ, không phải cả bông hoa)
- Bay ngẫu nhiên theo nhiều hướng (không chỉ từ trên xuống): có cái bay ngang, có cái bay lên rồi xuống
- Tốc độ random: chậm hơn hoa tappable
- **Không có hit area** → player có tap vào cũng không phản ứng gì (ignore, không gây confuse)

**Visual distinction giữa L1 và L2 (để player KHÔNG nhầm):**
| Đặc điểm | L1 (Tappable) | L2 (Decorative) |
|---|---|---|
| Size | 80–100px | 30–50px |
| Opacity | 100% | 60–80% |
| Có shadow | ✅ Có | ❌ Không |
| Glow outline | ✅ Có nhẹ | ❌ Không |
| Chuyển động | Rơi xuống đơn hướng | Bay đa hướng, lẻ tẻ |

**Atmospheric Particles (L3):**
- Rất nhỏ (10–20px), opacity 30–40%
- Bay chậm, blur nhẹ
- Màu phù hợp Garden Area (ví dụ: hồng nhạt cho Vườn Nhật, trắng-xanh cho Vườn Hà Lan)
- Tạo atmosphere "đang ngập trong vườn hoa"

**Design rationale:**
- L1 → gameplay core, phải rõ ràng để player focus
- L2 → visual wow, tạo cảm giác "đầy" mà không làm khó gameplay
- L3 → mood và atmosphere, giống ASMR video
- Tổng cộng player thấy 20–40 object trên màn nhưng chỉ cần focus 4–8 cái (L1) → map đầy mà không stressful

#### 5.1.3 Visual Behavior — "Petal Fall" Style

**Cách hoa xuất hiện & di chuyển:**

Hoa rơi **từ trên xuống** theo kiểu "cánh hoa rơi trong gió nhẹ" — phù hợp với theme "hoa" và pillar "thư giãn":

| Yếu tố | Mô tả chi tiết |
|---|---|
| **Hướng rơi** | Từ trên màn hình xuống dưới (random X position, Y bắt đầu từ -50px trên màn) |
| **Tốc độ rơi** | Rất chậm: 30–60 px/s (tùy phase). Đủ chậm để player có thời gian tap |
| **Dao động ngang** | Hoa lắc lư nhẹ theo trục X (sin wave, ±20px, 2s cycle) — tạo cảm giác "bay bổng" |
| **Xoay** | Hoa xoay chậm quanh tâm (360° / 6s) — thấy được các mặt cánh hoa |
| **Scale pulse** | Hoa "thở" nhẹ: scale 1.0 → 1.05 → 1.0 (2s cycle) — sống động, không đứng yên |
| **Shadows** | Bóng mờ phía dưới hoa, di chuyển theo → tạo chiều sâu |

**Hoa mọc lên hay rơi xuống?**
- ✅ **Quyết định: HOA RƠI TỪ TRÊN XUỐNG** — "Petal Fall"
- Lý do: Đẹp, thư giãn, phù hợp aesthetic hoa, không gợi cảm giác "chém" (Fruit Ninja style)
- Nếu mọc từ đất lên → phải crop ở bottom màn hình → che UI → bất tiện
- Nếu random position → hoa xuất hiện giữa màn đột ngột → jump scare → không thư giãn

#### 5.1.4 Micro-animation & Juice (Game Feel)

**Khi tap thành công:**

| Animation | Chi tiết | Thời gian |
|---|---|---|
| 1. **Touch feedback** | Hoa phản ứng ngay khi finger chạm (scale 1.0 → 0.9) | 50ms |
| 2. **Pop effect** | Hoa vỡ thành 6–8 cánh hoa bay ra | 200ms |
| 3. **Score fly** | "+10" (hoặc "+25", "+50"...) bay lên phía score | 400ms, ease-out |
| 4. **Particle sparkles** | 5–8 sparkle nhỏ bay theo hướng ngẫu nhiên | 300ms |
| 5. **Screen subtle pulse** | Background nhích sáng nhẹ (opacity +5%) → về lại | 200ms |
| 6. **Combo milestone** | Khi đạt x1.5 / x2 / x3 / Fever: animation đặc biệt riêng (xem bên dưới) |

**Khi miss (hoa biến mất không tap):**

| Animation | Chi tiết |
|---|---|
| 1. **Fade out** | Hoa mờ dần (opacity 1 → 0) |
| 2. **Shrink** | Scale giảm 1.0 → 0.8 |
| 3. **Combo break** | Nếu combo đang > x1: combo number rung (shake), hiện "x1" nhỏ → phai dần |
| 4. **Không có âm thanh buồn** | Không sound effect negative — giữ cảm giác thư giãn |

**Combo milestone animations:**

| Combo | Animation đặc biệt |
|---|---|
| **x1.5** | Combo counter pop lên + bounce. Ring glow mờ quanh hoa tiếp theo. |
| **x2** | Combo counter lớn hơn. Screen edge glow nhẹ màu vàng. Gentle chime pitch cao hơn. |
| **x3** | Combo counter x3 to + golden. Background nhích ấm hơn. Sparkle particles dày hơn. |
| **Fever Mode (30+)** | **5 GIÂY ĐẶC BIỆT:** Background chuyển sang golden hour. Hoa rơi nhanh + dày (spawn x3). Tất cả hoa có golden glow. BGM tăng cường. Auto-collect: hoa NGAY LẬP TỨC được thu khi xuất hiện (player không cần tap, không cần chạm). Cuối 5s: animation kết thúc ("FEVER!") → trở về normal. |

**Fever Mode End:**
- 5s countdown hiện giữa màn ("5... 4... 3... 2... 1...")
- Hết 5s: "FEVER OVER" flash + về lại normal spawn
- Hoa đang trên màn (nếu có) → auto-collected ngay

#### 5.1.5 Hoa trong Tutorial vs Thật

| Khía cạnh | Tutorial | Bàn chơi thật |
|---|---|---|
| Loài hoa | Chỉ Hoa Cúc | Tất cả 4 tier (drop rate: 60/25/10/5%) |
| Spawn rate | 1/2s | 1/0.5s (tùy phase) |
| Tốc độ rơi | Rất chậm | Chậm → Nhanh (tùy phase) |
| Số hoa max | 1–2 | 2–5 |
| Vị trí X | Cố định giữa màn | Random toàn màn (tránh edges 50px) |
| Combo reset | Không bao giờ (tutorial) | Có (reset cứng) |
| Mini-game event | Không | Có (1–2 lần/ván) |
| Booster | Không hiện | Có (bottom bar) |

#### 5.1.6 Timing Reference (cho dev)

```
Frame 0ms:    Player tap hoa
Frame 50ms:   Touch scale (0.9) + haptic feedback (nếu có)
Frame 100ms:  Pop animation start
Frame 200ms:  Particle spawn
Frame 300ms:  Score number spawn
Frame 400ms:  Score number reach score counter
Frame 600ms:  Hoa biến mất hoàn toàn
Frame 700ms:  Hoa mới bắt đầu spawn (nếu cần)
```

> **Frame rate:** 60 FPS. Tất cả animation nên smooth (interpolate, không step).

### 5.2 Hệ thống Combo

| Combo | Điều kiện | Bonus |
|---|---|---|
| x1 | Bình thường | — |
| x1.5 | 5 hoa liên tiếp không miss | +50% điểm |
| x2 | 10 hoa liên tiếp | +100% điểm |
| x3 | 20 hoa liên tiếp | +200% điểm + hiệu ứng đặc biệt |
| **Fever Mode** | 30 hoa liên tiếp | 5 giây auto-collect: hoa rơi nhanh (x3 spawn) nhưng KHÔNG CẦN TAP, mỗi hoa tự thu = x3 điểm + bonus xu |

**Combo reset:** Miss bất kỳ hoa nào → về x1 ngay, không grace period, không phân biệt tier.

### 5.3 Công thức điểm

```
Điểm ván = Σ (Điểm_hoa × Hệ_số_hiếm × Combo_multiplier × Booster)
```

| Độ hiếm hoa | Điểm cơ bản |
|---|---|
| Thường | 10 pts |
| Hiếm | 25 pts |
| Sự kiện | 50 pts |
| Huyền thoại | 100 pts |

### 5.4 Booster trong ván

| Booster | Hiệu ứng | Cooldown |
|---|---|---|
| ⚡ x2 Điểm | Nhân đôi điểm 10 giây | 60s |
| 🌀 Tăng tốc nở | Hoa xuất hiện nhiều hơn 15 giây | 90s |
| ❄️ Đóng băng thời gian | Dừng đồng hồ 5 giây | 120s |
| 🧲 Nam châm | Tự động thu toàn màn hình 3 giây | 180s |

### 5.5 Mini-game trong ván (Random Events)

Xuất hiện ngẫu nhiên 1–2 lần/ván để phá nhịp và tạo surprise:

- **Bướm vàng:** Tap nhanh 5 lần trong 2 giây → nhân x5 điểm
- **Mưa hoa:** 3 giây hoa rơi dày đặc → tap càng nhiều càng tốt
- **Hoa ẩn:** Hoa ẩn sau lá, tap đúng vị trí để lộ → nhận xu bonus
- **Đôi hoa:** 2 hoa xuất hiện cùng lúc, tap 1 trong 1 giây → nhận cả hai

---

## 6. Vòng lặp gameplay

### 6.1 Core Loop

```
[Bắt đầu ván]
      ↓
[Tap thu hoa → Combo → Fever Mode]
      ↓
[Kết ván → Nhận điểm / Xu / Hạt giống]
      ↓
[Nâng cấp Hoa / Chậu / Thời gian]
      ↓
[Mở khóa nội dung mới]
      ↓
[Bắt đầu ván tiếp theo]  ← quay lại đầu
```

### 6.2 Secondary Loops

#### 🌱 Trồng & Thu hoạch (Garden Loop)
```
[Dùng Hạt giống → Trồng vào Vườn (theo Area đã mở khóa)]
      ↓
[Chờ thời gian thực (30 phút – 8 giờ) tùy loài]
      ↓
[Thu hoạch → Nhận Token / Skin / Hoa hiếm]
      ↓
[Đổi lấy vật phẩm tại Garden Shop]
```

#### 🗺️ Garden Areas (Single-Board Architecture)

Thay vì nhiều "levels" như Candy Crush, HOA dùng **Garden Areas** — mỗi Area là một vùng địa lý/chủ đề với bộ hoa và visual riêng. Không có màn thua, không có lives — chỉ là **visual progression** để giữ người chơi.

| Area | Chủ đề | Bộ hoa | Background | Unlock yêu cầu |
|---|---|---|---|---|
| **1. Vườn Nhà** | Đồng quê Việt Nam | Hoa Cúc, Hoa Hồng | Ruộng bậc thang, nắng vàng | Mặc định |
| **2. Vườn Nhiệt Đới** | Rừng nhiệt đới | Lavender, Tulip | Rừng xanh, lá cây rậm | Player Lv 10 |
| **3. Vườn Nhật Bản** | Zen, minimalist | Hoa Anh Đào, Hoa Maples | Cánh đồng tuyết, đền torii | Player Lv 25 |
| **4. Vườn Hà Lan** | Bồng lai châu Âu | Hoa Tulip đỏ, Hoa Tulip trắng | Cánh đồng hoa bạt ngàn | Player Lv 40 |
| **5. Vườn Mùa Đông** | Winter wonderland | Hoa Tuyết, Hoa Mai trắng | Tuyết phủ trắng, nhà gỗ | Player Lv 60 |
| **6. Vườn Huyền Thoại** | Cổ tích, thần tiên | Hoa Sen Vàng + tất cả hoa hiếm | Rừng ánh sáng, pháo hoa | Player Lv 80 |

> **Design rationale:** Mỗi Area mở → player thấy "tôi đã tiến bộ" → có động lực chơi tiếp. Không có frustrated state (thua) nên phù hợp pillar "Thư giãn".

#### 📋 Nhiệm vụ (Quest Loop)
```
[Nhận nhiệm vụ ngày / tuần]
      ↓
[Hoàn thành điều kiện (đạt X điểm, thu Y hoa loại Z...)]
      ↓
[Nhận thưởng: Xu · Kim cương · Hạt giống đặc biệt]
```

#### 🎉 Sự kiện (Event Loop)
```
[Sự kiện khai mạc (7–14 ngày)]
      ↓
[Chơi ván → Thu token sự kiện]
      ↓
[Đổi token → Hoa giới hạn / Skin / Chậu độc quyền]
      ↓
[Leaderboard sự kiện → Top nhận phần thưởng đặc biệt]
```

#### 👥 Cộng đồng (Social Loop)
```
[Chơi → Đạt thành tích / Mở hoa mới]
      ↓
[Chia sẻ vườn / hoa lên Feed hoặc bạn bè]
      ↓
[Nhận Like → Xu bonus | Bạn bè vào thăm → Cả hai nhận thưởng]
```

---

## 7. Hệ thống hoa & độ hiếm

### 7.1 Bảng phân loại

| Tier | Tên | Màu viền | Drop rate | Điểm | Thời gian trên màn |
|---|---|---|---|---|---|
| 1 | Thường | Trắng | 60% | 10 pts | 4s |
| 2 | Hiếm | Xanh | 25% | 25 pts | 3s |
| 3 | Sự kiện | Cam/Vàng | 10% | 50 pts | 2.5s |
| 4 | Huyền thoại | Tím | 5% | 100 pts | 2s |

### 7.2 Thuộc tính hoa (Flower Attributes)

Mỗi hoa có bộ chỉ số riêng khi được **trồng trong vườn:**

| Thuộc tính | Mô tả |
|---|---|
| **Bloom Speed** | Thời gian từ trồng → thu hoạch |
| **Yield** | Token/xu/skin thu được khi thu hoạch |
| **Rarity Bonus** | % bonus điểm khi xuất hiện trong ván |
| **Combo Seed** | Giảm số hoa cần tap để kích hoạt Fever Mode |

### 7.3 Danh sách hoa mẫu (launch roster)

| # | Tên hoa | Tier | Bloom Speed | Yield | Nguồn mở khóa |
|---|---|---|---|---|---|
| 1 | Hoa Cúc | Thường | 30 phút | 10 xu | Mặc định |
| 2 | Hoa Hồng | Thường | 1 giờ | 20 xu | Lv3 |
| 3 | Hoa Lavender | Hiếm | 2 giờ | 1 token | Lv8 |
| 4 | Hoa Tulip | Hiếm | 3 giờ | 2 token | Lv12 |
| 5 | Hoa Anh Đào | Sự kiện | 4 giờ | 1 skin | Sakura Week |
| 6 | Hoa Sen Vàng | Huyền thoại | 8 giờ | 5 token + 1 skin | IAP hoặc Event Top 10 |

---

## 8. Hệ thống nâng cấp

### 8.1 Nâng cấp Chậu hoa

| Level | Chi phí (xu) | Buff |
|---|---|---|
| Lv1 | — | Baseline |
| Lv2 | 200 | Bloom Speed -10% |
| Lv3 | 500 | +1 slot trồng phụ |
| Lv4 | 1.000 | Yield +20% |
| Lv5 | 2.000 | Bloom Speed -20% |
| Lv6 | 4.000 | +1 slot trồng phụ |
| Lv7 | 7.000 | Yield +40% |
| Lv8 | 12.000 | Bloom Speed -30% |
| Lv9 | 20.000 | +1 slot trồng phụ |
| Lv10 | 35.000 | Yield +100% · Bloom Speed -50% |

### 8.2 Mở khóa Thời gian chơi

| Tier | Thời gian | Yêu cầu mở khóa |
|---|---|---|
| 1 | 1 phút | Mặc định |
| 2 | 3 phút | Đạt tổng 500 pts |
| 3 | 5 phút | Đạt tổng 2.000 pts |
| 4 | 10 phút | [Tạm khóa — mở sau config] |

### 8.3 Nâng cấp Hoa (Flower Mastery)

Mỗi loài hoa có **5 mức Mastery** — tăng khi người chơi thu thập đủ số lần:

| Mastery | Yêu cầu | Bonus |
|---|---|---|
| ★☆☆☆☆ | 0 lần | Baseline |
| ★★☆☆☆ | 20 lần | Điểm cơ bản +10% |
| ★★★☆☆ | 50 lần | Bloom Speed -10% |
| ★★★★☆ | 100 lần | Điểm cơ bản +25% |
| ★★★★★ | 200 lần | Unlock skin độc quyền + Điểm +50% |

---

## 8b. Hệ thống Player Level (Account Progression)

Ngoài Flower Mastery và Chậu Level, player có **Player Level** tổng — xác định quyền truy cập Garden Areas, hoa mới, và các tính năng khác.

| Player Level | Tổng điểm cần | Unlock | Ghi chú |
|---|---|---|---|
| 1 | 0 | Hoa Cúc, ván 1 phút | Tutorial |
| 2 | 100 | +1 slot trồng | — |
| 3 | 300 | Hoa Hồng, ván 3 phút | — |
| 5 | 1.000 | Unlock Vườn Nhiệt Đới | — |
| 8 | 3.000 | Hoa Lavender | — |
| 10 | 6.000 | Vườn Nhiệt Đới mở toàn bộ | — |
| 12 | 10.000 | Hoa Tulip, ván 5 phút | — |
| 15 | 18.000 | Booster pack x2 (miễn phí 1 lần) | — |
| 20 | 35.000 | Unlock Vườn Nhật Bản | — |
| 25 | 55.000 | Hoa Anh Đào (Sự kiện unlock) | — |
| 30 | 80.000 | [Tạm khóa — mở sau config] | — |
| 40 | 150.000 | Unlock Vườn Hà Lan | — |
| 50 | 300.000 | Hoa Sen Vàng (Huyền thoại) | — |
| 60 | 500.000 | Unlock Vườn Mùa Đông | — |
| 80 | 1.000.000 | Unlock Vườn Huyền Thoại | Endgame |
| 100 | 2.000.000 | Title "Thần Hoa" + skin độc quyền | Cap |

> **Tính nhanh:** 1 ván 3 phút tốt = ~300–500 pts → 2.000 ván để max level. Free-to-play = 4–6 tháng chơi thường xuyên → hoàn toàn acceptable cho casual.

---

## 9. Hệ thống tiền tệ & Economy

### 9.1 Bảng tiền tệ

| Tiền tệ | Icon | Cách kiếm | Cách tiêu | Ghi chú |
|---|---|---|---|---|
| **Xu vàng** | 🪙 | Chơi ván, thu hoạch, daily login | Nâng cấp chậu, mua hoa, booster | Soft currency |
| **Kim cương** | 💎 | IAP, sự kiện, achievement milestone | Mở hoa hiếm, skip thời gian, skin, theme | Premium currency |
| **Token sự kiện** | 🎫 | Chỉ trong thời gian sự kiện | Đổi vật phẩm giới hạn | Expire sau event |
| **Hạt giống** | 🌱 | Sau mỗi ván, nhiệm vụ | Trồng hoa trong vườn | Consumable |

### 9.2 Earn/Spend Rate tham khảo (per session 3 phút)

| Nguồn | Xu kiếm được |
|---|---|
| Ván chơi (cơ bản) | 50–150 xu |
| Combo x2 trở lên | +30–100 xu bonus |
| Rewarded Ads sau ván | x2 xu ván vừa rồi |
| Daily Login Day 1 | 100 xu |
| Nhiệm vụ ngày | 200–500 xu |

| Chi phí tiêu biểu | Xu |
|---|---|
| Nâng Chậu Lv1→Lv2 | 200 xu |
| Mua Booster x2 Điểm (5 lần dùng) | 300 xu |
| Mua Hoa Hồng | 500 xu |

### 9.3 Kim cương — Định giá & Exchange rate

**Base rate tham khảo:** ~120đ / 100 💎 (trung bình từ bảng IAP)

| Vật phẩm | Giá 💎 | Tương đương | Design intent |
|---|---|---|---|
| Skip 1 giờ chờ hoa | 10 💎 | ~120đ | Rẻ — ai cũng mua được, tăng engagement |
| Skip 8 giờ (Huyền thoại) | 50 💎 | ~600đ | Vừa phải |
| Hoa Sự kiện (trong event) | 80 💎 | ~960đ | Collector mua nếu thích |
| Theme / Chậu skin | 100 💎 | ~1.200đ | Cosmetic, không ảnh hưởng gameplay |
| Hoa Huyền thoại | 200 💎 | ~2.400đ | Đáng giá cho collector |
| Boost x2 Điểm (10 lần) | 30 💎 | ~360đ | Tiện, không cần xem ad |
| Thêm 1 slot trồng vĩnh viễn | 250 💎 | ~3.000đ | Premium convenience |
| Mua 1 vé Event Pass | 150 💎 | ~1.800đ | Thay thế grind event |

> **Nguyên tắc kim cương:** Free player **không bị bottleneck** bởi 💎. Tất cả vật phẩm 💎 đều là **want**, không phải **need** — skip time không bắt buộc vì garden có thể chờ, hoa hiếm vẫn kiếm được qua event.

### 9.4 Token Shop — Sự kiện

Giá đổi token sự kiện (token chỉ kiếm được trong event, expire sau event):

| Vật phẩm | Token cần | Thiết kế |
|---|---|---|
| Xu (100) | 10 token | Entry-level, ai cũng đổi |
| Hạt giống thường | 15 token | Garden progression |
| Hoa Sự kiện | 80 token | Collector target |
| Chậu skin sự kiện | 120 token | Mid-tier reward |
| Hoa Huyền thoại sự kiện | 200 token | Top reward, chỉ top event players |
| Skip 1 giờ | 20 token | Convenience option | |

---

## 10. Monetization

### 10.1 Ads Strategy

| Loại | Trigger | Tần suất |
|---|---|---|
| **Rewarded Video** | Sau ván: x2 xu/điểm · Hồi phục booster · Thêm 30 giây | Opt-in, không giới hạn |
| **Interstitial** | Sau mỗi 3 ván thua hoặc 5 ván bình thường | Max 1 lần/3 phút |
| **Banner** | Main Screen, Shop — vị trí không che gameplay | Luôn hiển thị (ẩn khi mua No-Ads) |

### 10.2 IAP Packages

| Gói | Giá (VND) | Nội dung | Ghi chú |
|---|---|---|---|
| 🌸 Starter Pack | 19.000 | 500 💎 + Hoa Tulip (Hiếm) | Chỉ mua 1 lần |
| 💎 Gói Kim cương nhỏ | 29.000 | 200 💎 | — |
| 💎 Gói Kim cương lớn | 99.000 | 900 💎 (+100 bonus) | Most popular |
| 👑 Hoa Premium | 49.000 | 1 Hoa Huyền thoại chọn sẵn | — |
| 📅 Bloom Pass (tháng) | 59.000 | 50 💎/ngày · skin độc quyền · booster x2 | Subscription |
| 🚫 No Ads | 39.000 | Tắt toàn bộ quảng cáo không opt-in | Permanent |

### 10.3 Monetization Funnel

```
[Player mới] → Rewarded Ads (quen với giá trị)
      ↓ (ngày 3–7)
[Starter Pack offer] → Chuyển đổi casual → payer
      ↓ (ngày 14–30)
[Bloom Pass] → Retention + recurring revenue
      ↓
[Whale tier] → Hoa Huyền thoại IAP + Event exclusive
```

---

## 11. LiveOps & Sự kiện

### 11.1 Lịch sự kiện thường niên

| Tháng | Sự kiện | Hoa độc quyền |
|---|---|---|
| Tháng 1 | New Year Blossom | Hoa Mai vàng |
| Tháng 2 | Valentine Bloom | Hoa Hồng đỏ đặc biệt |
| Tháng 3–4 | Sakura Week | Hoa Anh Đào |
| Tháng 5 | Mother's Day Garden | Hoa Cẩm Chướng |
| Tháng 6 | Summer Tropic | Hoa Hướng Dương |
| Tháng 7 | Ocean Breeze | Hoa San Hô |
| Tháng 8–9 | Mid-Autumn Festival | Hoa Cúc vàng |
| Tháng 10 | Halloween Wither | Hoa Cúc đen (event only) |
| Tháng 11 | Thanksgiving Harvest | Hoa Phong Lan |
| Tháng 12 | Winter Wonderland | Hoa Tuyết |

### 11.2 Cấu trúc sự kiện chuẩn (7–14 ngày)

```
Ngày 1:    Khai mạc · Tặng hoa sự kiện đầu tiên miễn phí
Ngày 2–6:  Chơi ván → Thu token sự kiện · Leaderboard mở
Ngày 7:    Double Token weekend · Push notification
Ngày 8–13: Countdown · Hệ số token x1.5
Ngày 14:   Kết thúc · Trao phần thưởng Leaderboard · Flash sale 24h
```

### 11.3 Daily & Weekly Content

| Content | Tần suất | Phần thưởng |
|---|---|---|
| Daily Login | Hàng ngày | Xu · Hạt giống · Kim cương (day 7) |
| Daily Quest (3 nhiệm vụ) | Reset 00:00 | 200–500 xu |
| Weekly Quest | Reset Thứ 2 | 1.000 xu + 1 Hoa Hiếm |
| Leaderboard tuần | Reset Thứ 2 | Top 3: Kim cương · Top 10: Hoa Huyền thoại |
| Streak Reward | 7 ngày liên tiếp | Hoa Hiếm + Skin chậu |

---

## 12. UI/UX & User Flow

### 12.1 User Flow tổng quan

```
[Splash Screen]
      ↓
[Main Screen]
  ├── [Start Game] → [Chọn thời gian ván] → [In-game] → [Result Screen]
  ├── [Vườn hoa] → [My Garden] → [Trồng / Thu hoạch]
  ├── [Shop] → [Mua hoa / Chậu / Booster / IAP]
  ├── [Nâng cấp] → [Upgrade Hoa / Chậu / Thời gian]
  ├── [Sự kiện] → [Event Screen] → [Leaderboard / Đổi thưởng]
  └── [Profile] → [Thành tích / Album hoa / Cài đặt]
```

### 12.2 Main Screen

```
┌─────────────────────────────────┐
│  [Banner sự kiện - rotating]    │
├────────┬────────────────────────┤
│ 🪙 Xu  │  💎 Kim cương  │ 🎫 Token│
├─────────────────────────────────┤
│                                 │
│     🌸🌺🌼 Vườn hoa động 🌹🌷   │
│      (cây nở theo thời gian)    │
│                                 │
│       [  START GAME  ] ←nổi bật │
│                                 │
├────┬────┬──────┬────────┬───────┤
│Vườn│Shop│Nâng cấp│Sự kiện│Profile│
└─────────────────────────────────┘
```

### 12.3 In-game HUD

```
┌─────────────────────────────────┐
│ ⭐ 1,240 pts          ⏱ 01:23  │
├─────────────────────────────────┤
│                      [II] Pause │
│                                 │
│  🌸    🌺        🌼             │
│     🌹       🌷       🌸        │
│         🌻                      │
│   [Combo x2 🔥 15 hoa]         │
│                                 │
├─────────────────────────────────┤
│  [⚡x2] [🌀Nở] [❄️Đóng băng]  │
└─────────────────────────────────┘
```

### 12.4 Result Screen

```
┌─────────────────────────────────┐
│        ✨ KẾT QUẢ VÁN ✨        │
│                                 │
│  Điểm số:     2,480 pts  (★★★) │
│  Hoa thu:     47           🌸  │
│  Combo cao:   x3 Fever         │
│                                 │
│  🪙 +120 xu   🌱 +3 hạt giống  │
│                                 │
│  [📺 x2 Xu]   [Tiếp tục →]    │
└─────────────────────────────────┘
```

### 12.5 UX Guidelines

- **First-time experience (FTE):** Tutorial 3 bước, không thể skip, dưới 60 giây
- **Onboarding:** Ván đầu tiên 1 phút · Hoa xuất hiện chậm · Không có penalty
- **Notification:** Max 2 push/ngày (Garden ready + Daily Quest)
- **Accessibility:** Font size min 14sp · Contrast ratio ≥ 4.5:1 · Colorblind mode

### 12.6 Tutorial Chi tiết (3 bước)

Dành cho player lần đầu mở app:

| Bước | Screen | Nội dung | Tương tác player |
|---|---|---|---|
| **1. Chào & Giới thiệu** | Hoa Cúc xuất hiện giữa màn (pop-in animation) | "Chạm vào hoa để thu thập nhé!" | Tap vào hoa → hoa vỡ thành petal, +10 pts, hiện "Tuyệt!" |
| **2. Combo** | 3 hoa xuất hiện lần lượt 1 giây | "Thu thập liên tục để tăng COMBO!" | Tap 5 hoa liên tiếp → hiện "COMBO x1.5!" |
| **3. Kết ván & Thưởng** | Hết giờ (1 phút) → Result Screen | "Mỗi ván chơi bạn nhận Xu và Hạt giống để trồng vườn riêng!" | Nhấn "Tới Vườn" → Garden screen → hoàn tất tutorial |

> **Lưu ý:** Không có bước "mua gì đó", không có CTA monetization trong 3 bước đầu. Để player yêu game trước, monetization sau.

---

## 13. Art & Audio Direction

### 13.1 Art Direction

| Yếu tố | Định hướng |
|---|---|
| **Style** | 2D Flat + soft gradient · Pastel palette · Kawaii-inspired |
| **Màu chủ đạo** | Hồng nhạt (#FFB3C6) · Xanh lá mint (#C8F7C5) · Vàng kem (#FFF3CD) |
| **Hoa** | Vector stylized · Animate khi tap (pop + particle) |
| **Background** | Gradient nhẹ, thay đổi theo thời gian thực (sáng/chiều/tối) |
| **UI** | Bo tròn góc · Drop shadow nhẹ · Icon outlined 2px |

### 13.2 Animation Priority

| Animation | Priority |
|---|---|
| Hoa xuất hiện (pop + bounce) | P0 |
| Tap effect (burst + float away) | P0 |
| Fever Mode (bloom toàn màn) | P0 |
| Combo counter (scale up) | P1 |
| Garden bloom (time-lapse) | P1 |
| UI button press | P2 |

### 13.3 Audio Direction

| Yếu tố | Định hướng |
|---|---|
| **BGM** | Nhạc nền nhẹ nhàng, lo-fi acoustic · Thay đổi theo sự kiện |
| **SFX tap** | Pop nhẹ, khác nhau theo tier hoa (Thường → Huyền thoại) |
| **Combo** | Chime tăng dần pitch theo mức combo |
| **Fever Mode** | Nhạc bứt phá 5 giây · Giảm về sau khi kết |
| **Vườn** | ASMR nhẹ: tiếng gió, chim hót khi mở Garden screen |

---

## 14. Kỹ thuật & Platform

### 14.1 Technical Stack

| Layer | Công nghệ |
|---|---|
| Engine | Unity 2022 LTS |
| Backend | Firebase (Auth, Realtime DB, Analytics) |
| Ads SDK | Google AdMob + Meta Audience Network |
| IAP | Unity IAP (Google Play Billing + StoreKit) |
| Analytics | Firebase Analytics + Unity Analytics |
| Notifications | Firebase Cloud Messaging |
| Social | Facebook SDK (Facebook Instant Game) |

### 14.2 Platform Requirements

| Platform | Min OS | Target FPS | File Size |
|---|---|---|---|
| Android | Android 8.0 (API 26) | 60 FPS | < 80 MB |
| iOS | iOS 14.0 | 60 FPS | < 100 MB |
| Facebook Instant | — | 30 FPS | < 50 MB |

### 14.3 Performance Budget

- **Load time:** < 3 giây trên mid-range device
- **RAM:** < 300 MB runtime
- **Battery:** Không gây nóng máy sau 30 phút chơi liên tục

---

## 15. Kế hoạch phát triển

### 15.0 Team Composition & Feasibility

| Vai trò | Số người | Phụ trách |
|---|---|---|
| Game Developer | 1–2 | Core gameplay, spawning, combo logic, economy |
| UI/UX Developer | 1 | Screen flow, animation, button systems |
| Artist (2D) | 1 | Hoa sprites, background, UI, effects |
| Audio | 0.5 (outsource) | SFX + BGM |
| PM / Game Designer | 1 | Điều phối, balance, GDD, test |
| QA | 0.5 | Internal test |

> **Feasibility check:** MVP 1 tháng với 4–5 người (ít art + outsource audio) là **khả thi** nếu scope được giữ nghiêm ngặt:
> - ✅ Single board gameplay (không có level design)
> - ✅ 6 hoa launch (chỉ 2 Tier Thường, 2 Hiếm, 2 event)
> - ✅ Garden system cơ bản (trồng + thu hoạch, không có vườn động)
> - ✅ Firebase Backend-as-a-Service (không tự host)
> - ⚠️ Phải cắt: Không làm PvP, không làm Guild, không làm AR mode trong MVP
> - ⚠️ Phải cắt: Không có 6 Garden Areas đầy đủ — chỉ 1 background có variant màu

### 15.1 Milestone Roadmap

```
Tuần 1–2: PROTOTYPE
├── Core tap mechanic + Combo system (reset cứng)
├── Difficulty curve (4 phase)
├── 6 hoa (2 Thường + 2 Hiếm + 2 Sự kiện)
├── In-game HUD
├── Result Screen
└── Basic Garden screen (trồng + thu hoạch)

Tuần 3: ALPHA
├── Upgrade system (Chậu Lv1-5)
├── Player Level + Garden Areas (Area 1 + Area 2)
├── Economy cơ bản (xu, hạt giống, kim cương rate)
├── Tutorial 3 bước
├── Daily Quest + Login reward
├── Rewarded Ads integration
└── Internal QA

Tuần 4: BETA / MVP LAUNCH
├── IAP packages (Starter Pack, No Ads, Bloom Pass)
├── Interstitial + Banner Ads
├── Push notification (FCM)
├── Leaderboard tuần
├── UI/UX polish
├── App Store / Google Play submission
└── Soft launch (thị trường: Việt Nam hoặc Philippines)

Tháng 2: V1.1 — LiveOps Foundation
├── Valentine Bloom event (đầu tháng 2)
├── Thêm 4 hoa mới (lên 10 loài)
├── Social sharing
└── Chậu Lv6-10

Tháng 3: V1.2 — Sakura & Social
├── Sakura Week event
├── My Garden chia sẻ (chụp ảnh vườn gửi bạn)
├── Friend system cơ bản (visit vườn)
└── A/B test IAP pricing
```

### 15.2 Feature Priority Matrix

| Feature | Impact | Effort | Priority |
|---|---|---|---|
| Core tap + combo | Cao | Thấp | P0 |
| 6 hoa launch + độ hiếm | Cao | Trung | P0 |
| Result screen + reward | Cao | Thấp | P0 |
| Rewarded Ads | Cao | Thấp | P0 |
| Garden (trồng/thu hoạch) | Cao | Trung | P1 |
| IAP packages | Cao | Trung | P1 |
| Daily Quest + Login | Trung | Thấp | P1 |
| Bloom Pass | Trung | Trung | P1 |
| Event system | Cao | Cao | P2 |
| Leaderboard | Trung | Trung | P2 |
| Social sharing | Thấp | Thấp | P2 |
| My Garden chia sẻ | Thấp | Cao | P3 |

---

## 16. KPIs & Success Metrics

### 16.1 Retention Targets

| Metric | Target |
|---|---|
| Day 1 Retention | ≥ 45% |
| Day 7 Retention | ≥ 25% |
| Day 30 Retention | ≥ 12% |
| Session Length | ≥ 6 phút |
| Sessions/Day | ≥ 3 |

### 16.2 Monetization Targets

| Metric | Target |
|---|---|
| ARPDAU | ≥ $0.04 |
| Conversion Rate (payer) | ≥ 2.5% |
| Ads Fill Rate | ≥ 85% |
| Rewarded Ads per DAU | ≥ 2.5 lần |
| Bloom Pass Take Rate | ≥ 1.5% |

### 16.3 Launch Checklist

- [ ] Core Loop playable và fun với 5 người thử
- [ ] Crash rate < 1% trên Android 8+ và iOS 14+
- [ ] Rewarded Ads hoạt động ổn định
- [ ] IAP xử lý thành công 100% test case
- [ ] Không có lỗi data loss khi tắt app giữa chừng
- [ ] GDPR / Privacy Policy thỏa mãn Google Play và App Store

### 16.4 Risk Register

| Rủi ro | Xác suất | Tác động | Giảm thiểu |
|---|---|---|---|
| **Combo reset cứng gây frustration** | Cao | Cao | Chỉ dùng trong ván 3+ phút; ván 1 phút (onboarding) luôn warm-up |
| **Garden wait time gây churn** | Trung | Trung | Cho phép skip bằng 💎; push notification khi ready |
| **Spawn rate khó balance** | Trung | Trung | A/B test 3 curve khác nhau trong tuần đầu launch |
| **Art asset không kịp (6 hoa + background)** | Cao | Trung | Dùng placeholder màu solid trong prototype; art có thể thuê outsource tuần 2 |
| **Firebase cost vượt budget khi scale** | Thấp | Cao | Set billing alert sớm; có plan migrate về self-host nếu cần |
| **App Store rejection (Ads policy)** | Trung | Cao | Tuân thủ AdMob policy; test ads trên sandbox trước submit |
| **Team burnout (1 tháng MVP)** | Trung | Cao | Cut scope rõ ràng; MVP chỉ là "game chạy được", không phải "game hoàn hảo" |
| **Không đủ content giữ chân player** | Trung | Cao | Garden Areas + Flower Mastery là retention dài hạn; launch với 10 loài hoa |

---

## 17. Mở rộng tương lai

---

## 17. Mở rộng tương lai

### 17.1 Feature Backlog (Post V1.2)

| Feature | Mô tả | Điều kiện kích hoạt |
|---|---|---|
| **PvP Real-time** | Đua điểm với người chơi khác trong cùng khung thời gian | DAU > 10.000 |
| **Idle Mode** | Hoa tiếp tục sinh trưởng khi offline, nhận thưởng khi quay lại | V1.1 stable |
| **Social Gifting** | Gửi hoa, booster cho bạn bè | Friend system live |
| **My Garden Public** | Chia sẻ vườn lên community feed, vote đẹp | V1.2 live |
| **Guild / Flower Club** | Nhóm chơi cùng, đóng góp điểm chung để nhận reward tập thể | DAU > 50.000 |
| **AR Mode** | Đặt vườn hoa vào thực tế bằng camera | Long-term |
| **Narrative Events** | Chuỗi sự kiện có cốt truyện ngắn để tăng engagement | Long-term |

---

## Phụ lục

### A. Glossary

| Thuật ngữ | Định nghĩa |
|---|---|
| **Core Loop** | Vòng lặp hành động chính người chơi thực hiện liên tục |
| **Fever Mode** | 5 giây auto-collect khi đạt combo 30 hoa. Hoa rơi nhanh (x3 spawn) nhưng KHÔNG CẦN TAP — game tự thu ngay khi hoa xuất hiện. Mỗi hoa nhận x3 điểm + bonus xu. |
| **Bloom Speed** | Tốc độ hoa trưởng thành trong vườn |
| **Mastery** | Cấp độ thành thạo từng loài hoa (★ đến ★★★★★) |
| **Token** | Tiền tệ sự kiện, expire sau khi event kết thúc |
| **Soft Launch** | Ra mắt ở 1 thị trường nhỏ để test trước khi global |

### B. Revision History

| Version | Ngày | Thay đổi |
|---|---|---|
| 1.0 | 2026-04-21 | Tạo từ HOA.docx gốc (Mây Game) |
| 1.1 | 2026-04-21 | Review + bổ sung: Core Mechanics, Economy, Art/Audio, Tech, KPIs, Development Plan |
| 1.2 | 2026-04-21 | Game design decisions: Combo reset cứng, Difficulty curve 4 phase, Tutorial chi tiết 3 bước, Kim cương pricing (9.3), Token Shop pricing (9.4), Garden Areas architecture (6b), Player Level system (8b), Team composition + feasibility (15.0), Risk register (16.4), Calendar đủ 12 tháng |
| 1.3 | 2026-04-21 | Game Feel chi tiết: Spawn behavior (Petal Fall), Tutorial chỉ 1 loài hoa (Cúc), Micro-animation (6-step tap feedback), Combo milestone animations, Fever Mode end flow, Timing reference dev (5.1.2–5.1.6) |
| 1.4 | 2026-04-21 | Sửa mô tả Fever Mode (5.2, 5.1.4, Glossary): làm rõ auto-collect chứ không phải hoa "nở rộ" mọc lên |
| 1.5 | 2026-04-21 | Đơn giản hóa: Bỏ 10 phút (chỉ 1-3-5 phút), Difficulty curve gọn (3 phase), hoa rơi xuống không tính miss (tạm thời), giữ mini-game events |
| 1.6 | 2026-04-21 | Chống cảm giác trống: Tăng hoa tappable lên 4-6-8 (thay 2-3-4), thêm section 5.1.2b Layered Composition 3 lớp (Tappable + Decorative Petals + Atmospheric Particles) |

---

*Document maintained by Mây Game · Liên hệ: dokhaclinhbk@gmail.com*
