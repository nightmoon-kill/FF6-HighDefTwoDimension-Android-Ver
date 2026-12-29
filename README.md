# FF6-HighDefTwoDimension Android Ver

**FF6-HD2D 1.0 — Mod by นักป้ายยา (Convince2Pay)**

แอปเล่น Final Fantasy VI / Final Fantasy III (SNES) บน Android ที่ปรับปรุงจาก NONPLAE Pocket เพื่อประสบการณ์บนเครื่องเกมพกพา รองรับการสลับภาพ 2D ดั้งเดิมกับ HD-2D ในฉากที่รองรับ รวมถึงการใช้จอยจริงและหน้าจอที่สอง

An unofficial Android player mod for the SNES version of Final Fantasy VI (Final Fantasy III in the US), adapted for Android handhelds.

## ดาวน์โหลด / Download

ดาวน์โหลด **[FF6-HD2D-1.0-arm64.apk](https://github.com/nightmoon-kill/FF6-HighDefTwoDimension-Android-Ver/raw/refs/heads/main/FF6-HD2D-1.0-arm64.apk)** (ARM64) โดยตรงจาก repository

SHA-256: `b460d1aadd9d3e625bd286598486c63f2a916e69c638b619dc47065aff13869a`

- Version: **1.0**
- Android 11 ขึ้นไป / ARM64 (arm64-v8a) / OpenGL ES 3.0
- ต้องใช้ ROM .sfc หรือ .smc ที่คุณมีสิทธิ์ใช้งานเอง แอปไม่รวม ROM หรือไฟล์เพลงเกม
- หากเคยติดตั้ง FF6-HD2D Dev จากชุด Mod นี้ ให้ติดตั้งทับเพื่อรักษาข้อมูลเซฟ หากลายเซ็นไม่ตรงกัน ไม่ควรถอนแอปเดิมก่อนสำรองเซฟ

## ฟีเจอร์ / Features

- สลับ HD-2D / Original ได้ระหว่างเล่น (เฉพาะฉากที่รองรับ HD-2D)
- รองรับจอยจริง และซ่อน/ปรับความโปร่งใสปุ่มสัมผัสได้
- Fit to screen โดยรักษาสัดส่วนเดิม และ Border เปิด/ปิดได้
- Save State / Load State 5 ช่องต่อ ROM
- ความเร็ว 1×, 2× และ 4×
- เมนู Cheat พร้อมรายการ Game Genie 47 กลุ่มสำหรับ ROM US
- Dual-screen companion แบบแยกจอ: Party, Battle, Map tracker, Items, Key items, Extras และข้อมูล HP/MP, Gil, ศัตรู
- จดจำ ROM ล่าสุดหลังปิดแอป: เลือกไฟล์ครั้งแรก จากนั้นกด **Play last ROM**
- แก้การไฮไลต์เต็มจอเมื่อกดปุ่ม และจัดตำแหน่ง HUD ใหม่

## วิธีเริ่มใช้งาน / Getting started

1. ติดตั้ง APK บนอุปกรณ์ Android ที่รองรับ
2. เปิด FF6-HD2D แล้วกด Choose ROM เพื่อเลือกไฟล์เกมของคุณ
3. ตั้งค่า Overlay, ปุ่มควบคุม, Border และ Dual-screen ใน Settings ตามต้องการ
4. ครั้งถัดไปกด Play last ROM เพื่อเปิดไฟล์เดิม (หากย้าย/ลบไฟล์หรือสิทธิ์อ่านหมดอายุ ต้องเลือกใหม่)

## ข้อจำกัด / Known limitations

- การแสดงผล HD-2D บางฉากอาจต่างจากเวอร์ชัน PC หรือแสดงภาพ SNES ดั้งเดิม
- สูตรโกงอ้างอิง ROM US; ROM แปลไทยและ ROM hack อาจไม่รองรับทุกสูตร
- Dual-screen ใช้จอที่สองที่ Android ตรวจพบ; Map tracker แสดงตำแหน่งที่เดินผ่านใน session และ Auto A เป็นเพียงการกดยืนยันซ้ำ ไม่ใช่ AI ต่อสู้
- ผ่านการบิลด์และชุดทดสอบโค้ดแล้ว แต่ยังไม่ได้ทดสอบครบทุกฉากหรืออุปกรณ์สองจอ และยังต้องตรวจสอบการจำ ROM หลังรีสตาร์ตบนเครื่องจริง

## Credits / ขอขอบคุณ

- **[saieno / Saieno Studios — FF6-HD2D](https://github.com/saieno/FF6-HD2D)** — โปรเจกต์ HD-2D ต้นแบบบน PC และแนวทางงานภาพ/เอฟเฟกต์
- **[GeigeeTech — AtmaRecomp](https://github.com/GeigeeTech/AtmaRecomp)** — แรงบันดาลใจและข้อมูลอ้างอิงสำหรับแนวคิด Dual-screen Companion (ระบบ Android นี้ใช้แกน SNES ของตัวเอง)
- **[นอนแปล (NONPLAE)](https://www.facebook.com/profile.php?id=61593253431627)** — เครดิตเวอร์ชัน Android / NONPLAE Pocket ต้นทาง
- **LakeSnes — angelo_wf and contributors** — แกนจำลอง SNES, MIT License (ประกาศและข้อความสัญญาอนุญาตอยู่ใน APK ที่ `assets/LakeSnes.txt`)
- **[นักป้ายยา / Convince2Pay](https://www.youtube.com/@convince2pay)** — ผู้ปรับปรุง Android mod ชุดนี้

ขอบคุณทุกผู้พัฒนาและชุมชนที่ทำให้โปรเจกต์นี้เกิดขึ้นได้

## ข้อมูลการเผยแพร่ / Distribution

Repository นี้ใช้เผยแพร่ APK, README และ Release notes เท่านั้น ไม่อัปโหลดซอร์สโค้ดของ Android mod, ROM, ไฟล์เซฟ, หรือคีย์เซ็นแอป

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Square Enix, Saieno Studios, or the AtmaRecomp project. Final Fantasy VI and its original content belong to their respective rights holders. The referenced upstream projects retain their own licensing terms; credits are not a grant of rights to third-party material.
