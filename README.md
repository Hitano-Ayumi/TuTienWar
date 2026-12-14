# TuTienWar
# ⚔️ TuTienWar
![Minecraft](https://img.shields.io/badge/Minecraft-1.21.x%20(Paper%20%2F%20UniverseSpigot)-48FB6A?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square)
![Depend](https://img.shields.io/badge/Depend-TuTienCore-purple?style=flat-square)
**TuTienWar** là addon **Tông Môn Chiến** chuyên biệt cho máy chủ **SMP Tu Tiên (3FMC)**, tích hợp trực tiếp vào hệ thống `/tongmon` có sẵn của `TuTienCore`. Plugin mang đến 4 chế độ giao tranh & tu luyện quy mô Tông Môn, hệ thống Buff & Hào quang Bá Chủ 3D, bảo vệ PvP toàn diện và hỗ trợ đầy đủ `PlaceholderAPI` / `TimeEvents`.
---
## ✨ Tính năng nổi bật
### 🏆 4 Chế độ Sự kiện & Giao tranh
1. **Chiếm Linh Mạch / Cứ Điểm (`Capture / KOTH`)**
   - Tranh đoạt khu vực WorldGuard (`Capture.Region`), tích điểm theo mỗi giây giữ trụ (`PointsPerHoldSecond`) và điểm hạ gục trong/ngoài vùng.
   - Hỗ trợ **chiếm trọn tức thì** khi 1 Tông Môn giữ trụ liên tục đủ thời gian (`InstantCaptureSeconds`, mặc định `180s`).
   - Tự động phát thưởng Top 1–3, MVP và cộng trực tiếp `GuildPower` vào `TuTienCore`.
2. **Thách Đấu Tông Môn 1v1 (`Duel / Chiến Thư`)**
   - Gửi và chấp nhận Chiến Thư giữa 2 Tông Môn (`/tmwar challenge` & `/tmwar accept`).
   - Hỗ trợ **đặt cược Tiền (`Vault`) và Linh Thạch (`ProtocolScore2`)** có giới hạn trần (`MaxWagerMoney`, `MaxWagerLinhThach`).
   - Kiểm soát số thành viên online tối thiểu mỗi phe (`MinOnlinePerSide`), cooldown tái đấu và cộng/trừ `GuildPower` sau trận.
3. **Loạn Chiến Tông Môn (`FFA`)**
   - Giao tranh tự do toàn đấu trường hoặc giới hạn trong một WorldGuard region (`FFA.ArenaRegion`).
   - Hỗ trợ vùng nóng **Hotzone ×2 điểm** (`FFA.BonusRegion`) kèm tùy chọn **chặn farm điểm bằng Cung/Nỏ trong Hotzone** (`NoBowPointsInHotzone`).
4. **Linh Mạch Giáng Thế (`LinhMach`)**
   - Kết hợp **tọa thiền tăng tốc Linh Khí** và **PvP bảo kê tranh đoạt**: chia thành nhiều đợt (`TotalWaves`), tự động báo trước và dịch chuyển ngẫu nhiên trong danh sách điểm (`Spots`).
   - **3 Phẩm chất Linh Mạch:** *Linh Mạch Thường* (`1.0x`), *Linh Mạch Tinh Khiết* (`1.15x`), *Thiên Địa Linh Mạch* (`1.40x`) với trọng số theo từng đợt.
   - **Hiệu ứng 3D tầm xa (không phá block map):** Cột sáng kiểu Beacon (`BlockDisplay`, nhìn thấy từ 250+ block), biển tên nổi (`TextDisplay`), vòng trận pháp & xoắn ốc particle tự hóa đỏ khi có **Tranh Chấp**.
   - **Cơ chế chiến thuật sâu:**
     - Giữ `Shift` trong vòng để tự động ngồi tọa thiền (`GSit`).
     - **Tranh Chấp (`ContestedMultiplier`)** khi có từ 2 thế lực trở lên trong vòng.
     - **Chia Loãng (`Dilution`)** khi quá nhiều người ngồi cùng lúc để khuyến khích chia người ra vòng ngoài bảo kê.
     - **Đánh bật tọa thiền cận chiến** kèm thời gian khóa ngồi lại (`MeleeUnseatCooldownSeconds`).
     - **Thưởng Bảo Kê (`DefenderKillBonus`)** cho người hạ đối thủ quanh vòng, **scale thưởng theo 15 bậc Rank** (`tutien.linhkhi.<rank>`) và **chống treo clone theo IP** (`MaxAccountsPerIp`).
### 👑 Buff Bá Chủ & Hào Quang 3D (`OverlordBuff`)
- Tông Môn vô địch Chiếm Linh Mạch / Loạn Chiến nhận danh hiệu & **Buff Bá Chủ** trong thời hạn cấu hình (mặc định 2 giờ):
  - Tăng Máu tối đa (`BonusMaxHealth`), Sát thương (`BonusAttackDamage`) và nhịp hồi Linh Khí định kỳ (`BonusLinhKhiPerPulse`).
  - Viền phát sáng (`Glowing`) tùy chỉnh 12 màu.
  - **6 kiểu Hào Quang Particle 3D:** `BLOOD_LOTUS`, `CRIMSON_SPIRAL`, `BLOOD_CROWN`, `IMPERIAL_GOLD`, `SOVEREIGN_SPARK`, `CELESTIAL_JADE` (hỗ trợ xem trước và đổi trực tiếp trong game bằng `/tmwaradmin aura`).
### 🛡️ Bảo vệ PvP & Chống lạm dụng
- **Chống đánh nhầm đồng môn** (`BlockFriendlyFireAlways`) theo dữ liệu Tông Môn `TuTienCore`.
- **Giữ đồ & EXP khi tử trận** (`KeepInventoryInWar`) — an toàn tuyệt đối cho trang bị `MMOItems` / Donate.
- **Anti-Farm Kill Cooldown** chống cày điểm hạ gục lặp lại trên cùng 1 mục tiêu.
- **Chặn bắn cung / nỏ / thuốc ném / Ender Pearl** xuyên vùng an toàn (`NoProjectileRegions`, `BlockPearlAcrossSafeZone`).
