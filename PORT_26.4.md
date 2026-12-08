# Ghi chú port lên Minecraft 26.4

Tài liệu này tổng hợp các thay đổi của Minecraft Java 26.4 ("Deep Freeze") có thể ảnh hưởng đến Small Logic Tweaks, cùng danh sách việc cần làm khi tạo nhánh `26.4`.

- Thời điểm tổng hợp: 04/12/2026.
- Nguồn: 14 bài ghi chú bản vá chính thức của Mojang (snapshot 1–10, pre-release 1–3, release candidate 1), lấy từ `https://launchercontent.mojang.com/v2/javaPatchNotes.json`. Nội dung trùng với các bài trên `minecraft.net/en-us/article`.

---

## 1. Tình trạng phát hành

**26.4 đã phát hành ngày 08/12/2026.** Bản này xuất hiện trên manifest của Mojang (`version_manifest_v2.json`) vào khoảng 16:03 UTC (23:03 UTC+7). Trước đó, ngày 07/12/2026, Mojang ra thêm `26.4-rc-2` chỉ để sửa MC-313023 (phá khối nhanh hơn dự kiến).

Fabric API `0.169.2+26.4` (đăng ngày 07/12/2026) được gắn nhãn `26.4` trên Modrinth vào khoảng 16:25 UTC cùng ngày. Không có bản dựng mới riêng cho bản phát hành.

| Bản dựng | Ngày | Data pack | Resource pack |
| :--- | :--- | :---: | :---: |
| `26.4-snapshot-1` | 22/09/2026 | 122.0 | 98.0 |
| `26.4-snapshot-2` | 29/09/2026 | 122.1 | 99.0 |
| `26.4-snapshot-3` | 06/10/2026 | 123.0 | 100.0 |
| `26.4-snapshot-4` | 13/10/2026 | 124.0 | 100.1 |
| `26.4-snapshot-5` | 20/10/2026 | 125.0 | 100.2 |
| `26.4-snapshot-6` | 27/10/2026 | 125.1 | 101.0 |
| `26.4-snapshot-7` | 03/11/2026 | 126.0 | 102.0 |
| `26.4-snapshot-8` | 10/11/2026 | 127.0 | 103.0 |
| `26.4-snapshot-9` | 17/11/2026 | 128.0 | 104.0 |
| `26.4-snapshot-10` | 17/11/2026 | — | — |
| `26.4-pre-1` | 24/11/2026 | 128.1 | — |
| `26.4-pre-2` | 27/11/2026 | 128.2 | — |
| `26.4-pre-3` | 01/12/2026 | — | — |
| `26.4-rc-1` | 03/12/2026 | **129.0** | **104.0** |

Dấu "—" nghĩa là bài ghi chú của bản đó không công bố số phiên bản mới.

## 2. Tình trạng loader và thư viện

| Thành phần | Nhánh `26.3` đang dùng | Bản có cho 26.4 (04/12/2026) |
| :--- | :--- | :--- |
| Fabric loader | `0.19.5` | `0.20.1` |
| Fabric API | `0.160.5+26.3` | `0.169.0+26.4` cho `26.4-rc-1`, ra ngày 04/12/2026 |
| Fabric Loom | `1.16-SNAPSHOT` (`1.16.3`) | `1.19-SNAPSHOT` (`1.19.7`), yêu cầu Gradle `>=9.8.0` |
| Gradle wrapper | `9.5.0` | `9.9.3` |
| NeoForge | `26.3.0.103` | **chưa có bản 26.4** trên `maven.neoforged.net/releases` |
| Java | `>=25` | ghi chú 26.4 không nhắc đến yêu cầu Java mới |

Thay đổi JVM duy nhất trong 26.4 là launcher tự đặt dung lượng heap (tối đa 25% RAM, không quá 4 GB). Thay đổi này không ảnh hưởng đến mod.

---

## 3. Thay đổi ảnh hưởng trực tiếp đến mod

### 3.1. Timber: rủi ro hành vi cao nhất

