Lab L2 · answers.md (TH)
ชื่อ-สกุล: วสุธร อังศุภานิช
รหัสนักศึกษา: 67115618
ลิงก์ repo: https://github.com/chinoposd/lab02_grade
Q1 · ลำดับเงื่อนไข
ใน gradeFor() ต้องเรียงเงื่อนไขจากเกรด A ลงมา เพราะเมื่อ if เป็นจริง คำสั่ง return จะจบการทำงานทันที ถ้านำ if (score >= 50) return 'D'; ขึ้นมาก่อนเงื่อนไขเกรดอื่น gradeFor(85) จะคืน D แทน A ส่วนคะแนน 101 ต้อง throw RangeError เพราะเป็นคะแนนที่อยู่นอกช่วง 0–100 ไม่ใช่คะแนนสอบตก
Q2 · null safety
nickname เป็น String? เพราะอาจไม่มีชื่อเล่นและเป็น null ได้ แต่ name เป็น String เพราะต้องมีชื่อเสมอ ใน getter displayName คำสั่ง nickname ?? name จะใช้ชื่อเล่นหากไม่เป็น null มิฉะนั้นจะใช้ชื่อจริง
- Nok Srisuk: แสดง Nok Srisuk
- Somchai Jaidee: แสดง Chai
- Supitcha Wongsawat-Rattanaporn Na Ayutthaya: แสดงชื่อจริงทั้งหมด
Q3 · Layout
เมื่อลบ Expanded รอบ Column ของชื่อและคะแนนใน ResultCard พบแถบเหลืองดำด้านขวาของการ์ดใบที่ 3 โดยบนหน้าจอแสดงข้อความ RIGHT OVERFLOWED BY 25 PIXELS เนื่องจากชื่อยาวไม่ได้รับการจำกัดความกว้างที่เหลือใน Row เมื่อใส่ Expanded กลับ ข้อความจึงขึ้นบรรทัดใหม่ได้และไม่ล้นจอ

LayoutBuilder ใช้ box.maxWidth เปรียบเทียบกับ breakpoint ที่กำหนดไว้เป็น 600 logical pixels ถ้ามากกว่า 600 ใช้ Row ถ้าไม่เกิน 600 ใช้ Column วิธีนี้ปรับตามพื้นที่จริงที่ Widget ได้รับ จึงยืดหยุ่นกว่าการกำหนดความกว้างของการ์ดตายตัว
ตารางทดสอบ
ประเภท	input หรือการกระทำ	ผลที่คาดหวัง	ผลจริง
Normal	score ของ Nok = 85 (ค่าเดิม)	วงกลมแสดง A	A, Average: 71.3 · B
Boundary	แก้เป็น 80 แล้ว Hot Reload	A	A, Average: 69.7 · C+
Boundary	แก้เป็น 79.9 แล้ว Hot Reload	B+	B+, Average: 69.6 · C+
Boundary	แก้เป็น 49.9 แล้ว Hot Reload	F	F, Average: 59.6 · D+
Failure	แก้เป็น 101 แล้ว Hot Reload	จอแดง RangeError	การ์ดของ Nok แสดงจอแดง RangeError (score): Invalid value: Not in inclusive range 0..100: 101.0
Layout	หมุนจอเป็นแนวนอน	การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ	การ์ด 3 ใบในแถวเดียว ชื่อขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ
Automated	flutter test	All tests passed!	00:01 +12: All tests passed!


การใช้ AI
ใช้ ChatGPT ช่วยแนะนำขั้นตอนการทำ Lab L2 และตัวอย่างโค้ด Dart/Flutter ช่วยแก้ปัญหา Gradle แนะนำการทดสอบ อธิบาย gradeFor(), Student, average(), null safety, Expanded และ LayoutBuilder รวมถึงช่วยตรวจสอบภาพหน้าจอ ผลทดสอบ 