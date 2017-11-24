- Rigidbody
ตัวควบคุมตำแหน่งของวัตุผ่านทางระบบจำลองฟิสิกส์

การเพิ่ม Rigibody component ให้กับวัตถุจะทำให้เคลื่อนไหวภายใต้การการทำงานของ unity's physics engine.
Rigibody object จะถูกดึงลงด้วยแรงโน้มถ่วงและสามารภตอบโต้กับการชนกันของวัตถที่เข้ามาชนได้ ถ้า object นั้นมี Collider component อยู่

Rigibody นั้นมีสคริป API ที่ทำให้สามารถใช้งานและควบคุมวัตถุในทางกายภาพจริง
ยกตัวอย่าง พฤติกรรมของรถสามารถระบุใช้ได้ในแง่ของกำลังที่ใช้โดยล้อ เมื่อได้รับข้อมูลนี้ physics engine สามารถรองรับการเคลื่อนไหวของรถยนต์ ดังนั้นรถจึงเร่งให้สมจริงได้และตอบสนองต่อการชนได้อย่างถูกต้อง

ในสคริป FixedUPdate คือเป็นทีี่ๆแนะนำในการเพิ่มแรงหรือเปลี่ยนการตั้งค่า rigidbody (ในทางตรงกันข้าม Update ใช้สำหรับอัพเดตเฟรมอื่น ๆ ส่วนใหญ่)
The reason for this is that physics updates are carried out in measured time steps that don't coincide with the frame update. FixedUpdate is called immediately before each physics update and so any changes made there will be processed directly.

ปัญหาที่พบบ่อยเกี่ยวกับ ridgibody กับฟิสิกส์ในเกมนั้นคือ "การเคลื่อนไหวที่ช้า" เนื่องจากขนาดของโมเดลที่ใช้
การตั้งค่าเริ่มต้นของแรงโน้มถ่วงที่กำหนด หนึ่งหน่วย เป็นระยะทาง หนึ่งเมตร กับเกมที่ไม่ใช้ฟิสิกส์ ขนาดของโมเดล 100 units นั้นมีผลไม่ค่อยแตกต่างมาก
แต่เมื่อใช้ฟิสิกส์ จะถือว่าเป็นวัตถุที่มีขนาดใหญ่มาก หากโมเดลที่ใช้นั้นมีขนาดใหญ่ ควรจะทำให้วัตถุมีขนาดเล็กลง ดูเหมือนว่าจะลดลงอย่างช้าๆ - physics engine คิดว่าวัตถุขนาดใหญ่มากจะตกลงไปในระยะทางที่ใหญ่มาก 
>  If a large scale is used for objects that are supposed to be small, they will appear to fall very slowly - the physics engine thinks they are very large objects falling over very large distances. 

ด้วยเหตุนี้ เพื่อความถูกต้อง วัตถุควรมีขนาดให้เล็กกว่าขนาดจริง (ตัวอย่างเช่น รถควรมีขนาดประมาณ 4 units เท่ากับ 4 เมตร)
 

- Rigidbody.velocity
เวกเตอร์ความเร็วของ Rigibody
ในกรณีส่วนใหญ่คุณไม่ควรจะไปเปลี่ยนค่า velocity โดยตรงเพราะอาจทำให้เกิด behaviour ความไม่สมจริง
ตามตัวอย่างทั่วไปที่คุณจะเปลี่ยน velocity คือเมื่อกระโดดเพราะสิ่งที่คุณต้องการให้มีการเปลี่ยนแปลงความเร็วในทันที