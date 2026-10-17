# IT Job Poster

ระบบอัตโนมัติที่ดึงประกาศรับสมัครงานราชการสายไอที/คอมพิวเตอร์ เขียนโพสและสร้างภาพประกาศด้วย AI แล้วโพสลง Facebook Page โดยอัตโนมัติ — รันฟรีทั้งระบบผ่าน GitHub Actions ทุกวัน 08:00 น. (เวลาไทย)

---

## 1. ภาพรวมระบบ

เว็บเป้าหมาย ([xn--12c4cbf7aots1ayx.com](https://www.xn--12c4cbf7aots1ayx.com/all-cate-prd.php?cate_id=3)) เป็นเว็บรวมประกาศงานราชการทั่วไป **ไม่ได้แยกหมวดสาย IT** ระบบนี้จึงทำหน้าที่:

1. **ดึง (scrape)** ประกาศทั้งหมดจากเว็บ (ราว 500 รายการ / 50 หน้า)
2. **กรอง** เฉพาะประกาศที่ยังเปิดรับสมัคร และเป็นตำแหน่งสายคอมพิวเตอร์/IT เท่านั้น
3. **กันโพสซ้ำ** ด้วยฐานข้อมูล (เช็คว่าเคยโพส URL นี้ไปแล้วหรือยัง)
4. **เขียนโพส** ภาษาไทยด้วย AI (Gemini) + **สร้างภาพ infographic** ประกอบ (Pillow)
5. **ส่งไปขออนุมัติใน Discord ก่อน** (มีคนกด ✅ ถึงจะโพสจริง กัน AI เขียนพลาดหรือดึงข้อมูลผิด)
6. **โพสลง Facebook Page** อัตโนมัติเมื่อได้รับการยืนยัน
7. **ส่งสรุปผลประจำวันเข้า Discord ทุกครั้งที่รันจบ** ไม่ว่าจะเจอประกาศ IT ใหม่หรือไม่ (ดูหัวข้อ 5.4 ด้านล่าง)

ทุกเครื่องมือที่ใช้เป็น **free tier ทั้งหมด** (GitHub Actions, Supabase, Gemini API, Facebook Graph API, Discord Bot) ไม่มีค่าใช้จ่ายในการรันระบบเลย

### ทำไมต้องมีขั้นตอน "รอ Discord ยืนยัน" ก่อนโพส?

ระบบรันบน GitHub Actions ซึ่งเป็น job ชั่วคราวที่ไม่มี public URL ให้รับ webhook callback ได้ จึงออกแบบให้ bot ส่งข้อความ+ภาพไปที่ Discord channel พร้อมติด reaction ✅/❌ ไว้ให้เอง แล้ว **poll เช็คเป็นระยะ**ว่ามีคนกดหรือยัง (แทนปุ่ม interactive ที่ต้องมี server แยกรับ callback) ถ้าไม่มีใครตอบภายใน 15 นาที ระบบจะยกเลิกโพสนั้นอัตโนมัติ (ปลอดภัยไว้ก่อน)

---

## 2. สถาปัตยกรรมและการเชื่อมโยงของระบบ

```mermaid
flowchart TD
    A[⏰ GitHub Actions Cron<br/>08:00 น. ไทยทุกวัน] --> B["scraper.py<br/>ดึงลิงก์ประกาศทุกหน้า (50 หน้า)"]
    B --> C["filter.py: is_open()<br/>กรองประกาศที่ปิดรับสมัครแล้วออก<br/>(เช็คจากหน้า list เลย ไม่เสีย request เพิ่ม)"]
    C --> D["database.py: is_already_posted()<br/>เช็ค Supabase กันโพสซ้ำ"]
    D --> E["scraper.py: get_job_detail()<br/>เข้าไปดึงรายละเอียดทีละประกาศ"]
    E --> F["filter.py: is_it_job_detail()<br/>เช็คชื่อตำแหน่งจริงว่าเป็นสาย IT ไหม"]
    F -->|ไม่ใช่สาย IT| E
    F -->|เป็นสาย IT| G["writer.py<br/>Gemini เขียนแคปชั่นภาษาไทย"]
    G --> H["image_gen.py<br/>Pillow วาดภาพ infographic"]
    H --> I["notifier.py<br/>ส่งเข้า Discord พร้อมติด ✅/❌"]
    I -->|รอ react สูงสุด 15 นาที| J{ได้รับการ<br/>ยืนยันไหม?}
    J -->|✅ ยืนยัน| K["publisher.py<br/>โพสรูป+ข้อความลง Facebook Page"]
    J -->|❌ หรือหมดเวลา| E
    K --> L["database.py: mark_as_posted()<br/>บันทึกกันโพสซ้ำรอบถัดไป"]
    L --> E
```

### ลำดับเวลาการทำงานของ 1 ประกาศ (sequence)

```mermaid
sequenceDiagram
    participant Cron as GitHub Actions
    participant Site as เว็บประกาศงาน
    participant DB as Supabase
    participant Gemini as Gemini API
    participant Discord as Discord Bot
    participant FB as Facebook Graph API

    Cron->>Site: ดึงหน้า list (50 หน้า) + วันปิดรับสมัคร
    Cron->>DB: เช็คว่าเคยโพส URL นี้หรือยัง
    Cron->>Site: เข้า detail page ของประกาศที่ยังไม่เคยโพส
    Note over Cron: filter.py เช็คว่าเป็นสาย IT จาก<br/>ชื่อตำแหน่งจริงในหน้า detail
    Cron->>Gemini: ขอเขียนแคปชั่นภาษาไทย (1 RPD/ประกาศ)
    Gemini-->>Cron: ข้อความโพส
    Note over Cron: image_gen.py วาดภาพเอง (Pillow, ไม่ใช้ Gemini)
    Cron->>Discord: ส่งข้อความ+ภาพ พร้อมติด ✅/❌
    loop poll ทุก 5 วิ นานสุด 15 นาที
        Cron->>Discord: เช็คว่ามีคน react หรือยัง
    end
    alt กด ✅
        Cron->>FB: โพสรูป+ข้อความลง Page
        Cron->>DB: บันทึกว่าโพสแล้ว
    else กด ❌ หรือหมดเวลา
        Note over Cron: ข้ามประกาศนี้ไปเลย
    end
```

---

## 3. รายละเอียดแต่ละไฟล์

| ไฟล์ | หน้าที่ | จุดสำคัญที่ควรรู้ |
|---|---|---|
| [`main.py`](main.py) | ประกอบทุก step เข้าด้วยกัน, จำกัด `MAX_POSTS_PER_RUN = 2` โพส/รอบ | จำกัดแค่จำนวน **โพสที่สำเร็จ** ไม่ได้จำกัดจำนวนครั้งที่เรียก Gemini — ถ้าเจอประกาศ IT หลายอันแต่โพสไม่สำเร็จ (เช่นโดนปฏิเสธใน Discord) จะไล่เรียก Gemini ต่อไปเรื่อยๆ |
| [`scraper.py`](scraper.py) | ดึงรายการ + เข้า detail page ทีละอัน (`requests` + `BeautifulSoup4`) | หน่วง `time.sleep(1.5)` ทุก request กันโดน block; ดึง `close_date` จากหน้า **list** ได้เลยโดยไม่ต้องเข้า detail (ประหยัด request) |
| [`filter.py`](filter.py) | กรองประกาศปิดรับสมัคร (`is_open`) + กรองสาย IT (`is_it_job_detail`) | เช็คจาก**ชื่อตำแหน่งจริงที่ parse ได้** ไม่ใช่ทั้ง description เพราะ description เต็มมักมีคำว่า "คอมพิวเตอร์" ปนอยู่ในคุณสมบัติทั่วไปของแทบทุกตำแหน่ง (false positive) |
| [`database.py`](database.py) | เช็ค/บันทึกกันโพสซ้ำผ่าน Supabase (ตาราง `jobs`) | คีย์กันซ้ำหลักคือ `url` (unique) |
| [`writer.py`](writer.py) | เรียก Gemini API เขียนแคปชั่นภาษาไทย + แฮชแท็ก | การันตีว่าแฮชแท็กประจำเพจ `#งานราชการสายไอที` ต้องอยู่ในทุกโพส (เติมเองถ้า AI ลืมใส่); ใช้ `job["source_url"]` (ลิงก์ต้นทางหน่วยงานจริง) เท่านั้น ห้ามใช้ลิงก์เว็บรวมประกาศ |
| [`image_gen.py`](image_gen.py) | วาดภาพ infographic ด้วย **Pillow ล้วนๆ** (ไม่ใช้ Gemini image gen) | เดิมเคยลองใช้ Gemini Imagen 3 แต่ free tier มี quota=0 สำหรับสร้างภาพเสมอ; ใช้ฟอนต์ **Sarabun ที่แนบไว้ในโฟลเดอร์ [`fonts/`](fonts/)** ของ repo เอง (ห้ามลบ — ดู [ปัญหาที่เคยเจอ](#5-ปัญหาที่เคยเจอและวิธีแก้)) |
| [`notifier.py`](notifier.py) | ส่งไปรอยืนยันใน Discord ก่อนโพสจริง + แจ้ง error + สรุปผลประจำวัน | ใช้ Discord Bot ติด reaction ✅/❌ เอง แล้ว poll เช็ค (ไม่ใช่ interactive button เพราะไม่มี server รับ callback); timeout 15 นาที/ประกาศ; retry อัตโนมัติเมื่อโดน Discord rate limit (429); `notify_error()` ส่ง error เข้า Discord ด้วยเมื่อโพสไม่สำเร็จ; `send_daily_summary()` ส่งสรุปทุกวันไม่ว่าจะเจอ IT ใหม่หรือไม่ |
| [`publisher.py`](publisher.py) | โพสรูป+ข้อความลง Facebook Page (Graph API) | แลก User Access Token เป็น Page Access Token ให้อัตโนมัติ; token หมดอายุทุก 60 วัน ต้องต่ออายุเอง |
| [`test_font.py`](test_font.py) | ทดสอบ `image_gen.py` แยกเดี่ยวๆ ด้วยข้อมูลจำลอง | ไม่แตะ Gemini/Discord/Facebook เลย — ใช้ตรวจว่าฟอนต์/การวาดภาพถูกต้องโดยไม่เปลืองโควตา Gemini |

---

## 4. การตั้งค่าเริ่มต้น (Setup)

### 4.1 Environment variables / GitHub Secrets

คัดลอก [`.env.example`](.env.example) เป็น `.env` (รันในเครื่อง) หรือตั้งเป็น **GitHub Secrets** (รันบน Actions):

```
SUPABASE_URL=
SUPABASE_KEY=
GEMINI_API_KEY=
FB_PAGE_ID=
FB_TOKEN=
DISCORD_BOT_TOKEN=
DISCORD_CHANNEL_ID=
```

> ตอนรันในเครื่อง: `python-dotenv` จะอ่านค่าจาก `.env` ให้อัตโนมัติ
> ตอนรันบน GitHub Actions: ไม่มีไฟล์ `.env` — `load_dotenv()` จะไม่ทำอะไร แล้วใช้ env var ที่ workflow set มาจาก Secrets แทน

### 4.2 Supabase

สร้างตาราง `jobs` ด้วย SQL นี้:

```sql
CREATE TABLE jobs (
    id serial PRIMARY KEY,
    url text UNIQUE,
    hash text UNIQUE,
    title text,
    posted_at timestamptz DEFAULT now()
);
```

### 4.3 Facebook

ต้องมี Page Access Token (หรือ User Token ที่เป็นแอดมินเพจ — `publisher.py` จะแลกเป็น Page Token ให้เอง) และ `FB_PAGE_ID` ของเพจที่จะโพส

### 4.4 Discord Bot

1. สร้าง Application + Bot ที่ [Discord Developer Portal](https://discord.com/developers/applications)
2. เปิดสิทธิ์ `Send Messages`, `Add Reactions`, `Read Message History` ในช่องที่จะใช้แจ้งเตือน
3. เชิญ bot เข้าเซิร์ฟเวอร์ แล้วเอา `DISCORD_BOT_TOKEN` กับ `DISCORD_CHANNEL_ID` (ของช่องที่จะให้ bot โพส) มาใส่ secrets

### 4.5 Gemini API

ขอ API key ฟรีที่ [Google AI Studio](https://aistudio.google.com/) — **ควรอ่านหัวข้อโควตาด้านล่างก่อนใช้งานจริง**

---

## 5. ปัญหาที่เคยเจอและวิธีแก้

### 5.1 ภาพขึ้นภาษาไทยเป็นสี่เหลี่ยม (tofu boxes)

**สาเหตุ:** เดิม workflow ติดตั้งฟอนต์ผ่าน apt package `fonts-thai-tlwg` แต่แพ็กเกจนี้ (TLWG font collection) **ไม่มีไฟล์ชื่อ Sarabun.ttf อยู่จริงเลย** (Sarabun เป็นฟอนต์คนละชุดจาก Google Fonts) ทำให้ path ที่ `image_gen.py` เดาไว้หาไม่เจอสักอัน แล้ว Pillow fallback ไปใช้ `ImageFont.load_default()` ซึ่งไม่มี glyph ภาษาไทยเลย ตัวอักษรเลยกลายเป็นกล่องสี่เหลี่ยม

**วิธีแก้:** ดาวน์โหลดไฟล์ฟอนต์ `Sarabun-Regular.ttf` / `Sarabun-Bold.ttf` จริงมาแนบไว้ในโฟลเดอร์ [`fonts/`](fonts/) ของ repo เอง แล้วให้ `image_gen.py` ชี้ไปที่ path นี้โดยตรง (คำนวณจากตำแหน่งไฟล์ ไม่พึ่ง working directory) — รับประกันว่ามีฟอนต์แน่นอนทั้งบนเครื่อง Windows และ GitHub Actions โดยไม่ต้องพึ่ง apt-get อีก

**ห้าม**ลบโฟลเดอร์ `fonts/` หรือเปลี่ยนชื่อไฟล์ในนั้น ไม่งั้นภาษาไทยจะเพี้ยนอีก

### 5.2 Gemini API โควตาไม่พอ (429 RESOURCE_EXHAUSTED)

**พบว่า:** free tier ของโมเดล `gemini-3.6-flash` จำกัดแค่ **20 request/วัน** (RPD = Requests Per Day) ต่ำกว่าที่วางแผนไว้ตอนแรกมาก (คิดว่าจะได้ 1,500/วัน)

**นับยังไง:** ทุกครั้งที่ `write_post()` ถูกเรียก (1 ประกาศสาย IT = 1 ครั้ง) นับเป็น 1 RPD เสมอไม่ว่าจะสำเร็จหรือ error ส่วน `generate_job_image()` เป็น Pillow ล้วนๆ **ไม่ใช้ Gemini เลย = 0 RPD**

**ข้อควรระวัง:** `MAX_POSTS_PER_RUN` จำกัดแค่จำนวน**โพสที่สำเร็จ**ต่อรอบ ไม่ได้จำกัดจำนวนครั้งที่เรียก Gemini — ถ้าประกาศ IT ที่เจอโพสไม่ผ่านหลายอันติดกัน (เช่นไม่มีคนกดยืนยันใน Discord) ระบบจะไล่เรียก Gemini ไปเรื่อยๆ จนกว่าจะครบโควตาของประกาศที่เหลือทั้งหมด ทำให้ชนโควตา 20/วันได้เร็วกว่าที่คิด

**ถ้าอยากทดสอบขั้นตอนสร้างภาพซ้ำๆ โดยไม่เปลืองโควตา** ให้ใช้ workflow **"Test Font Rendering"** (`.github/workflows/test_font.yml`) ซึ่งเรียก `image_gen.py` ตรงๆ ด้วยข้อมูลจำลอง ข้าม Gemini/Discord/Facebook ทั้งหมด — ใช้ 0 RPD ทดสอบได้ไม่จำกัดรอบ

### 5.3 Scheduled workflow ไม่ trigger เองตอน repo เพิ่งสร้างใหม่

GitHub มีดีเลย์ในการ "รู้จัก" cron schedule ของ workflow ใหม่ (ตั้งแต่ไม่กี่นาทีถึงหลายชั่วโมง) และบาง repo ต้องมี manual trigger (`workflow_dispatch`) อย่างน้อย 1 ครั้งก่อน schedule จะเริ่มทำงานเอง — ถ้า schedule ยังไม่ trigger ใน 1-2 วันแรกหลังสร้าง repo ให้ลองกด **Run workflow** เองสักครั้งก่อน

### 5.4 ไม่มีข้อความเข้า Discord นานๆ ที ทั้งที่ cron รันทุกวัน

**เคยตรวจสอบแล้วพบว่า:** ไม่ใช่บั๊ก — run บน GitHub Actions ขึ้น "Success" ทุกวันจริง และ pipeline ทั้งสาย (scrape → filter → Gemini → Discord → Facebook) ทำงานถูกต้องสมบูรณ์ แค่**บังเอิญไม่มีประกาศสาย IT ใหม่ที่ไม่เคยเห็นมาก่อนเกิดขึ้นในช่วงนั้น** (ประกาศ IT ที่เปิดรับสมัครอยู่ ณ ตอนนั้นเคยถูกพบและโพสไปแล้วก่อนหน้านี้ จึงถูกกรองออกถูกต้องตาม STEP 3 ไม่ส่งซ้ำ)

**จุดที่ต้องระวังตอน debug เคสนี้:** "Success" สีเขียวบน GitHub Actions แปลว่าโปรแกรม**จบโดยไม่ error ค้าง**เท่านั้น ไม่ได้แปลว่าโพส/ส่ง Discord สำเร็จ — ถ้า `write_post()`/`request_confirmation()`/`post_to_facebook()` throw exception ตรงไหนก็ตาม จะถูก `except Exception` ใน main.py จับไว้แล้วแค่ print ลง log เฉยๆ (เงียบ) ทำให้ "ไม่มีของใหม่" กับ "ระบบพังจริง" หน้าตาเหมือนกันทุกประการถ้าไม่เปิด log ดู

**แก้แล้วด้วย 2 อย่าง:**
1. `notifier.notify_error()` — ส่ง error เข้า Discord ทันทีเมื่อเจอประกาศ IT แล้วแต่โพสไม่สำเร็จ (ไม่ต้องไปไล่เปิด GitHub Actions log เอง)
2. `notifier.send_daily_summary()` — ส่งสรุปผลเข้า Discord **ทุกครั้งที่รันจบ ไม่ว่าจะเจอ IT ใหม่หรือไม่** (เช่น "ไม่มีประกาศสายไอทีใหม่วันนี้") ให้รู้ทันทีทุกวันว่า bot ยังทำงานอยู่จริง ไม่ต้องเดา

---

## 6. การรันและทดสอบ

| ต้องการ | วิธี |
|---|---|
| รันทั้งระบบจริง (มีผลโพสจริงถ้ายืนยันใน Discord) | Actions → **IT Job Poster** → Run workflow (หรือรอ cron อัตโนมัติ 08:00 น.) |
| ทดสอบเฉพาะภาพ/ฟอนต์ (ไม่เปลือง Gemini quota) | Actions → **Test Font Rendering** → Run workflow → ดาวน์โหลด artifact `font-test-output` |
| รันในเครื่องตัวเอง | `pip install -r requirements.txt` แล้ว `python main.py` (ต้องมีไฟล์ `.env` ก่อน) |

---

## 7. โครงสร้างไฟล์

```
it-job-poster/
├── .github/workflows/
│   ├── job_poster.yml       # cron หลัก 08:00 น. ไทยทุกวัน
│   └── test_font.yml        # ทดสอบภาพ/ฟอนต์แยกเดี่ยว (0 RPD)
├── fonts/
│   ├── Sarabun-Regular.ttf  # ห้ามลบ — ดูข้อ 5.1
│   └── Sarabun-Bold.ttf
├── main.py                  # ประกอบทุก step
├── scraper.py                # ดึงประกาศ + รายละเอียด
├── filter.py                  # กรองปิดรับสมัคร + กรองสาย IT
├── database.py                # Supabase กันโพสซ้ำ
├── writer.py                  # Gemini เขียนโพส
├── image_gen.py                # Pillow สร้างภาพ
├── notifier.py                  # Discord ขออนุมัติก่อนโพส
├── publisher.py                  # Facebook Graph API
├── test_font.py                    # ทดสอบภาพแยกเดี่ยว
├── PROJECT_BRIEF.md                 # โจทย์/สถาปัตยกรรมที่ตกลงกันไว้ตอนเริ่มโปรเจกต์
├── .env.example
└── requirements.txt
```

---

## 8. แนวทางพัฒนาต่อ

- พิจารณาเปลี่ยนโมเดล Gemini เป็นรุ่นที่มี free tier RPD สูงกว่า ถ้า `gemini-3.6-flash` (20/วัน) ไม่พอกับปริมาณประกาศ IT ที่เจอจริงในแต่ละวัน
- เพิ่ม cap จำนวน **ครั้งที่เรียก Gemini ต่อรอบ** แยกจาก `MAX_POSTS_PER_RUN` (ตอนนี้จำกัดแค่โพสสำเร็จ ไม่ได้จำกัด attempt) เพื่อกันโควตาหมดเร็วเกินไปในรอบที่โพสไม่ผ่านหลายอันติดกัน
- ตรวจสอบ/ต่ออายุ Facebook Page Token ทุก ~60 วัน (long-lived token หมดอายุ)
