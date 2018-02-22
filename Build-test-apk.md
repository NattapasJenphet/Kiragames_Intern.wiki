car_006 >> https://www.dropbox.com/s/1r1425mngwasttq/car_alpha006.apk?dl=0
- เพิ่มสคริป spawnBlocker เพื่อ genarate ตัวรถสิ่งกีดขวาง
  - โดยมี action การเลี้ยวซ้าย - ขวา
- เพิ่มสคริป AutoMove เพื่อควบคถมการทำงานของรถสิ่งกีดขวางตามเงื่อนไขต่างๆ ที่เกิดขึ้น
  - มี Raycast ที่เช็คเมื่อชนกับ player 
- ปรับ prefabs รถ
  - ปรับ box coliider
  - ปรับ rigibody
- sound 
  - เพิ่มเสียงขณะชน

car_005 >> https://www.dropbox.com/s/7w15j5llfujbdmi/car_alpha005.apk?dl=0
- ปรับการ control ของสคริป AccelrometerInput.cs
  - การเร่ง
  - การเบรค
  - การเลี้ยว
  - Animation
- ปิดการทำงานของสคริป SpawnBlock.cs (เพื่อทดสอบการ control ของรถได้ง่ายขึ้น)

เกม TicTacToe >> https://www.dropbox.com/s/08utzlt2f86i75f/tictactoe_alpha_01.apk?dl=0

car_004 >> https://www.dropbox.com/s/ito49l9yw3f0pze/car_alpha004.apk?dl=0
- เปลี่ยน shader ของโมเดล
- ปรับสูตรการเคลื่อนที่
- เพื่มรถสิ่งกีเขวาง
- เมื่อชนแล้วทำให้เกิด gameover แล้วย้อนกลับไปหน้า menu

car Main menu >> https://www.dropbox.com/s/1b46naqywyuo6i1/car_main_menu.apk?dl=0
- จัดวาง Layout Main Menu
- animation ในหน้า main menu 
- เมื่อกด tap ให้ reload scene 

car_003 >> https://www.dropbox.com/s/covntadf98lcc7g/car_alpha003.apk?dl=0
- ปรับสูตรการเคลื่อนที่ , การเบรค โดยใช้การทำงานของ wheelCollider เป็นหลัก
- เพิ่มฟังก์ชั่นการแสดงเกียร์ปัจจุบันของรถ
- เพิ่มฟังก์ชั่นเสียงของตัวเครื่องยนต์และการเบรค

car_002 >> https://www.dropbox.com/s/ibg6q9s7a3l34fg/car_alpha002.apk?dl=0
- ปรับสูตรการเร่งความเร็ว, การเลี้ยว และ การเบรคของรถ
  เปลี่ยนจากการใช้ translate มาใช้ rigibody().AddRelativeForce

car_001 >> https://www.dropbox.com/s/sr0b2m6k5ym35uq/car_alpha001.apk?dl=0
- ปรับจูนค่าการเร่ง และ การเบรคให้มีความแตกต่างกันมาขึ้น
- เพิ่มอัลกอรึทึมการเลี้ยวด้วย accelerometer
