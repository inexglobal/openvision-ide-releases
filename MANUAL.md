# OpenVision IDE User Manual

คู่มือนี้อ้างอิง OpenVision IDE 0.1.0 ชื่อปุ่มเขียนตามภาษาไทยในโปรแกรม และมีชื่อภาษาอังกฤษในวงเล็บ
ภาพทั้งหมดถ่ายจากบอร์ดจำลอง พอร์ตในภาพจึงชื่อ `SIM1` บอร์ดจริงบน Windows จะเป็นชื่อแบบ `COM5`
ภาพใช้ธีมมืด เลือกได้ในหน้า [Preferences](#preferences)

โค้ดตัวอย่างและลิงก์อ้างอิงใช้ [เอกสาร OpenMV v4.5.9](https://docs.openmv.io/v4.5.9/) (MicroPython v1.23)

> ทดสอบกับบอร์ดจริงแล้วเฉพาะการเชื่อมต่อและภาพสด (OpenMV Cam H7 Plus เฟิร์มแวร์ 4.5.9 บน Windows)
> ส่วนอื่นทดสอบกับบอร์ดจำลอง ควรสำรองไฟล์สำคัญบนบอร์ดไว้ก่อน

## Contents

1. [Quick Start](#quick-start)
2. [Screen Layout](#screen-layout)
3. [Connecting the Board](#connecting-the-board)
4. [Running a Program](#running-a-program)
5. [Saving to the Board](#saving-to-the-board)
6. [Projects and Examples](#projects-and-examples)
7. [Live Image and Histogram](#live-image-and-histogram)
8. [Camera Settings](#camera-settings)
9. [Device Files](#device-files)
10. [Output and REPL](#output-and-repl)
11. [Preferences](#preferences)
12. [Keyboard Shortcuts](#keyboard-shortcuts)
13. [Troubleshooting](#troubleshooting)
14. [OpenMV v4.5.9 Reference](#openmv-v459-reference)
15. [Report a Bug](#report-a-bug)

## Quick Start

1. เสียบบอร์ดเข้ากับคอมพิวเตอร์ด้วยสาย USB ที่ส่งข้อมูลได้
2. กด **เชื่อมต่อ** (Connect) ในแผง **Device Camera** ด้านขวา
3. กดไอคอนหนังสือทางซ้าย เปิด **กล้อง** (Camera) แล้วคลิก `camera_test.py`
4. กดปุ่ม **รัน** (Run) ที่แถบด้านบน ภาพจะขึ้นทางขวา และค่า FPS จะขึ้นด้านล่าง
5. กดปุ่ม **หยุด** (Stop) เมื่อใช้เสร็จ

การรันแบบนี้ไม่เปลี่ยน `main.py` บนบอร์ด

## Screen Layout

![หน้าจอหลัก](openvision-ide.png)

| ส่วน | ใช้ทำอะไร |
| --- | --- |
| แถบด้านบน | รัน หยุด บันทึกลงบอร์ด และเลือกพอร์ต |
| แถบซ้าย | โฟลเดอร์งาน ตัวอย่าง และค้นหา |
| ตรงกลาง | เขียนโค้ด |
| แถบขวา | Device Camera (ภาพและตั้งค่ากล้อง), Device Files (ไฟล์บนบอร์ด) และปุ่ม Device Terminal |
| ด้านล่าง | Output / REPL ข้อความจากบอร์ด และช่องพิมพ์คำสั่ง |

ลากขอบของแผงเพื่อย่อหรือขยาย โปรแกรมจำขนาดไว้ใช้ครั้งต่อไป วางเมาส์บนไอคอนเพื่อดูชื่อ

## Connecting the Board

![แถบด้านบน](images/toolbar.png)

- กด **เชื่อมต่อ** (Connect) ในแผง Device Camera หรือเมนู **Tools**
- ช่องพอร์ตในแถบด้านบนตั้งเป็น **อัตโนมัติ** (Auto) ได้ โปรแกรมจะหาบอร์ดให้ ถ้าเสียบหลายบอร์ด ให้เลือกพอร์ตเอง
- เมื่อเชื่อมต่อแล้ว แผง Device Camera จะแสดงพอร์ต เวอร์ชันเฟิร์มแวร์ และรุ่นบอร์ด
- เมนู **Tools > ข้อมูลบอร์ด** (Get Board Info) แสดงข้อมูลเดียวกัน

พอร์ตใช้ได้ทีละโปรแกรม ให้ตัดการเชื่อมต่อใน OpenMV IDE หรือ VS Code ก่อน

## Running a Program

1. เปิดไฟล์ `.py` หรือกด `Ctrl+N` เพื่อสร้างไฟล์ใหม่
2. กดปุ่มสามเหลี่ยม **รัน** (Run) หรือ `Ctrl+Alt+R` ถ้ายังไม่ได้เชื่อมต่อ โปรแกรมจะเชื่อมต่อให้
3. กดปุ่มสี่เหลี่ยม **หยุด** (Stop) หรือ `Ctrl+Alt+S`

ลองโปรแกรม [Hello World](https://github.com/openmv/openmv/blob/v4.5.9/scripts/examples/00-HelloWorld/helloworld.py) ของ OpenMV v4.5.9

```python
import sensor
import time

sensor.reset()  # เริ่มต้นกล้อง
sensor.set_pixformat(sensor.RGB565)  # ภาพสี (หรือ GRAYSCALE)
sensor.set_framesize(sensor.QVGA)  # ขนาด 320x240
sensor.skip_frames(time=2000)  # รอให้ภาพนิ่ง
clock = time.clock()  # ใช้วัด FPS

while True:
    clock.tick()
    img = sensor.snapshot()  # ถ่ายภาพ
    print(clock.fps())
```

- โปรแกรมทำงานจากหน่วยความจำของบอร์ด เมื่อรีเซ็ตหรือปิดเครื่องแล้วจะไม่เหลืออยู่
- รันโค้ดที่ยังไม่ได้บันทึกได้
- ถ้าโค้ด `import` ไฟล์ที่อยู่ในโฟลเดอร์เดียวกัน และไฟล์นั้นยังไม่มีหรือไม่ตรงกับบนบอร์ด โปรแกรมจะถามก่อนคัดลอกลงบอร์ด

## Saving to the Board

ใช้เมื่อต้องการให้บอร์ดทำงานเองโดยไม่ต่อคอมพิวเตอร์

1. เปิดโปรแกรมหลักไว้ตรงกลาง
2. กดปุ่มลูกศรลงที่แถบด้านบน หรือเมนู **Sketch > บันทึกลงบอร์ดเป็น main.py...** (Save to Board as main.py...)
3. อ่านหน้าต่างยืนยัน ถ้าบอร์ดมี `main.py` อยู่แล้ว เลือกได้ว่า **สำรองแล้วเขียนทับ** (Back up, then overwrite) หรือ **เขียนทับ** (Overwrite)
4. กด **รีเซ็ตบอร์ด** (Reset board) เพื่อเริ่มโปรแกรมใหม่

ลองกับโปรแกรม [Blinky](https://github.com/openmv/openmv/blob/v4.5.9/scripts/examples/00-HelloWorld/blinky.py) ของ OpenMV v4.5.9 ไฟสีน้ำเงินจะกะพริบเองทุกครั้งที่เปิดบอร์ด

```python
import time
from machine import LED

led = LED("LED_BLUE")

while True:
    led.on()
    time.sleep_ms(500)
    led.off()
    time.sleep_ms(500)
```

ไลบรารีในโฟลเดอร์เดียวกันที่โปรแกรมเรียกใช้จะถูกคัดลอกไปด้วย รายชื่อไฟล์อยู่ในหน้าต่างยืนยัน

ถ้าต้องการดูโปรแกรมที่อยู่บนบอร์ด ใช้ **Tools > เปิด main.py จากบอร์ด (สำเนา)** (Open the Board's main.py) การแก้สำเนาไม่เปลี่ยนไฟล์บนบอร์ด

## Projects and Examples

![แผงตัวอย่าง](images/examples.png)

**Projects** (ไอคอนโฟลเดอร์) แสดงโฟลเดอร์ที่มีไฟล์ `.py` ในโฟลเดอร์หลัก ซึ่งเริ่มต้นที่ Documents

- งานที่มีไฟล์เดียว คลิกแล้วเปิดทันที ถ้ามีหลายไฟล์ให้กดลูกศรเพื่อกางออก
- เปลี่ยนโฟลเดอร์หลักได้จากปุ่มที่หัวแผง หรือในหน้า [Preferences](#preferences)

**Examples** (ไอคอนหนังสือ) มีตัวอย่าง 5 หมวด คลิกแล้วเปิดเป็นไฟล์ใหม่ ตัวอย่างต้นฉบับจึงไม่ถูกแก้

| หมวด | ตัวอย่าง |
| --- | --- |
| พื้นฐาน (Basic) | พิมพ์ข้อความ ไฟ LED กะพริบ จับเวลาโดยไม่หยุดโปรแกรม |
| กล้อง (Camera) | ดูภาพและ FPS วาดบนภาพ ล็อกแสง |
| ตรวจจับภาพ (Vision) | สี เส้น วงกลม สี่เหลี่ยม ขอบภาพ การเคลื่อนไหว QR code บาร์โค้ด AprilTag |
| AI | ตรวจจับใบหน้า |
| ฮาร์ดแวร์ (Hardware) | ADC, I2C, เซอร์โว, UART |

ปุ่มรูปเมฆที่หัวแผงดึงตัวอย่างชุดล่าสุดจาก GitHub ต้องต่ออินเทอร์เน็ต ตัวอย่างบางไฟล์ใช้ได้เฉพาะบอร์ดที่มีฮาร์ดแวร์รองรับ

**Search** (ไอคอนแว่นขยาย) ค้นหาข้อความในโฟลเดอร์ที่เปิดอยู่ ให้เปิดโฟลเดอร์ก่อนด้วย **File > เปิดโฟลเดอร์...** (Open Folder...)

## Live Image and Histogram

<img src="images/histogram.png" alt="ภาพสดและ Histogram" width="420">

- ดูภาพโดยไม่ต้องเขียนโค้ด: กด **เปิดภาพสด** (Live image) ปุ่มนี้หยุดโปรแกรมที่รันอยู่
- ดูภาพจากโปรแกรมของคุณ: รันโค้ดที่เรียก `sensor.snapshot()`
- ใต้ภาพแสดงขนาดภาพ FPS และขนาดไฟล์
- **บันทึกภาพ** (Save image) เก็บภาพล่าสุดเป็นไฟล์ JPEG
- **Histogram** กดหัวข้อเพื่อเปิดหรือปิด เลือกโหมดสีได้ RGB, GRAY, LAB, YUV และ HSV

Histogram คำนวณบนคอมพิวเตอร์จากภาพ JPEG ที่กล้องส่งมา ค่าจึงอาจต่างจากที่คำนวณบนบอร์ดเล็กน้อย
FPS ใต้ภาพคือจำนวนภาพที่ส่งมาถึงคอมพิวเตอร์ อาจต่างจากค่าที่โปรแกรมบนบอร์ดพิมพ์ออกมา

## Camera Settings

แท็บ **ตั้งค่ากล้อง** (Camera settings) ใช้ตั้งช่วงสี แสง และภาพ แล้วเก็บไว้ในไฟล์ `config.txt` บนบอร์ด

> โปรแกรมบนบอร์ดต้องอ่าน `config.txt` เอง ค่าในไฟล์จึงจะมีผล โค้ดที่เขียนค่าไว้ตายตัวจะไม่เปลี่ยนตาม

1. กด **เปิดภาพสด** (Live image)
2. กด **อ่านจากกล้อง** (Read from camera) เพื่อเริ่มจากค่าเดิมบนบอร์ด
3. ตั้งแสงก่อน แล้วจึงตั้งสี เพราะค่าสีเปลี่ยนตามแสง
4. กด **บันทึกลงกล้อง** (Save to camera) บอร์ดจะรีสตาร์ตเอง

### Light and Image

<img src="images/camera-light.png" alt="ตั้งค่าแสง" width="620">

- **Exposure**, **Gain** และ **White balance** ปรับเองหรือเลือก **อัตโนมัติ** (Auto)
- เมื่อภาพดูดีแล้ว กด **ล็อกค่าแสงตอนนี้** (Lock the current light) เพื่อไม่ให้แสงเปลี่ยนระหว่างทำงาน
- ด้านล่างปรับความสว่าง คอนทราสต์ ความสดของสี และกลับภาพเมื่อติดกล้องกลับหัวได้

### Colors

<img src="images/camera-colors.png" alt="ตั้งช่วงสี" width="620">

1. เลือก ID ที่ต้องการในตาราง ตั้งได้สูงสุด 7 สี กด **เพิ่มสี** (Add color) เพื่อเพิ่ม
2. ลากเมาส์ครอบวัตถุบนภาพ โปรแกรมจะตั้งช่วงสีให้
3. กด Shift ค้างแล้วลากอีกบริเวณ เพื่อรวมสีบริเวณนั้นเข้าไปด้วย
4. ปรับละเอียดด้วยแถบเลื่อน L, A และ B ช่อง **ตรง** (Match) บอกว่าตรงกับสีนี้กี่เปอร์เซ็นต์ของภาพ

กรอบของ ID 1 แสดงเฉพาะวัตถุที่ค่อนข้างกลม ถ้าวัตถุเป็นรูปอื่น ให้ใช้ ID 2 ขึ้นไป

นำค่าไปใช้ในโค้ดของคุณโดยตรงก็ได้ ใส่ในตัวแปร `threshold` เรียงเป็น L min, L max, A min, A max, B min, B max
ตัวอย่างนี้ย่อจาก [Single Color RGB565 Blob Tracking](https://github.com/openmv/openmv/blob/v4.5.9/scripts/examples/02-Image-Processing/02-Color-Tracking/single_color_rgb565_blob_tracking.py) ของ OpenMV v4.5.9

```python
import sensor
import time

# L min, L max, A min, A max, B min, B max
threshold = (30, 100, 15, 127, 15, 127)  # สีแดงทั่วไป

sensor.reset()
sensor.set_pixformat(sensor.RGB565)
sensor.set_framesize(sensor.QVGA)
sensor.skip_frames(time=2000)
sensor.set_auto_gain(False)  # ต้องปิดเมื่อตรวจจับสี
sensor.set_auto_whitebal(False)  # ต้องปิดเมื่อตรวจจับสี
clock = time.clock()

while True:
    clock.tick()
    img = sensor.snapshot()
    for blob in img.find_blobs([threshold], pixels_threshold=200, area_threshold=200, merge=True):
        img.draw_rectangle(blob.rect())
        img.draw_cross(blob.cx(), blob.cy())
    print(clock.fps())
```

ดูตัวเลือกทั้งหมดของ [`find_blobs()`](https://docs.openmv.io/v4.5.9/library/omv.image.html#image.Image.find_blobs)

## Device Files

<img src="images/device-files.png" alt="ไฟล์บนบอร์ด" width="420">

ไอคอนที่สองบนแถบขวาแสดงไฟล์ในไดรฟ์ USB ของบอร์ด

| ต้องการ | ทำอย่างไร |
| --- | --- |
| เปิดและแก้ไฟล์ | คลิกไฟล์ แก้ แล้วกด `Ctrl+S` |
| เขียนไฟล์ที่เปิดอยู่ลงบอร์ด | ปุ่มลูกศรลงที่หัวแผง แล้วตั้งชื่อ เช่น `lib/motor.py` |
| คัดลอกไฟล์จากเครื่อง | ปุ่มไฟล์ที่มีเครื่องหมายบวก |
| โหลดรายการใหม่ | ปุ่มลูกศรวน |
| ลบ | ปุ่มถังขยะท้ายชื่อ |

โปรแกรมถามก่อนเขียนทับหรือลบ และหยุดโปรแกรมที่รันอยู่ก่อน **ไฟล์ที่ลบแล้วกู้คืนไม่ได้**

## Output and REPL

<img src="images/repl.png" alt="Output / REPL" width="620">

แผงด้านล่างแสดงข้อความจาก `print()` และข้อผิดพลาดของโปรแกรมบนบอร์ด

ถ้าต้องการพิมพ์คำสั่ง MicroPython โดยตรง

1. หยุดโปรแกรมที่รันอยู่
2. คลิกในแผง แล้วกด `Enter` หรือกดปุ่มเทอร์มินัลที่มุมขวาบนของแผง
3. พิมพ์หลังเครื่องหมาย `>>>` เช่น `print(6*7)` หรือ `help()`
4. กดปุ่มเทอร์มินัลอีกครั้งเพื่อออก

ลองเปิดและปิดไฟสีแดงบนบอร์ด พิมพ์ทีละบรรทัด (จาก [Quick reference](https://docs.openmv.io/v4.5.9/openmvcam/quickref.html) v4.5.9)

```python
from pyb import LED
led = LED(1)
led.on()
led.off()
```

ระหว่างอยู่ในโหมด REPL จะไม่มีภาพสด ปุ่ม **Device Terminal** ที่แถบขวาใช้แสดงและซ่อนแผงนี้

## Preferences

<img src="images/preferences.png" alt="การตั้งค่า" width="620">

เปิดจากเมนู **File > การตั้งค่า...** (Preferences...) หรือ `Ctrl+,`

- ที่เก็บโฟลเดอร์งาน และการแสดงไฟล์ในโฟลเดอร์งาน
- ขนาดตัวอักษรในโค้ด และขนาดหน้าจอ
- ธีมสี และภาษา (ไทยหรืออังกฤษ)
- บันทึกไฟล์อัตโนมัติ ไม่มีผลกับไฟล์ที่เปิดจากบอร์ด
- แนะนำคำระหว่างพิมพ์โค้ด

## Keyboard Shortcuts

ปุ่มเหล่านี้เป็นของ Windows และ Linux บน macOS ให้ใช้ `Cmd` แทน `Ctrl` ยกเว้นปุ่มที่มี `Ctrl+Alt` ซึ่งใช้ `Control+Option`

| ปุ่ม | คำสั่ง |
| --- | --- |
| `Ctrl+Alt+R` | รัน |
| `Ctrl+Alt+S` | หยุดโปรแกรมที่รันอยู่ |
| `Ctrl+Alt+I` | แสดงหรือซ่อนภาพกล้อง |
| `Ctrl+Alt+O` | แสดงหรือซ่อน Output / REPL |
| `Ctrl+N` / `Ctrl+O` | ไฟล์ใหม่ / เปิดไฟล์ |
| `Ctrl+S` / `Ctrl+Shift+S` | บันทึก / บันทึกเป็น |
| `Ctrl+W` | ปิดไฟล์ |
| `Ctrl+F` | ค้นหาในไฟล์ |
| `Ctrl+/` | ใส่หรือเอาคอมเมนต์ออก |
| `Ctrl+,` | การตั้งค่า |

## Troubleshooting

| อาการ | วิธีแก้ |
| --- | --- |
| ไม่พบพอร์ตอนุกรม | ลองสาย USB เส้นอื่นที่ส่งข้อมูลได้ และลองช่อง USB อื่น |
| พอร์ตถูกโปรแกรมอื่นใช้อยู่ | ปิด OpenMV IDE หรือตัดการเชื่อมต่อใน VS Code แล้วลองใหม่ |
| ไม่มีภาพ | กด **เปิดภาพสด** (Live image) หรือตรวจว่าโค้ดเรียก `sensor.snapshot()` และไม่ได้อยู่ในโหมด REPL |
| ภาพมืดเกือบดำ | เพิ่ม Exposure หรือกด **กลับไปใช้แสงอัตโนมัติ** (Back to automatic light) |
| ไม่พบไดรฟ์ USB ของบอร์ด | รอให้ไดรฟ์ขึ้นในคอมพิวเตอร์ แล้วกดปุ่มโหลดรายการใหม่ ถ้ายังไม่พบ ให้ถอดแล้วเสียบบอร์ดใหม่ |
| โปรแกรมหา `import` ไม่พบ | วางไฟล์ไลบรารีไว้โฟลเดอร์เดียวกับโปรแกรมหลัก แล้วรันใหม่ |
| บันทึกไฟล์ลง Documents ไม่ได้บน Windows | ดูหัวข้อ [Cannot Save to Documents](README.md#cannot-save-to-documents) |
| Linux เปิดพอร์ตไม่ได้ | ผู้ใช้ต้องมีสิทธิ์ใช้พอร์ตอนุกรม เช่น อยู่ในกลุ่ม `dialout` |

ข้อผิดพลาดของโค้ดจะแสดงในแผง Output / REPL พร้อมเลขบรรทัด

## OpenMV v4.5.9 Reference

เมนู **Help > คู่มืออ้างอิง (docs.openmv.io)** (Reference) เปิดเอกสารชุดนี้ ถ้าบอร์ดใช้เฟิร์มแวร์อื่น คำสั่งบางตัวอาจต่างไป

| เรื่อง | เอกสาร |
| --- | --- |
| เริ่มต้นและคำสั่งที่ใช้บ่อย | [Quick reference](https://docs.openmv.io/v4.5.9/openmvcam/quickref.html) |
| ตั้งค่ากล้องและถ่ายภาพ | [`sensor`](https://docs.openmv.io/v4.5.9/library/omv.sensor.html) |
| ตรวจจับและวาดบนภาพ | [`image`](https://docs.openmv.io/v4.5.9/library/omv.image.html) |
| ขาสัญญาณ, PWM, ADC, UART, I2C, SPI | [`machine`](https://docs.openmv.io/v4.5.9/library/machine.html) และ [`pyb`](https://docs.openmv.io/v4.5.9/library/pyb.html) |
| ไลบรารีทั้งหมด | [MicroPython libraries](https://docs.openmv.io/v4.5.9/library/index.html) |
| การใช้ REPL | [REPL](https://docs.openmv.io/v4.5.9/reference/repl.html) |
| ตัวอย่างทั้งหมดของ OpenMV | [scripts/examples](https://github.com/openmv/openmv/tree/v4.5.9/scripts/examples) |

โค้ดตัวอย่างที่นำมาจาก OpenMV เป็นลิขสิทธิ์ (c) 2013-2023 OpenMV LLC ภายใต้ [MIT License](https://github.com/openmv/openmv/blob/v4.5.9/LICENSE) คำอธิบายในโค้ดแปลเป็นภาษาไทย

## Report a Bug

<img src="images/report-bug.png" alt="แจ้งปัญหา" width="520">

เปิดเมนู **Help > แจ้งปัญหา** (Report Bug) แล้วเลือก Facebook, อีเมล หรือ GitHub
ช่วยบอกเวอร์ชันโปรแกรม ระบบปฏิบัติการ รุ่นบอร์ด เวอร์ชันเฟิร์มแวร์ และขั้นตอนที่ทำให้เกิดปัญหา
ข้อความใน GitHub ทุกคนอ่านได้ อย่าใส่ข้อมูลส่วนตัว
