- Rigibody
ตัวควบคุมตำแหน่งของวัตุผ่านทางระบบจำลองฟิสิกส์

การเพิ่ม Rigibody component ให้กับวัตถุจะทำให้เคลื่อนไหวภายใต้การการทำงานของ unity's physics engine.
Rigibody object จะถูกดึงลงด้วยแรงโน้มถ่วงและสามารภตอบโต้กับการชนกันของวัตถที่เข้ามาชนได้ ถ้า object นั้นมี Collider component อยู่

Rigibody นั้นมีสคริป API ที่ทำให้สามารถใช้งานและควบคุมวัตถุในทางกายภาพจริง
ยกตัวอย่าง พฤติกรรมของรถสามารถระบุใช้ได้ในแง่ของกำลังที่ใช้โดยล้อ เมื่อได้รับข้อมูลนี้ physics engine สามารถรองรับการเคลื่อนไหวของรถยนต์ ดังนั้นรถจึงเร่งให้สมจริงได้และตอบสนองต่อการชนได้อย่างถูกต้อง

In a script, the FixedUpdate function is recommended as the place to apply forces and change Rigidbody settings (as opposed to Update, which is used for most other frame update tasks). The reason for this is that physics updates are carried out in measured time steps that don't coincide with the frame update. FixedUpdate is called immediately before each physics update and so any changes made there will be processed directly.

A common problem when starting out with Rigidbodies is that the game physics appears to run in "slow motion". This is actually due to the scale used for your models. The default gravity settings assume that one world unit corresponds to one metre of distance. With non-physical games, it doesn't make much difference if your models are all 100 units long but when using physics, they will be treated as very large objects. If a large scale is used for objects that are supposed to be small, they will appear to fall very slowly - the physics engine thinks they are very large objects falling over very large distances. With this in mind, be sure to keep your objects more or less at their scale in real life (so a car should be about 4 units = 4 metres, for example).

- Rigidbody.velocity
เวกเตอร์ความเร็วของ Rigibody
ในกรณีส่วนใหญ่คุณไม่ควรจะไปเปลี่ยนค่า velocity โดยตรงเพราะอาจทำให้เกิด behaviour ความไม่สมจริง
ตามตัวอย่างทั่วไปที่คุณจะเปลี่ยน velocity คือเมื่อกระโดดเพราะสิ่งที่คุณต้องการให้มีการเปลี่ยนแปลงความเร็วในทันที