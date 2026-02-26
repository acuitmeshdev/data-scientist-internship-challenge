# Data Scientist Intern Challenge

## Overview

เราให้ความสำคัญกับ **"Data Quality"** มากกว่าแค่การทำ Modeling เพราะเราเชื่อว่า AI ที่ดีต้องเริ่มจากรากฐานข้อมูลที่แข็งแกร่ง (Better Data > Better Models)

ในบททดสอบนี้ คุณจะได้รับมอบหมายให้จัดการกับข้อมูลที่มีความท้าทายในโลกจริง (Real-world messy data) โดยมีเวลาจำกัด **7 วัน** ในการส่งงาน เราจะดูที่กระบวนการคิด การจัดการ Logic และความสะอาดของ Data Pipeline เป็นหลัก

## Timeframe & Expectations

- **ระยะเวลา:** _7_ วัน
  
- **คำแนะนำ:** เราให้ความสำคัญกับ **"Quality over Quantity"**
  
  - หากคุณทำไม่ครบภายในเวลาที่กำหนด **ไม่ต้องกังวล** ให้ส่งสิ่งที่คุณทำเสร็จแล้วมา พร้อมเขียนอธิบายใน README ว่าส่วนไหนยังไม่เสร็จและเพราะอะไร
    
  - เราอยากเห็นวิธีคิดและการแก้ปัญหา มากกว่างานที่เสร็จสมบูรณ์แต่โค้ดไม่มีคุณภาพ
    
  - เราไม่ปิดกั้นการใช้ AI-Assisted แต่หากคุณเลือกที่จะใช้ คุณต้องมั่นใจว่าคุณ **เข้าใจทุกส่วน** ที่ AI สร้างขึ้น และสามารถอธิบาย Logic การทำงานได้
    

## The Challenge

### Part 1: Relational Data & SQL Optimization

**Dataset:** [Chicago Crime Data (2024 - Present)](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2 "null") *(กรุณาใช้ข้อมูล Sample อย่างน้อย 100,000 rows ในการทำบททดสอบนี้)*

**Tasks:**

1. **Data Ingestion:** เขียน Script (Python, Go, R หรือภาษาที่ถนัด ) เพื่อนำข้อมูลจาก CSV เข้าสู่ **PostgreSQL** หรือ **MySQL**
  
2. **Schema Design:** ออกแบบ Database Schema ให้เหมาะสมกับการทำ Time-series lookup และการวิเคราะห์ข้อมูลเชิงพื้นที่
  
3. **Complex Querying:** เขียน Raw SQL เพื่อคำนวณ **7-day rolling average** ของประเภทคดี "Theft" แยกตามแต่ละ District โดยคำนวณย้อนหลังจากวันล่าสุดใน Dataset เป็นเวลา 30 วัน
  
4. **Data Integrity:** ตรวจสอบข้อมูลว่ามี `Latitude/Longitude` ที่หายไป (Missing values) กี่เปอร์เซ็นต์ และเสนอ "Data Handling Strategy" หากต้องนำข้อมูลนี้ไปใช้ใน Geospatial AI Model
  

### Part 2: Unstructured Data & AI Preprocessing

