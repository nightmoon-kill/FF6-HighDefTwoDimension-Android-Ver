# FF6-HighDefTwoDimension Android Ver

**FF6-HD2D 1.0 — Mod by นักป้ายยา (Convince2Pay)**

<img width="5712" height="4284" alt="IMG_0924" src="https://github.com/user-attachments/assets/15fe8c61-363c-4c6f-9efe-9898a9799a10" />

[English](#english) | [ภาษาไทย](#ภาษาไทย)

**[Download APK / ดาวน์โหลด APK — v1.0 (ARM64)](https://github.com/nightmoon-kill/FF6-HighDefTwoDimension-Android-Ver/raw/refs/heads/main/FF6-HD2D-1.0-arm64.apk)**

SHA-256: `b460d1aadd9d3e625bd286598486c63f2a916e69c638b619dc47065aff13869a`

> **Graphics notice:** Android v1.0 does not reproduce every graphical effect in the original PC release. Some 3D models, shadows, blur, bloom and scene-specific effects are simplified or missing. See [graphics differences](#graphics-differences-from-the-original-pc-version).
>
> **หมายเหตุด้านกราฟิก:** Android v1.0 ยังแสดงกราฟิกไม่ครบเท่ากับ PC ต้นฉบับ อ่านรายละเอียดได้ใน [ความแตกต่างด้านกราฟิก](#ความแตกต่างด้านกราฟิกจากเวอร์ชัน-pc-ต้นฉบับ)

---

## English

FF6-HD2D is an unofficial Android player mod for the SNES version of Final Fantasy VI (released as Final Fantasy III in the US), adapted from NONPLAE Pocket for Android handhelds. It supports switching between original 2D and HD-2D rendering in supported scenes, physical controllers, and a second-screen companion.

### Download and requirements

Download **[FF6-HD2D-1.0-arm64.apk](https://github.com/nightmoon-kill/FF6-HighDefTwoDimension-Android-Ver/raw/refs/heads/main/FF6-HD2D-1.0-arm64.apk)** directly from this repository.

- Version: **1.0**
- Android 11 or later, ARM64 (arm64-v8a), and OpenGL ES 3.0.
- Requires your own legally obtained `.sfc` or `.smc` ROM. No game ROM or soundtrack is included.
- If you already have the FF6-HD2D Dev build from this mod installed, install the update over it to preserve your saves. If the signing certificates differ, back up your saves before uninstalling the old app.

### Features

- Switch between HD-2D and original rendering during gameplay in supported scenes.
- Physical controller support, hideable touch controls, and adjustable touch-control opacity.
- Fit-to-screen scaling that preserves the original aspect ratio, with an optional decorative border.
- Five save state and load state slots per ROM.
- Game speed controls: 1×, 2×, and 4×.
- Cheat menu with 47 groups of Game Genie codes for the US ROM.
- Dual-screen companion with Party, Battle, Map tracker, Items, Key items, Extras, HP/MP, Gil, and enemy information.
- Remembers the last selected ROM after closing the app. Select your ROM once, then use **Play last ROM**.
- Fixes the full-screen highlight triggered by button presses and improves the in-game HUD layout.

### Getting started

1. Install the APK on a compatible Android device.
2. Open FF6-HD2D and select **Choose ROM** to locate your game file.
3. Configure the overlay, controls, border, and dual-screen mode in **Settings**.
4. Next time, select **Play last ROM** to reopen the same file. If the file is moved or deleted, or its read permission is revoked, select it again.

### Known limitations

- Some HD-2D scenes may look different from the PC version or fall back to original SNES rendering.
- Cheats target the US ROM. Translated ROMs and ROM hacks may not support all codes.
- Dual-screen mode requires a secondary display recognized by Android. The map tracker shows positions visited during the current session. Auto A repeatedly presses the confirm button; it is not a battle AI.
- The application has passed build and code-level tests, but not every scene or dual-screen device has been tested. ROM persistence after restarting still needs verification on physical hardware.

### Graphics differences from the original PC version

**Android v1.0 is not a feature-complete port of the original PC renderer.** It is a separate mobile rendering implementation based on NONPLAE Pocket and the SNES emulation core. Expect differences even when HD-2D mode is enabled.

| Graphics feature | Current Android limitation |
| --- | --- |
| 3D characters and models | Some objects and characters that have detailed 3D representations on PC are displayed as upright SNES sprites or simplified geometry on Android. For example, the opening snowy march towards Narshe does not reproduce the PC's detailed 3D Magitek Armor models. This can look like missing textures, but the corresponding 3D model and material data are not present in the Android implementation. |
| Textures and environments | Android derives many surfaces from the original SNES graphics and reconstructs simplified terrain and selected structures. PC-specific scene geometry, material detail and environmental effects are not fully available. |
| Lighting and shadows | Basic lighting, shadow maps and contact shadows are implemented in supported scenes, but their coverage and quality are not equivalent to the PC renderer. Some shadows, local light sources and reflections may be simplified or absent. |
| Depth of field (blur) | Android uses an approximate blur based mainly on screen position in supported scenes. It does not reproduce the PC's full depth-of-field appearance. |
| Bloom and glow | Bloom shaders are included, and some scenes have an emissive glow, but the general bloom pass is not fully integrated into the active rendering pipeline. Highlights and light glow may therefore look weaker or differ from PC. |
| Weather and battle effects | Snow, mist, particles and spell effects are implemented only where supported by the mobile renderer. Their density, lighting, animation and timing may differ; some effects may be missing. |
| Scene coverage | The Android renderer recognizes selected maps and scene types. Unsupported scenes or incompatible ROM revisions may fall back to the original SNES image. |

**Why these differences exist:** The original [FF6-HD2D by Saieno Studios](https://github.com/saieno/FF6-HD2D) uses a custom desktop renderer built for OpenGL 4.5. Its release documentation states that the engine source and build tools are private, and that shaders and other data are built into the executable. The available Android project does not contain the complete PC rendering engine or all its scene-specific resources. Android instead uses a separate OpenGL ES 3.0 implementation, requiring different shader and rendering paths. These limitations are primarily due to incomplete feature and asset parity, not simply the mobile device's processing power.

Achieving closer visual parity would require access to the original rendering code and relevant resources with permission to use them, followed by adaptation and testing on Android. The current v1.0 remains unchanged; this section documents its known limitations, not a promise that all PC effects will be added.

### Credits

- **[saieno / Saieno Studios — FF6-HD2D](https://github.com/saieno/FF6-HD2D)** — Original PC HD-2D project and visual effects inspiration.
- **[GeigeeTech — AtmaRecomp](https://github.com/GeigeeTech/AtmaRecomp)** — Inspiration and reference for the dual-screen companion concept. This Android implementation uses its own SNES core.
- **[นอนแปล (NONPLAE)](https://www.facebook.com/profile.php?id=61593253431627)** — Credit for the original Android / NONPLAE Pocket version.
- **LakeSnes — angelo_wf and contributors** — SNES emulation core, MIT License. The license and copyright notice are included in the APK at `assets/LakeSnes.txt`.
- **[นักป้ายยา / Convince2Pay](https://www.youtube.com/@convince2pay)** — Android mod development and improvements.

Thank you to all the developers and communities who made this project possible.

### Distribution and disclaimer

This repository distributes APK files, README documentation, and release notes only. Android mod source code, game ROMs, save files, and signing keys are not published here.

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Square Enix, Saieno Studios, or the AtmaRecomp project. Final Fantasy VI and its original content belong to their respective rights holders. The referenced upstream projects retain their own licensing terms; credits are not a grant of rights to third-party material.


---

## ภาษาไทย

แอปเล่น Final Fantasy VI / Final Fantasy III (SNES) บน Android ที่ปรับปรุงจาก NONPLAE Pocket เพื่อประสบการณ์บนเครื่องเกมพกพา รองรับการสลับภาพ 2D ดั้งเดิมกับ HD-2D ในฉากที่รองรับ รวมถึงการใช้จอยจริงและหน้าจอที่สอง

### ดาวน์โหลดและความต้องการระบบ

ดาวน์โหลด **[FF6-HD2D-1.0-arm64.apk](https://github.com/nightmoon-kill/FF6-HighDefTwoDimension-Android-Ver/raw/refs/heads/main/FF6-HD2D-1.0-arm64.apk)** (ARM64) โดยตรงจาก repository

- Version: **1.0**
- Android 11 ขึ้นไป / ARM64 (arm64-v8a) / OpenGL ES 3.0
- ต้องใช้ ROM .sfc หรือ .smc ที่คุณมีสิทธิ์ใช้งานเอง แอปไม่รวม ROM หรือไฟล์เพลงเกม
- หากเคยติดตั้ง FF6-HD2D Dev จากชุด Mod นี้ ให้ติดตั้งทับเพื่อรักษาข้อมูลเซฟ หากลายเซ็นไม่ตรงกัน ไม่ควรถอนแอปเดิมก่อนสำรองเซฟ

### ฟีเจอร์

- สลับ HD-2D / Original ได้ระหว่างเล่น (เฉพาะฉากที่รองรับ HD-2D)
- รองรับจอยจริง และซ่อน/ปรับความโปร่งใสปุ่มสัมผัสได้
- Fit to screen โดยรักษาสัดส่วนเดิม และ Border เปิด/ปิดได้
- Save State / Load State 5 ช่องต่อ ROM
- ความเร็ว 1×, 2× และ 4×
- เมนู Cheat พร้อมรายการ Game Genie 47 กลุ่มสำหรับ ROM US
- Dual-screen companion แบบแยกจอ: Party, Battle, Map tracker, Items, Key items, Extras และข้อมูล HP/MP, Gil, ศัตรู
- จดจำ ROM ล่าสุดหลังปิดแอป: เลือกไฟล์ครั้งแรก จากนั้นกด **Play last ROM**
- แก้การไฮไลต์เต็มจอเมื่อกดปุ่ม และจัดตำแหน่ง HUD ใหม่

### วิธีเริ่มใช้งาน

1. ติดตั้ง APK บนอุปกรณ์ Android ที่รองรับ
2. เปิด FF6-HD2D แล้วกด Choose ROM เพื่อเลือกไฟล์เกมของคุณ
3. ตั้งค่า Overlay, ปุ่มควบคุม, Border และ Dual-screen ใน Settings ตามต้องการ
4. ครั้งถัดไปกด Play last ROM เพื่อเปิดไฟล์เดิม (หากย้าย/ลบไฟล์หรือสิทธิ์อ่านหมดอายุ ต้องเลือกใหม่)

### ข้อจำกัด

- การแสดงผล HD-2D บางฉากอาจต่างจากเวอร์ชัน PC หรือแสดงภาพ SNES ดั้งเดิม
- สูตรโกงอ้างอิง ROM US; ROM แปลไทยและ ROM hack อาจไม่รองรับทุกสูตร
- Dual-screen ใช้จอที่สองที่ Android ตรวจพบ; Map tracker แสดงตำแหน่งที่เดินผ่านใน session และ Auto A เป็นเพียงการกดยืนยันซ้ำ ไม่ใช่ AI ต่อสู้
- ผ่านการบิลด์และชุดทดสอบโค้ดแล้ว แต่ยังไม่ได้ทดสอบครบทุกฉากหรืออุปกรณ์สองจอ และยังต้องตรวจสอบการจำ ROM หลังรีสตาร์ตบนเครื่องจริง

### ความแตกต่างด้านกราฟิกจากเวอร์ชัน PC ต้นฉบับ

**Android v1.0 ยังไม่ใช่พอร์ตที่มีกราฟิกครบเท่ากับ PC** แต่เป็นระบบเรนเดอร์สำหรับมือถือที่พัฒนาต่อจาก NONPLAE Pocket และแกนจำลอง SNES ดังนั้นแม้เปิดโหมด HD-2D แล้ว ภาพบางฉากก็อาจแตกต่างจากต้นฉบับ

| ระบบกราฟิก | ข้อจำกัดของ Android ปัจจุบัน |
| --- | --- |
| โมเดลตัวละครและวัตถุ 3D | ตัวละครและวัตถุบางส่วนที่ PC ใช้โมเดล 3D รายละเอียดสูง บน Android ยังใช้สไปรต์ SNES แบบตั้งบนฉากหรือโมเดลอย่างง่าย ตัวอย่างคือฉากเดินฝ่าหิมะเข้าสู่เมือง Narshe ช่วงเปิดเกม ซึ่งยังไม่มีโมเดล Magitek Armor 3D ละเอียดแบบ PC อาจดูเหมือน Texture หาย แต่จริง ๆ แล้วข้อมูลโมเดลและวัสดุนั้นไม่มีอยู่ในระบบ Android ปัจจุบัน |
| Texture และฉาก | Android ใช้กราฟิก SNES ต้นฉบับมาสร้างพื้นผิว ภูมิประเทศ และสิ่งปลูกสร้างบางส่วนขึ้นใหม่ รายละเอียดโมเดล วัสดุ และเอฟเฟกต์สภาพแวดล้อมเฉพาะฉากจาก PC ยังมีไม่ครบ |
| แสงและเงา (Lighting / Shadow) | มีระบบแสงพื้นฐาน Shadow Map และเงาสัมผัสพื้นในฉากที่รองรับ แต่คุณภาพและความครอบคลุมยังไม่เท่ากับ PC เงา แหล่งกำเนิดแสงเฉพาะจุด และเงาสะท้อนบางส่วนอาจลดรายละเอียดลงหรือไม่แสดง |
| Depth of Field (Blur) | ใช้การเบลอโดยประมาณตามตำแหน่งบนจอเป็นหลักในฉากที่รองรับ ยังไม่สามารถแสดงความชัดลึกได้เหมือนระบบ PC ทั้งหมด |
| Bloom และ Glow | มี Shader สำหรับ Bloom และมีแสงเรืองในบางฉาก แต่ขั้นตอนประมวลผล Bloom ทั่วไปยังไม่ถูกใช้งานครบในเส้นทางเรนเดอร์หลัก แสงฟุ้งและแสงไฮไลต์จึงอาจอ่อนกว่าหรือแตกต่างจาก PC |
| สภาพอากาศและเอฟเฟกต์ต่อสู้ | หิมะ หมอก อนุภาค และเอฟเฟกต์เวทมนตร์รองรับเฉพาะส่วนที่ระบบมือถือมีการนำไปใช้ ความหนาแน่น แสง การเคลื่อนไหว และจังหวะอาจแตกต่างกันหรือมีบางเอฟเฟกต์ที่ไม่แสดง |
| การรองรับฉาก | ระบบ Android ตรวจจับแผนที่และประเภทฉากที่รองรับเป็นหลัก ฉากที่ไม่รองรับหรือ ROM revision ที่ไม่เข้ากันอาจกลับไปแสดงภาพ SNES ดั้งเดิม |

**สาเหตุที่ภาพไม่เหมือน PC:** โปรเจกต์ต้นฉบับ [FF6-HD2D ของ Saieno Studios](https://github.com/saieno/FF6-HD2D) ใช้ระบบเรนเดอร์เฉพาะสำหรับ OpenGL 4.5 บน PC โดยเอกสารต้นฉบับระบุว่า Source Code ของเอนจินและเครื่องมือบิลด์ยังเป็นส่วนตัว และ Shader กับข้อมูลทรัพยากรต่าง ๆ ถูกฝังไว้ในไฟล์ Executable ส่วน Source Code Android ที่มีอยู่ไม่ได้รวมระบบเรนเดอร์ PC และทรัพยากรเฉพาะฉากทั้งหมด จึงใช้ระบบ OpenGL ES 3.0 ที่พัฒนาแยกและมีเส้นทางการเรนเดอร์กับ Shader ต่างกัน ข้อจำกัดเหล่านี้จึงเกิดจากความไม่ครบถ้วนของระบบกราฟิกและทรัพยากรเป็นหลัก ไม่ใช่เพียงเพราะเครื่อง Android มีประสิทธิภาพต่ำกว่า PC

หากต้องการให้ภาพใกล้เคียงต้นฉบับมากขึ้น จำเป็นต้องมีโค้ดเรนเดอร์และทรัพยากรที่เกี่ยวข้องซึ่งได้รับอนุญาตให้ใช้งาน แล้วจึงพอร์ตและทดสอบบน Android เพิ่มเติม ตัวแอป v1.0 ในปัจจุบันยังไม่ได้แก้ไข ส่วนนี้เป็นการแจ้งข้อจำกัดที่ทราบ ไม่ใช่การรับประกันว่าจะเพิ่มเอฟเฟกต์จาก PC ได้ทั้งหมด

### เครดิตและคำขอบคุณ

- **[saieno / Saieno Studios — FF6-HD2D](https://github.com/saieno/FF6-HD2D)** — โปรเจกต์ HD-2D ต้นแบบบน PC และแนวทางงานภาพ/เอฟเฟกต์
- **[GeigeeTech — AtmaRecomp](https://github.com/GeigeeTech/AtmaRecomp)** — แรงบันดาลใจและข้อมูลอ้างอิงสำหรับแนวคิด Dual-screen Companion (ระบบ Android นี้ใช้แกน SNES ของตัวเอง)
- **[นอนแปล (NONPLAE)](https://www.facebook.com/profile.php?id=61593253431627)** — เครดิตเวอร์ชัน Android / NONPLAE Pocket ต้นทาง
- **LakeSnes — angelo_wf and contributors** — แกนจำลอง SNES, MIT License (ประกาศและข้อความสัญญาอนุญาตอยู่ใน APK ที่ `assets/LakeSnes.txt`)
- **[นักป้ายยา / Convince2Pay](https://www.youtube.com/@convince2pay)** — ผู้ปรับปรุง Android mod ชุดนี้

ขอบคุณทุกผู้พัฒนาและชุมชนที่ทำให้โปรเจกต์นี้เกิดขึ้นได้

### ข้อมูลการเผยแพร่และข้อสงวนสิทธิ์

Repository นี้ใช้เผยแพร่ APK, README และ Release notes เท่านั้น ไม่อัปโหลดซอร์สโค้ดของ Android mod, ROM, ไฟล์เซฟ, หรือคีย์เซ็นแอป

โปรเจกต์แฟนเกมที่ไม่เป็นทางการและไม่ใช่เพื่อการค้า ไม่ได้มีความเกี่ยวข้องหรือได้รับการรับรองจาก Square Enix, Saieno Studios หรือ AtmaRecomp สิทธิ์ใน Final Fantasy VI และเนื้อหาต้นฉบับเป็นของเจ้าของสิทธิ์ตามกฎหมาย โปรเจกต์ต้นทางแต่ละแห่งยังอยู่ภายใต้เงื่อนไขสัญญาอนุญาตของตนเอง การให้เครดิตไม่ถือเป็นการได้รับสิทธิ์ในการใช้เนื้อหาของบุคคลอื่น