- **Snapshot 8, MC-312833**: Mojang đã sửa lỗi lá cây rụng khi cây mọc cạnh khúc gỗ không thuộc cây đó. Cách vanilla tính `DISTANCE` của lá có thể đã thay đổi.
  - [TimberHandler.java](common/src/main/java/net/enderirt/smalllogictweaks/handler/TimberHandler.java) đọc và ghi trực tiếp `LeavesBlock.DISTANCE`, `LeavesBlock.PERSISTENT` (cơ chế khoảng cách lá ảo).
  - Cần chạy lại GameTest của Timber và thử chặt cây đứng sát cây khác hoặc sát công trình gỗ.
- **Snapshot 6, MC-312780**: cây sồi, bạch dương, vân sam và cây rừng nhiệt đới lại biến khối dưới gốc thành đất như trước.
- **Snapshot 1**: `straight_trunk_placer` có thêm trường `trunk_width`, cho phép data pack tạo thân cây rộng hơn 1 khối. Cần xem việc dò thân cây có xử lý được thân rộng do data pack tạo ra hay không.

### 3.2. Loot table `jungle_leaves`: thay đổi cơ chế kiểm tra

Snapshot 8 thay đổi cách kiểm tra `minecraft:loot_table`, `minecraft:predicate` và `minecraft:item_modifier`:

- Phần lớn lỗi kiểm tra **không còn chặn** việc nạp phần tử.
- Hai loại lỗi giờ **chặn nạp pack**: tham chiếu đệ quy tới chính nó (qua tag hoặc ID), và thiếu giá trị ngữ cảnh mà phần tử cần.
- Có thêm báo cáo `loot_context_requirements.json` để tra cứu quy tắc kiểm tra.
- Pre-release 1, MC-313446: nhóm loot chỉ có một phần tử con không còn dừng chuỗi khi phần tử con thất bại.

[jungle_leaves.json](common/src/main/resources/data/small_logic_tweaks/loot_table/blocks/jungle_leaves.json) dùng `table_bonus` và các predicate `minecraft:tool/can_shear`, `minecraft:tool/can_silk_touch` trong ngữ cảnh block, nên khả năng cao vẫn hợp lệ. Cần chạy lại `LootTableGameTest` để xác nhận.

### 3.3. Dispenser chuyển sang data-driven: cơ hội mới

Snapshot 9 chuyển toàn bộ hành vi dispenser sang dữ liệu:

- Registry mới `dispense_behavior`. Mỗi tệp là danh sách hành vi, được thử lần lượt cho đến khi một hành vi thành công.
- Component mới `minecraft:dispense_behavior` gắn trên vật phẩm.
- Các kiểu hành vi đáng chú ý: `minecraft:transform_block` (dùng block transformer), `minecraft:convert_to_mud`, `minecraft:fill_bottle`, `minecraft:grow_plant`, `minecraft:shoot_projectile`.
- Block transformer mới `minecraft:honeycomb`.
- RC1: `shoot_projectile` chỉ chấp nhận `uncertainty` và `power` trong khoảng 0–128.

Các bản sửa đi kèm:

- MC-313326: dispenser giờ trừ độ bền dụng cụ hoặc tiêu hao vật phẩm khi biến đổi khối, giống người chơi.
- MC-313324: dispenser không còn cày đất từ phía dưới.
- MC-313186: bình nước xếp chồng không còn trả thừa chai khi biến đất thành bùn.

Hướng tận dụng, cần xác minh trước khi lên kế hoạch:

- Mục roadmap "Dispenser tool parity: axe stripping and scraping" trong [README.md](README.md) có thể làm hoàn toàn bằng JSON qua `transform_block`, không cần mixin. **Chưa kiểm tra** xem đã có block transformer cho việc bóc vỏ gỗ và cạo đồng bằng rìu hay chưa.
- Pickaxe reversion và Hydro-Hardening có thể được mở rộng cho dispenser theo cùng cách.

### 3.4. Mixin cần kiểm tra lại điểm đích