**Dataset:** [Enron Email Dataset](https://www.cs.cmu.edu/~./enron/ "null") *(เน้นจัดการกับไฟล์ดิบในรูปแบบ Text ภายในโฟลเดอร์ `maildir`)*

**Tasks:**

1. **Cleaning Pipeline:** เขียน Script เพื่อสกัด (Extract) ข้อมูล `From`, `To`, `Date` และ **Cleaned Body** ของ Email
  
  - **Requirement:** คุณต้องล้าง Header ของการ Forward, Signature blocks และ Disclaimer footers ที่ซ้ำซ้อนออกให้หมด เพื่อไม่ให้กลายเป็น "Noise" เมื่อนำเข้าสู่ LLM
2. **Chunking for LLMs:** ออกแบบและเขียนฟังก์ชัน **Sliding Window Chunking**
  
  - กำหนดให้ LLM มี Context limit ที่ 512 tokens ให้คุณเขียนฟังก์ชันแบ่ง Email ที่ยาวเกินไปออกเป็น Chunks ละ 400 tokens โดยมี **Overlap 50 tokens**
    
  - อธิบายสั้นๆ ใน README ว่าทำไมการมี Overlap ถึงสำคัญต่อระบบ **RAG (Retrieval-Augmented Generation)**
    

### Bonus Challenges (Optional but Recommended)

หากคุณต้องการแสดงศักยภาพเพิ่มเติม (Bonus Points) คุณสามารถเลือกทำข้อใดข้อหนึ่งหรือทั้งหมดดังนี้:

1. **Web Dashboard / Interface:** พัฒนา Web Dashboard ง่ายๆ (เช่น ใช้ Streamlit, Flask หรือ FastAPI) เพื่อแสดงกราฟสรุปสถิติจาก SQL Query ใน Part 1 หรือแสดงตัวอย่าง Email ที่ Clean แล้วใน Part 2
  
2. **Vector Database Integration:** ทดลองนำข้อมูลที่ Chunk แล้วใน Part 2 ไปบันทึกลงใน **Vector Database** (เช่น ChromaDB, FAISS หรือ Qdrant) พร้อมเขียนฟังก์ชันค้นหาข้อมูลเบื้องต้น
  
3. **Performance Profiling & Benchmarking:** เขียน Script เพื่อวัดประสิทธิภาพ (Execution Time / Memory Usage) เปรียบเทียบระหว่างการประมวลผลแบบ Single-thread เทียบกับ Multi-threading/Concurrency (โดยเฉพาะหากคุณใช้ Go)
  
4. **Dockerization:** จัดทำ `docker-compose.yml` เพื่อให้สามารถ Setup ทั้ง Database และ Environment ของระบบทั้งหมดได้ด้วยคำสั่งเดียว
  

## Project Structure

กรุณาจัดการไฟล์ใน Repository ตามโครงสร้างนี้:

```
.
├── data/               # คำแนะนำในการโหลดข้อมูล (ห้าม Push ไฟล์ Data ขนาดใหญ่ลง Repo)
├── sql/                # SQL scripts สำหรับสร้าง Schema และวิเคราะห์ข้อมูล
├── src/                # Ingestion และ Preprocessing scripts (Python หรือ Go)
├── output/             # ตัวอย่างข้อมูลที่ผ่านการ Clean แล้ว (JSON หรือ CSV sample)
└── README.md           # สรุปผลการทดลอง แนวคิด และคำอธิบายของคุณ
```

## Submission Guidelines

กรุณาส่งผลงานผ่านช่องทางที่กำหนด โดยต้องประกอบด้วย:

1. **Git Repository URL:** ที่เปิดเป็น Public หรือ Invite: **@acuitmeshdev**
  
2. **Live Demo URL (ถ้ามี):** ลิงก์สำหรับดู Dashboard หรือผลลัพธ์ผ่าน Web Interface
  
3. **README.md:** ต้องมีเนื้อหาครอบคลุมสิ่งต่อไปนี้:
  

- **The "Why" Logic:** อธิบายเทคนิคที่ใช้ในการล้างข้อมูล (Cleaning Logic) และการแบ่ง Chunk ข้อมูลสำหรับ AI
  
- **Scalability & Race Conditions:**
  
  - **สำคัญ:** อธิบายว่าคุณจัดการปัญหา **Race Condition** อย่างไร (เช่น กรณีที่มีการ Ingest ข้อมูลพร้อมกันหลายแหล่ง)
    
  - หากต้องประมวลผลข้อมูลในสเกลที่ใหญ่ขึ้น (เช่น 100 ล้าน Records) คุณจะ Optimize คอขวด (Bottleneck) อย่างไร?
    
- **Feature List:** รายการสิ่งที่ทำเสร็จ และส่วนที่ต้องการพัฒนาต่อ (Roadmap)
  

## Evaluation Criteria

- **SQL Proficiency:** ความสามารถในการเขียน Query ที่ซับซ้อนโดยไม่พึ่งพา ORM
  
- **Engineering Grit:** ความละเอียดในการจัดการกับ "Dirty Data" และการสกัด Feature จาก Text
  
- **Logical Clarity:** โค้ดอ่านง่าย มีระเบียบ และสามารถทำซ้ำได้ (Reproducible)
  
- **Performance Awareness:** การคำนึงถึง Memory usage, Concurrency และ Execution time
  

**Good Luck!**
