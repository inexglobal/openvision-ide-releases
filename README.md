# OpenVision IDE

IDE สำหรับกล้อง OpenMV เฟิร์มแวร์ 4.x เป็นโปรแกรมแยก ไม่ต้องมี VS Code ใช้ได้บน Windows (x64), macOS (ชิป Apple) และ Linux (x64)
ไม่ใช่ผลิตภัณฑ์ทางการของ OpenMV

![หน้าจอ OpenVision IDE](openvision-ide.png)

ภาพนี้ถ่ายจากบอร์ดจำลอง ในธีมมืด

**[อ่านคู่มือการใช้งาน (User Manual)](MANUAL.md)**

## Features

- **เขียนและรันโค้ด** รัน หยุด และบันทึกลงบอร์ดเป็น `main.py` จากแถบด้านบน โปรแกรมถามก่อนเขียนทับทุกครั้ง
- **ดูภาพสดจากกล้อง** บันทึกภาพ และดู Histogram แบบ RGB, GRAY, LAB, YUV และ HSV
- **ตั้งค่ากล้อง** ตั้งช่วงสีด้วยการลากเมาส์บนภาพ และปรับแสงกับภาพ ค่าเก็บใน `config.txt` บนบอร์ด
- **จัดการไฟล์บนบอร์ด** เปิด แก้ คัดลอก และลบไฟล์
- **Output / REPL** ดูข้อความจากบอร์ด และพิมพ์คำสั่ง MicroPython ในแผงเดียวกัน
- **ตัวอย่าง** พร้อมคำอธิบายภาษาไทยและอังกฤษ อัปเดตจาก GitHub ได้
- เมนู ปุ่ม และข้อความของกล้องใช้ได้ทั้งภาษาไทยและอังกฤษ มีธีมสว่างและมืด

## Tested Hardware

OpenMV Cam H7 Plus (`OPENMV4P-STM32H743`) เฟิร์มแวร์ 4.5.9 บน Windows ทดสอบการเชื่อมต่อและภาพสดแล้ว
ฟังก์ชันอื่น รวมถึง macOS และ Linux ทดสอบกับบอร์ดจำลองเท่านั้น

## Download

ดูที่หน้า [Releases](https://github.com/inexglobal/openvision-ide-releases/releases) ถ้ายังไม่มีไฟล์ แปลว่ายังไม่ได้เปิดให้ดาวน์โหลด

| ระบบ | วิธีเปิด |
| --- | --- |
| Windows | แตกไฟล์ zip แล้วเปิด `OpenVision IDE.exe` |
| macOS | แตกไฟล์ zip แล้วเปิด `OpenVision IDE.app` โปรแกรมยังไม่มีลายเซ็นนักพัฒนา ครั้งแรกต้องอนุญาตใน System Settings > Privacy & Security |
| Linux | แตกไฟล์ tar.gz แล้วรัน `./openvision-ide` ต้องมี `libsecret-1-0` และผู้ใช้ต้องมีสิทธิ์ใช้พอร์ตอนุกรม (เช่น อยู่ในกลุ่ม `dialout`) |

### Cannot Save to Documents

ถ้า Windows เปิด **Controlled folder access** ไว้ โปรแกรมใหม่จะเขียนไฟล์ใน Documents ไม่ได้ และแจ้งว่า `no such file or directory`
ให้อนุญาตโปรแกรมนี้: Windows Security > Virus & threat protection > Ransomware protection >
Allow an app through Controlled folder access > Add an allowed app แล้วเลือกไฟล์ `.exe` ด้านบน
หรือเก็บงานไว้นอก Documents, Pictures และ Desktop

## Quick Start

1. เสียบบอร์ด แล้วกด **เชื่อมต่อ** ในแผง **Device Camera** ด้านขวา
2. เลือกโปรเจกต์จากแผง **โฟลเดอร์งาน** (ไอคอนโฟลเดอร์ด้านซ้าย) หรือเปิดไฟล์ `.py` หรือเลือกจากแผง **ตัวอย่าง** แล้วกด **รัน** ในแถบด้านบน (`Ctrl+Alt+R`) หยุดด้วยปุ่มข้างกัน (`Ctrl+Alt+S`)
3. `print()` แสดงในแผง **Output / REPL** ด้านล่าง ภาพสดอยู่ในแผง **Device Camera** ด้านขวา
4. ตั้งสีแต่ละ ID และแสงในแท็บ **ตั้งค่ากล้อง** ของแผงเดียวกัน (เก็บใน `config.txt`)

รายละเอียดทุกส่วนอยู่ใน [คู่มือการใช้งาน](MANUAL.md)

## Report a Bug

- [GitHub Issues](https://github.com/inexglobal/openvision-ide-releases/issues) ทุกคนอ่านได้ อย่าใส่ข้อมูลส่วนตัว
- [Facebook INEX](https://m.me/innovativeexperiment)
- อีเมล tech@inex.co.th

บอกเวอร์ชันโปรแกรม (Help > About) ระบบปฏิบัติการ รุ่นบอร์ด และขั้นตอนที่ทำให้เกิดปัญหา

## License

สร้างด้วย [Eclipse Theia](https://github.com/eclipse-theia/theia) ภายใต้ EPL-2.0 รายการซอฟต์แวร์ของผู้อื่นและไลเซนส์อยู่ในไฟล์ `THIRD-PARTY-NOTICES.txt` ที่มากับโปรแกรม