| Mixin | Lý do |
| :--- | :--- |
| `TurtleEggBlockMixin` | Pre-release 1, MC-313363: sửa âm thanh zombie im lặng dẫm trứng rùa, nghĩa là mã `TurtleEggBlock` đã bị chỉnh. |
| `AnvilMenuMixin` | Snapshot 7 thêm điều khiển bàn phím và đọc màn hình cho các màn hình chơi. Snapshot 8, MC-313088 sửa lỗi tiêu điểm khi lấy vật phẩm khỏi đe. |
| `PhantomSpawnerMixin` | Snapshot 9, MC-310401 sửa AI tấn công của phantom. Ghi chú không nhắc đến phần sinh phantom. |
| `ThrownPotionMixin` | Hành vi dispenser của `minecraft:thrown_potion` chuyển sang dữ liệu. Ghi chú không nói `AbstractThrownPotion#onHit` thay đổi. |
| `ItemEntityMixin`, `ItemEntityMergeMixin` | Pre-release 1, MC-312206 sửa bóng của vật phẩm khi được nhặt. Rủi ro thấp. |

Cách xác minh: biên dịch, sau đó chạy máy chủ với `-Dslt.mixinAudit=true` và kiểm tra dòng `[Mixin audit] PASSED`.

### 3.5. Rủi ro thấp

- **Fluid** (snapshot 4): bỏ hai kiểu `flowing_water` và `flowing_lava`, fluid giờ có thuộc tính `level` và `source`. Mod chỉ gọi `getFluidState(...).isEmpty()` trong [BoneMealHandler.java](common/src/main/java/net/enderirt/smalllogictweaks/handler/BoneMealHandler.java), nên gần như không bị ảnh hưởng.
- **Âm thanh lửa** (snapshot 9): fire và soul fire dùng âm thanh dập lửa khi bị phá. [AestheticKitchenHandler.java](common/src/main/java/net/enderirt/smalllogictweaks/handler/AestheticKitchenHandler.java) cũng phát `SoundEvents.FIRE_EXTINGUISH`, nên cần nghe thử xem âm thanh có bị chồng lên nhau không.
- **Nấm** (snapshot 1, 4, 5): nấm đỏ và nấm nâu đặt được ở mọi mức sáng, quy tắc lan cũng đổi. Không xung đột với việc Bone Meal biến đất thành mycelium.
- **Tag đổi tên** (snapshot 5): `#freeze_immune_entity_types` thành `#immune_to_freezing`, còn `#ignores_poison_and_regen` tách thành `#immune_to_poison` và `#immune_to_regeneration`. Mod không dùng các tag này.
- **Enchantment** (snapshot 4): `small_particle`, `large_particle` và `sound` của hiệu ứng `minecraft:explode` trở thành tùy chọn. Không ảnh hưởng đến `timber.json`.
- **Giao thức mạng** (snapshot 1, 5, 9): đổi cách áp dụng mã hóa, nén và trao đổi khóa khi đăng nhập. Có thêm payload `minecraft:mod_list`. Phần này do loader xử lý, còn `ConfigSyncPayload` chạy sau giai đoạn đăng nhập.
- **Đồ họa**: Vulkan trở thành API mặc định, dữ liệu đỉnh của địa hình được đóng gói lại. Mod không có mã render.

---

## 4. Nội dung gameplay mới

Mod không tương tác trực tiếp với các nội dung dưới đây. Danh sách chỉ để tham khảo khi viết changelog hoặc thử nghiệm:

- Quần xã Ice Caves; các khối Icicle, Ice Crystal, Brittle Ice.
- Mob Frostbite, hiệu ứng Freezing, vật phẩm Ice Ball, thuốc và mũi tên Freezing.
- Bộ khối Packed Ice Bricks, Snow Bricks, Calcite, Polished Calcite, Polished Calcite Bricks.
- Archetype Cold Sulfur Cube.
- Playlist cho jukebox (đặt rương phía trên), đĩa nhạc "Flurry".
- Phím "Repeat Recipe/Trade", điều khiển bàn phím cho màn hình chơi, cài đặt "Improved Fog" riêng.

---

## 5. Danh sách việc cần làm

