# Naming Convention ข้อปฏิบัติการตั้งชื่อ
เป็นเรื่องของการตั้งชื่อว่า เมื่อไรที่ควรจะใช้ตัวอักษรใหญ่ หรือ เล็ก
มีอยู่ 2 ประเภทใหญ่ๆ ที่เห็นกันทั่วไปคือ

## 1. CamelCase 
### แบ่งออกเป็น 2 อย่างคือ UpperCamelCase และ lowerCamelCase 
   - UpperCamelCase 
      - นำคำต่าง ๆ ในชื่อที่จะตั้งมาติดกันโดยตัวอักษรแรกของคำเป็นตัวใหญ่ 
### ตัวอย่าง
   `#UpperCamelCase
     class HelloWorldJava`
   - LowerCamelCase
      - ก็จะคล้าย ๆ กับ UpperCamelCase แต่ตัวอักษรแรกจะเป็นตัวเล็ก
### ตัวอย่าง
   `#LowerCamelCase
     class helloWorldJava`
## 2. snake_case
การแทนการเว้นวรรคด้วยเครื่องหมาย Underscore (_) โดยสามารถใช้ร่วมกับการเขียนรูปแบบอื่น ๆ ได้ เช่น `HELLO_WORLD` หรือ `Hello_World`
### ตัวอย่าง
   `#snake_case
     class hello_world_java`
***
## [มาตรฐานการตั้งชื่อของ Microsoft](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)
- มีจุดที่เหมือนกันของ UpperCamelCase และ lowerCamelCase คือ
  - ไม่มีเครื่องหมาย ขีดล่าง (_) ระหว่างคำ
  - ถ้าเป็น Public Member, Type และ Namespace ให้ใช้ UpperCamelCase
  - Parameter ให้ใช้ lowerCamelCase
- กฏการเลือกคำที่จะใช้ตั้งชื่อ
  - อ่านเข้าใจง่าย เช่น LoadDataByXml แทน LoadCommand2
  - ไม่มี Prefix เป็น Type เช่น rowIndex แทน intRowIndex
  - ไม่ใช้คำย่อ เช่น SaveCommand แทน SaveCmd
- การตั้งชื่อ Assembly และ Namespace
  1. <ชื่อบริษัท>.<ชื่อสินค้า/โครงการ>.<ส่วนประกอบหลัก>[.<ส่วนประกอบย่อย>]
  เช่น Microsoft.WindowsMobile.DirectX
- การตั้งชื่อ Class, Struct
  - เป็นคำนาม เช่น ExcelLoader แทน ClassLoadExcel

  - ไม่มี Prefix เช่น ConfigurationManager แทน Cls_Config หรือ CConfig

  - มี Suffix ตาม Class ต่อไปนี้ Attribute, EventArgs, Exception, Dictionary, Stream, Collection, และ Permission เช่น InvalidOperationException
- การตั้งชื่อ Interface
  - เป็นคำนาม หรือ คุณศัพท์ เช่น IEnumerable

  - มี Prefix เป็นตัว I ใหญ่
- การตั้งชื่อ Delegate

  - Delegate ที่ใช้งานกับ Event ชื่อจะตรงกัน แต่ Suffix ด้วยคำว่า EventHandler เช่น MouseClickEventHandler

  - นอกนั้นอาจเป็นคำนาม หรือกริยา ลงท้ายด้วยคำว่า Callback
- การตั้งชื่อ Enum

  - เป็นคำนาม, หากเป็น Flag ให้เป็นคำนามพหูพจน์

  - ไม่มี Suffix เช่น Enum หรือ Flag
- การตั้งชื่อ Generic Type Parameter

  - ใช้ตัวอักษร T หรือขึ้นต้นด้วย T เช่น TName, TValue

  - หากมี Generice Type Contraint ให้ตั้งชื่อตาม Contraint เช่น ถ้า Generic Type เป็น Stream ก็ใช้ TStream
การตั้งชื่อ Method

  - ให้ใช้ Verb เช่น CreateDocument
- การตั้งชื่อ Property, Field, Parameter

  - เป็นคำนาม หรือ คุณศัพท์ ชื่ออาจจะตรงกับ Type ไปเลยก็ได้ เช่น CacheLevel

  - ถ้า Return Type เป็น Boolean ให้ Prefix ด้วยคำว่า Is, Are, Has, Can เช่น IsReadOnly

  - Parameter ต้องเป็น lowerCamelCase เสมอ
- การตั้งชื่อ Event

  - เป็นคำกริยา ถ้าก่อน Method ทำงานเป็นกริยา -ing ถ้าหลัง Method ทำงานแล้วเป็นกริยา -ed เช่น Loading, Loaded
- การตั้งชื่อ Private Member

  - ใช้ Camel Case เสมอ
 
  - ถ้าเป็น Private Field จะมี Prefix เป็นขีดล่าง (_) เช่น _isReadOnly
(คนที่ใช้ C# บางคนไม่ชอบข้อนี้ แต่ใน VB ไม่สามารถตั้งชื่อเดียวกันได้
แม้จะใช้คนละ Case เช่น isReadOnly กับ IsReadOnly
ผมจึงคิดว่า ควรมีขีดล่าง เพื่อเป็นมาตรฐานเดียวกัน)