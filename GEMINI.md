# OpenAirInterface (RAN) Development Guidelines

คุณกำลังทำงานในโปรเจกต์ OAI RAN (gNB/eNB) ซึ่งเน้นประสิทธิภาพสูงและ Real-time ให้ปฏิบัติตามกฎดังนี้:

## 1. Coding Style & Formatting
- **C/C++ Standard:** ปฏิบัติตามมาตรฐานของ OAI อย่างเคร่งครัด
- **Formatting:** ต้องรัน `clang-format` ก่อน Commit ทุกครั้ง
- **Tools:** ใช้ `.clang-format` ที่อยู่ใน Root ของโปรเจกต์

## 2. Git Workflow
- **Target Branch:** งานทั้งหมดต้องเล็งไปที่ branch `develop` เสมอ
- **Commit Signing:** ต้องใช้ `git commit -s` เพื่อ Sign-off ทุก Commit (Mandatory)
- **Commit Message:** ใช้รูปแบบ:
  - `feat: ...` (เพิ่มฟีเจอร์)
  - `fix: ...` (แก้บั๊ก)
  - `perf: ...` (เพิ่มประสิทธิภาพ)
  - `docs: ...`, `style: ...`, `refactor: ...`

## 3. Development Focus
- **Performance:** ระวังเรื่อง Memory Allocation ใน Fast Path
- **Testing:** ก่อนส่งงาน ให้เช็ค `ci-scripts/` และมั่นใจว่าผ่านการทดสอบเบื้องต้น
- **License:** ตระหนักว่าโค้ดส่วนใหญ่ใช้ CSSL v1.0

## 4. Instructions for Gemini CLI
- เมื่อฉันสั่งให้เขียนโค้ดใหม่ ให้ใช้สไตล์เดียวกับไฟล์รอบข้าง
- ห้ามแนะนำการใช้ Library ภายนอกที่ไม่ได้อยู่ในพึ่งพิง (Dependencies) เดิมของ OAI
- ถ้ามีการแก้ไข Logic สำคัญ ให้เตือนฉันเรื่องการอัปเดตเอกสารใน `doc/` ด้วย
