## Class names และ Method
ควรเป็น **PascalCase** (อีกชื่อหนึ่งคือ **UpperCamelCase**)
ตัวอักษรตัวแรกเป็นตัวพิมพ์ใหญ่
- ตัวอย่าง
  - `class ThisIsAnExample`
  - `class HelloWorld`
  - `void ClickAndEnter`
## Variable names และ Function parameters 
ควรเป็น **LowerCamelCase**
ตัวอักษรแรกจะเป็นตัวเล็ก
- ตัวอย่าง
  - `GameObject testGameObject`
  - `public int numberEnemy`
  - `void TestScene(String sceneName)`
## การตั้งชื่อไฟล์ใน Unity (Naming conventions)
1. ใช้หลักการตั้งชื่อ Pascal case ***ไม่ควรใช้ spacebar( ), underscores(_), hyphens(-)
  - `ComplicatedVerySpecificObject`
2. ตั้งชื่อเพื่อแยกหมวดหมู่เพื่อให้ง่ายต่อการค้นหาและใช้งาน
  - การตั้งชื่อ prefeb `pref_`
  - การตั้งชื่อ scene `scn_` 
3. การตั้งชื่อลำดับควรเริ่มต้นจาก 0 ไม่ใช่ 1
  - `PathNode0, PathNode1`
4. ตั้งชื่อคำเฉพาะเจาะจงไว้ทางซ้ายสุด
  - `DarkVampire` ไม่ใช้ `VampireDark`
  - `PauseButton` ไม่ใช้ `ButtonPaused`
  - `Rock_Small, Rock_Large` ควรเป็น `SmallRock, LargeRock`
5. ไม่ควรตั้งชื่อ object กับสิ่งที่ไม่ได้ทำให้เกิดลำดับการใช้งาน
  - `Bird0, Bird1, Bird2`ควรเป็น `Flamingo, Eagle, Swallow`
6. ไม่ควรใช้อักษรย่อ
  -  `DVamp@W` ควรเป็น `DarkVampire@Walk`
7. ควรใช้การตั้งชื่อตามการที่ออกแบบมา 
  - หากออกแบบไว้ว่า `Die` ควรใช้คำว่า `Die` ตามการออกแบบ `DarkVampire@Die` ไม่ควรใช้ `DarkVampire@Death`
8. คำนำหน้าวัตถชั่วคราวควรใช้ double underscore
  - เช่น `_Player_BackUp`
## การตั้งชื่อ Object สิ่งเดียวกันโดยกำหนดลักษณะที่แตกต่างกัน
ใช้ underscores(_) ระหว่าง ชื่อหลัก และ คำอธิบายเฉพาะ
- GUI buttons states
  - `EnterButton_Active, EnterButton_Inactive`
- Textures 
  - `DarkVampire_Diffuse, DarkVampire_Normalmap`
- Skybox 
  - `JungleSky_Top, JungleSky_North`
- LOD Groups 
  - `DarkVampire_LOD0, DarkVampire_LOD1`