<p align="center">
  <a href="https://mraspirine.github.io/desk/"><img src="img/cover.webp" width="100%" alt="Desk: ประชุมจบ ไม่ต้องนั่งเขียนสรุป อัดประชุม Teams ถอดเสียงภาษาไทย สรุปให้ และรวมงานกับโน้ตไว้ที่เดียว"></a>
</p>

<p align="center">
  <a href="#ติดตั้ง"><b>ติดตั้ง</b></a> &nbsp;·&nbsp;
  <a href="https://mraspirine.github.io/desk/"><b>ดูทั้งหมดพร้อมวิธีลงทีละขั้น</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/mraspirine/desk/releases/latest"><b>เวอร์ชันล่าสุด</b></a>
</p>

## ติดตั้ง

เปิดแอป Terminal (กด <kbd>⌘</kbd> + <kbd>Space</kbd> แล้วพิมพ์ Terminal) วางบรรทัดนี้ แล้วกด <kbd>Return</kbd>

```bash
curl -fsSL https://mraspirine.github.io/desk/install | bash
```

รอจนขึ้นว่า "เสร็จแล้ว" แล้ว Desk จะเปิดเอง

- **Mac เตือนตอนวาง** กด Paste Anyway
- **ยังไม่มี Claude Code** ตัวติดตั้งลงให้เอง แล้วเปิดเบราว์เซอร์ให้ล็อกอินด้วยบัญชี Claude ของคุณ
- **เน็ตหลุดกลางทาง** รอสักพัก มันจะโหลดต่อเอง ถ้าหยุดไปแล้ว วางบรรทัดเดิมอีกครั้ง จะต่อจากที่ค้าง
- **มี Desk อยู่แล้ว** ไม่ต้องลงใหม่ มีเวอร์ชันใหม่เมื่อไหร่ ปุ่มอัปเดตจะขึ้นที่มุมซ้ายล่างของแอป

## Desk ทำอะไรให้

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="img/summary.webp" width="100%" alt="หน้าสรุปประชุมของ Desk">
      <p><b>สรุปมาให้หลังประชุม</b><br>ใส่ชื่อคนพูดหรือกดข้าม แล้วได้เรื่องที่คุย สิ่งที่ตกลง งานของแต่ละคน และเรื่องที่ยังค้าง</p>
    </td>
    <td width="50%" valign="top">
      <img src="img/transcript.webp" width="100%" alt="บทถอดความพร้อมชื่อคนพูดและเวลา">
      <p><b>ย้อนฟังคำพูดจริงได้</b><br>ถอดเสียงไทยปนอังกฤษ บอกว่าใครพูด กดที่ประโยคแล้วฟังเสียงตรงนั้น</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="img/timeline.webp" width="100%" alt="งานทุกโปรเจคบนไทม์ไลน์">
      <p><b>งานจากทุกประชุมมารวมกัน</b><br>ดูเป็นรายการ บอร์ด หรือไทม์ไลน์ ลากย้ายวันได้</p>
    </td>
    <td width="50%" valign="top">
      <img src="img/ask.webp" width="100%" alt="ผู้ช่วยใน Desk ตอบคำถามจากประชุมเก่า">
      <p><b>ลืมว่าตกลงอะไรไว้ ก็ถามได้</b><br>ตอบจากประชุม งาน และโน้ตของคุณ สั่งเพิ่มงานได้ โดยรอคุณกดยืนยันก่อน</p>
    </td>
  </tr>
</table>

<sub>ภาพทั้งหมดใช้ข้อมูลสมมุติ</sub>

## เครื่องที่ใช้ได้

<table>
  <tr><td><b>Mac</b></td><td>ชิป Apple (M1 ขึ้นไป)</td></tr>
  <tr><td><b>macOS</b></td><td>15 Sequoia ขึ้นไป</td></tr>
  <tr><td><b>แรม</b></td><td>8 GB ขึ้นไป แนะนำ 16 GB</td></tr>
  <tr><td><b>ที่ว่าง</b></td><td>4 GB (โหลดราว 2 GB ครั้งแรกครั้งเดียว)</td></tr>
  <tr><td><b>บัญชี Claude</b></td><td>แบบเสียเงิน เช่น Pro, Max หรือ Team เพราะ Claude เป็นคนเขียนสรุป</td></tr>
</table>

## ข้อมูลของคุณ

- ไฟล์เสียงและการถอดความอยู่ในเครื่องของคุณ
- บทถอดความ โน้ต งาน รายชื่อที่เกี่ยวข้อง และภาพหน้าจอที่คุณแคประหว่างประชุม ส่งให้ Claude ผ่านบัญชีของคุณเอง เพื่อเขียนสรุปและตอบคำถาม (ปิดการส่งภาพได้ที่ ตั้งค่า › AI)
- ไม่มีอะไรถูกส่งมาที่หน้านี้หรือถึงคนทำ Desk
- Desk อัดเสียงทุกคนในประชุม บอกคนในห้องก่อนเริ่มทุกครั้ง

## ที่มาและสัญญาอนุญาต

- ตัวอัดเสียงต่อยอดจาก [MeetingTranscriber](https://github.com/pasrom/meeting-transcriber) โดย pasrom (MIT)
- โมเดลภาษาไทย VISAI OpenSpeech โดย VISAI ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)) ใช้ตามต้นฉบับ ไม่ได้ดัดแปลง
- ตัวรันโมเดล visai-openspeech-inference-server (Apache-2.0)
- Python แพ็กเกจ และชิ้นส่วนหน้าเว็บที่ใช้ สัญญาอนุญาตของแต่ละตัวอยู่ในไฟล์ที่ติดตั้ง