Phạm vi hiện tại: chỉ port, **chưa thêm tính năng mới**.

- [x] Tạo nhánh `26.4` từ `26.3` (commit `aebf2ca`).
- [x] Tạm đặt `minecraft_version=26.4-rc-1`, `mod_version=1.6.1-mc26.4-rc-1`, `loader_version=0.20.1`, `mixin_version=0.17.5+mixin.0.8.7` (bản Mixin đi kèm loader `0.20.1`), `fabric_api_version=0.169.0+26.4`.
- [x] Đổi `"minecraft"` trong `fabric.mod.json` thành `"~26.4-"`. Dấu `-` ở cuối cho phép cả bản thử nghiệm như `26.4-rc-1`.
- [x] Tạm gỡ `include 'neoforge'` khỏi `settings.gradle`.
- [x] Nâng Loom lên `1.19-SNAPSHOT` (bản `1.19.7`) và wrapper Gradle lên `9.9.3`, chỉ trên nhánh này.
  - Loom `1.16.3` không đọc được metadata của 26.4 (`NumberFormatException: For input string: "3-mojang"`).
  - Loom `1.18.4` và `1.19.7` đều đòi Gradle mới hơn 9.5. Riêng `1.19.7` yêu cầu tối thiểu Gradle `9.8.0`.
- [x] Sửa lỗi biên dịch duy nhất: Fabric API cho 26.4 (`fabric-resource-conditions-api-v1` 7.x) đổi chữ ký `ResourceCondition#test` từ `RegistryOps.RegistryInfoLookup` sang `HolderGetter.Provider`. Đã cập nhật [TweaksConfigCondition.java](fabric/src/main/java/net/enderirt/smalllogictweaks/TweaksConfigCondition.java). Module `common` biên dịch được mà không cần sửa gì.
- [x] `./gradlew :common:test`: 41/41 bài đạt.
- [x] `./gradlew :fabric:runGameTestServer` với `-Dslt.mixinAudit=true`: 57/57 bài đạt, `[Mixin audit] PASSED: all mixin targets applied.` Kết quả này mới xác nhận cho Fabric, chưa có cho NeoForge.
- [x] **Ngày 08/12/2026**: đổi `minecraft_version=26.4`, `mod_version=1.6.1-mc26.4`, `fabric_api_version=0.169.2+26.4`, đổi `fabric.mod.json` về `"~26.4"`. Sau bước này, tên nhánh mới khớp với `minecraft_version`, đúng quy tắc mà `scripts/deploy.ps1` kiểm tra.
- [ ] Khi bật lại NeoForge, lưu ý `neoforge.mods.toml` lấy `${minecraft_range}` do [neoforge/build.gradle](neoforge/build.gradle) tự tính từ `minecraft_version` bằng cách ép phần sau dấu chấm thứ nhất sang số nguyên. Với `26.4-rc-1`, phép ép `"4-rc-1" as int` sẽ lỗi ngay ở bước cấu hình Gradle. Bước này chạy cho mọi module, nên kể cả `./gradlew :fabric:compileJava` cũng sẽ thất bại. Hai cách xử lý: tạm bỏ `neoforge` khỏi `settings.gradle` trên nhánh port cho đến khi có bản `26.4` chính thức, hoặc sửa cách tính để cắt phần hậu tố từ dấu `-` trở đi. Nếu sửa `build.gradle`, cần đồng bộ sang các nhánh khác theo quy ước trong `KNOWLEDGE.md`.
- [ ] Thử thủ công: Timber với cây sát nhau, nấu ăn trên lửa, chai nước trên concrete powder.
- [ ] Đợi NeoForge ra bản 26.4, sau đó bật loader `neoforge` cho nhánh này.
- [ ] Thêm nhánh `26.4` vào `scripts/deploy_config.json`, chuyển `scripts/` sang nhánh mới nhất theo quy ước trong `KNOWLEDGE.md`.
- [ ] Xác minh block transformer cho rìu, rồi đánh giá việc làm tính năng dispenser bằng JSON cho bản 1.7.
