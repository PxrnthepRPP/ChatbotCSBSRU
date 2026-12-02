# 📑 BSRU Student Portal & AI Chatbot — เอกสารสถาปัตยกรรมระบบและข้อมูลเชิงเทคนิค (Technical Documentation)

ระบบสารสนเทศนักศึกษาและปัญญาประดิษฐ์ให้คำปรึกษาทางวิชาการ (Hybrid FAQ + RAG + Live DB Tools)  
สาขาวิชาวิทยาการคอมพิวเตอร์ คณะวิทยาศาสตร์และเทคโนโลยี มหาวิทยาลัยราชภัฏบ้านสมเด็จเจ้าพระยา  
**BSRU Computer Science Student Portal, REST API & Generative AI Assistant System**

> **🎯 วัตถุประสงค์ของเอกสารนี้:**  
> เอกสารฉบับนี้มีหน้าที่เป็น **เอกสารสถาปัตยกรรมและข้อกำหนดเชิงเทคนิคฉบับสมบูรณ์ (Technical Architecture & Developer Specs)** สำหรับ **นักพัฒนาซอฟต์แวร์ (Developers), วิศวกรระบบ (System Engineers) และผู้ประเมินเชิงเทคนิค** โดยรวบรวมรายละเอียดสถาปัตยกรรม Full-Stack, วงจรความปลอดภัย Spring Security 6 + JWT, ระบบ LangChain4j Hybrid RAG & Tools Pipeline, รายละเอียด REST API Endpoints ทุกเส้นทาง และโครงสร้างฐานข้อมูล  
> 🔗 *ย้อนกลับไปหน้าแรก: [README.md](../README.md) | คู่มือการติดตั้งและทดสอบฟังก์ชัน: [USER_GUIDE.md](USER_GUIDE.md) | ตั้งค่า AI: [AI_SETUP.md](../AI_SETUP.md)*

---

## 1. ภาพรวมระบบ (System Overview)

ระบบ **BSRU Student Portal & AI Chatbot** ได้รับการออกแบบและพัฒนาในรูปแบบ **Full-Stack Enterprise Architecture** เพื่อเป็นศูนย์กลางการให้บริการข้อมูลทางวิชาการ การจัดการข้อมูลนักศึกษา/รายวิชา/เกรด/คำร้อง และการให้คำปรึกษาอัตโนมัติด้วยปัญญาประดิษฐ์ (Generative AI)

```text
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                             CLIENT LAYER (Browser / Nginx :3000 / XAMPP)                    │
│   Single Page Application (SPA) — Vanilla JS (ES6 Modules) + Modular CSS Design System      │
│   [Student Portal]  [Advisor Portal]  [Admin Portal]  [AI Chatbot & Notification Center]    │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │ HTTP / REST API (JSON + JWT Bearer Token)
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                               BACKEND LAYER (Spring Boot 3.3.4 :8080)                       │
│   • Spring Security 6: Stateless JWT, RBAC (/api/admin/**), CORS, ChatRateLimitFilter       │
│   • Spring Data JPA & Hibernate ORM: 22 Domain Entities & Repositories                      │
│   • LangChain4j 0.35.0 Hybrid AI & RAG Engine:                                              │
│     - Google Gemini 3.5 Flash Lite (gemini-3.5-flash-lite, maxOutputTokens 8192)            │
│     - Gemini Embedding (gemini-embedding-001, 768 Dimensions)                               │
│     - Bigram FAQ Matcher + PGVector ContentRetriever (Top 3, Score >= 0.5)                  │
│     - Role-Scoped @Tools (StudentRecordTools, AdvisorTools, TeachingTools)                  │
│     - FreshToolDataChatMemoryStore + MessageWindowChatMemory (20 messages)                  │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │ PostgreSQL Wire Protocol (Port 5432)
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                       DATABASE & VECTOR LAYER (Docker: PostgreSQL 16)                       │
│   Container: `bsru_vector_db` (Image: pgvector/pgvector:pg16)                               │
│   • Relational Tables (22 ตาราง): students, advisors, user_accounts, class_sections,        │
│     section_enrollments, instructor_grades, course_grades, academic_petitions, faqs ฯลฯ     │
│   • Vector Table: `bsru_embeddings` (768-dim Vectors + Metadata)                            │
│   • Persistent Volume: `pg_data` (และ `petition_uploads` สำหรับไฟล์แนบ PDF)                 │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

### เทคโนโลยีหลักที่ใช้ (Technology Stack)
- **Frontend Layer**: Vanilla JavaScript (ES6 Modules), Semantic HTML5, Modular CSS (`css/base/`, `css/components/`, `css/roles/`, `css/theme-dark.css`, Dynamic On-demand CSS Loader), Chart.js (CDN)
- **Backend Framework**: Spring Boot 3.3.4 (Java 21 LTS), Maven 3.9.9 (`mvnw`)
- **Security Framework**: Spring Security 6, JJWT 0.12.6, BCrypt Password Encryption, In-memory Sliding Window Rate Limiter (`ChatRateLimitFilter`)
- **AI & RAG Engine**: LangChain4j 0.35.0, Google AI Gemini (`gemini-3.5-flash-lite`), `gemini-embedding-001` (768-dim)
- **Database & Vector Store**: PostgreSQL 16 + pgvector (`pgvector/pgvector:pg16`) Containerized with Docker Compose

---

## 2. โครงสร้างไฟล์และโฟลเดอร์ของโปรเจกต์ (Project Directory Tree)

```text
ChatbotCSBSRU/
├── README.md                              # เอกสารแนะนำโปรเจกต์และเริ่มต้นใช้งานด่วน (Quick Start)
├── AI_SETUP.md                            # คู่มือตั้งค่า Gemini API Key, RAG และข้อมูลทดสอบ
├── chatbot-test-report.md                 # รายงานผลการทดสอบตอบคำถามของแชทบอท
├── start-backend.bat                      # ดับเบิลคลิกเพื่อสตาร์ท Backend (เรียก start-backend.ps1)
├── start-backend.ps1                      # สคริปต์สตาร์ท Backend สำหรับ PowerShell (อ่าน .env อัตโนมัติ + profile dev)
├── mvnw / mvnw.cmd                        # Maven Wrapper (.mvn/wrapper/)
├── pom.xml                                # Maven Dependencies (Spring Boot, Security, JJWT, LangChain4j, Postgres)
├── Dockerfile / .dockerignore             # Multi-stage Build ของ Spring Boot Backend
├── docker-compose.yml                     # Docker Compose: database (pgvector), backend (8080), frontend (nginx 3000)
├── nginx.conf                             # Nginx config: no-cache สำหรับ ES6 modules และ Reverse Proxy /api/
├── .env.example / .env                    # แม่แบบและค่าจริง Environment Variables (ห้าม commit .env)
├── .github/workflows/ci.yml               # GitHub Actions CI: Backend Maven tests + Frontend static checks
│
├── index.html                             # หน้าเว็บหลัก SPA (Login, Sidebar, Topbar, Modules, Chatbot, Modals)
├── assets/images/                         # โลโก้สาขาวิชา (cs-bsru-logo.png, cs-bsru-logo-v2.png)
├── css/
│   ├── main.css                           # Entry point CSS ที่ @import ไฟล์ย่อยใน css/base/ ตามลำดับ cascade
│   ├── theme-dark.css                     # ธีมมืด (Override Design Tokens เมื่อ data-theme="dark")
│   ├── base/ (16 ไฟล์)                    # 01-tokens ถึง 16-print (tokens, reset, login, forms, audit, layout, modal, toast, responsive, print)
│   ├── components/ (7 ไฟล์)               # chatbot, faqInsights, notifications, petitions, statusChart, timetable, yearTrend
│   └── roles/ (3 ไฟล์)                    # admin.css (ธีมแดง), advisor.css (ธีมน้ำเงิน), student.css (ธีมเขียว)
├── js/
│   ├── main.js                            # Entry Point หลัก, NAV_CONFIG, Routing (#module), Login Flow
│   ├── api.js                             # REST API Client Utility (Auto Base URL, JWT Header, Upload/PDF)
│   ├── auth.js                            # ยืนยันตัวตน, Session Persist, และ Impersonation Mode
│   ├── state.js                           # Centralized State Store (Pub/Sub)
│   ├── theme.js                           # สลับธีมสว่าง / มืด และจดจำค่าใน localStorage
│   ├── css-loader.js                      # ตัวโหลด CSS ประจำ Role / Component แบบ On-demand
│   ├── utils.js                           # ฟังก์ชันช่วยเหลือสากล (esc, fmt, statusBadge, Toast, คำนำหน้า/ชื่อ)
│   ├── components/ (14 ไฟล์)              # chatbot, satisfaction, notifications, password, confirmDialog, modalA11y,
│   │                                      #   formDraft, collapsibleCard, courseForm, gradeEditor, careerCatalog,
│   │                                      #   careerList, statusChart, yearTrendCharts
│   └── roles/
│       ├── admin.js                       # Coordinator ฝั่ง Admin (โหลดข้อมูล API และเรนเดอร์ทุกโมดูล Admin)
│       ├── admin/ (14 ไฟล์)               # dashboard, registrationPeriods, registrationLog, sections, grades,
│       │                                  #   advisors, students, graduationAudit, petitions, knowledge, faq,
│       │                                  #   chatInsights, shared, mockData
│       ├── advisor.js                     # Coordinator ฝั่ง Advisor
│       ├── advisor/ (7 ไฟล์)              # dashboard, advisees, risk, history, courses, sectionRoster, ui
│       ├── student.js                     # Coordinator ฝั่ง Student + renderFinance()
│       └── student/ (6 ไฟล์)              # profile, timetableView, gradesView, graduationView, activityView, petitionsView
│
├── src/main/
│   ├── java/com/bsru/studentportal/
│   │   ├── BsruStudentPortalApplication.java # Spring Boot Main Class
│   │   ├── ai/ (5 ไฟล์)                   # ChatbotService, StudentRecordTools, AdvisorTools, TeachingTools,
│   │   │                                  #   FreshToolDataChatMemoryStore
│   │   ├── config/ (5 ไฟล์)               # SecurityConfig, AiConfig, SchedulingConfig, DataSeeder, TestDataSeeder
│   │   ├── controller/ (15 ไฟล์)          # AuthController, ApiController, StudentAdminController, AdvisorController,
│   │   │                                  #   CohortAdvisorController, TimetableController, GradeEntryController,
│   │   │                                  #   ActivityController, PetitionFileController, AcademicFormController,
│   │   │                                  #   NotificationController, ChatController, KnowledgeController,
│   │   │                                  #   FaqAdminController, ChatInsightsAdminController
│   │   ├── dto/ (18 ไฟล์)                 # Request / Response DTOs
│   │   ├── model/ (22 ไฟล์)               # JPA Entities (22 ตาราง)
│   │   ├── repository/ (22 ไฟล์)          # Spring Data JPA Repositories
│   │   ├── security/ (4 ไฟล์)             # JwtUtil, JwtAuthenticationFilter, CurrentUser, ChatRateLimitFilter
│   │   └── service/ (19 ไฟล์)             # Business Services (Account, AcademicRecord, GraduationAudit, Timetable,
│   │                                      #   GradeEntry, StudentActivity, AcademicFormCatalog, AdvisorInsight,
│   │                                      #   CohortAdvisor, TeachingRoster, StudentAdmin, StudentCsv, NameFormat,
│   │                                      #   NationalId, Notification, KnowledgeIngestion, Faq, ChatLog, GeminiDirect)
│   └── resources/
│       ├── application*.properties        # ค่าคอนฟิกหลัก และ profile dev / prod
│       ├── forms/ (16 ไฟล์ PDF)           # แบบฟอร์มคำร้องทางการ (R1–R17, leave-form.pdf, volunteer-form.pdf)
│       ├── graduation/                    # curriculum-template.json, README.md และไฟล์ตรวจจบรายนักศึกษา
│       ├── sample/                        # legacy-students.json (ข้อมูลจำลอง)
│       └── testdata/                      # test-data.json (ข้อมูลทดสอบเพิ่มเติม)
│
├── src/test/                              # JUnit 5 / MockMvc Unit & Integration Tests (29 ไฟล์)
├── database/
│   ├── init.sql                           # เปิดใช้งานส่วนขยาย CREATE EXTENSION IF NOT EXISTS vector;
│   └── migrations/ (5 ไฟล์)               # สคริปต์ SQL อัปเกรด Schema ฐานข้อมูลเดิม
├── docs/
│   ├── DOCUMENTATION.md                   # เอกสารสถาปัตยกรรมระบบฉบับสมบูรณ์ (ไฟล์นี้)
│   └── USER_GUIDE.md                      # คู่มือการติดตั้งและทดสอบฟังก์ชันระบบ
├── scripts/
│   └── ingest-knowledge.ps1               # นำเข้าเอกสารความรู้เข้าสู่ Vector Store (RAG) ผ่าน API
└── tests/ (7 ไฟล์)                        # E2E & Adversarial Tests (test-e2e.mjs, test-e2e-api.ps1,
                                           #   test-wp7-frontend.mjs, test-chatbot.ps1, chatbot-test-questions.json,
                                           #   adversarial-m2-challenger.mjs, adversarial-m6-csv-challenger.mjs)
```

---

## 3. ดีไซน์ซิสเต็มและอัตลักษณ์ (Design Tokens & Color Aesthetics)

ระบบได้รับการออกแบบตามอัตลักษณ์ของสาขาวิทยาการคอมพิวเตอร์ มหาวิทยาลัยราชภัฏบ้านสมเด็จเจ้าพระยา (CS BSRU) โดยกำหนด Tokens ไว้ที่ [`css/base/01-tokens.css`](../css/base/01-tokens.css) และรองรับ Dark Mode ใน [`css/theme-dark.css`](../css/theme-dark.css):

| โทนสี / หมวดหมู่ | รหัสสี (HEX / CSS Variable) | การนำไปใช้งาน |
|---|---|---|
| **Deep Brand Blue** | `--brand-800: #102342`, `--brand-600: #1b3a6b` | แถบ Sidebar ด้านซ้าย, ปุ่ม Primary, หัวข้อหลัก |
| **Accent Circuit** | `--accent-400: #6baed4`, `--accent-500: #4a9ac8` | แถบเส้นขอบตกแต่ง, ลิงก์ย่อย |
| **Admin Theme** | `--red-500: #ef4444`, `--red-600: #dc2626` | แถบสีประจำแอดมิน, ปุ่มลบ, สถานะปฏิเสธ, Impersonation Banner |
| **Advisor Theme** | `--blue-500: #3b82f6`, `--blue-600: #2563eb` | แถบสีประจำอาจารย์ที่ปรึกษา, ข้อมูลบัณฑิต |
| **Student Theme** | `--green-500: #22c55e`, `--green-600: #16a34a` | แถบ Active Menu นศ., สถานะผ่าน/อนุมัติ/กำลังศึกษา |
| **Warning / Pending**| `--amber-500: #f59e0b`, `--amber-600: #d97706` | สถานะรอดำเนินการ, รอตรวจสอบ, ติดตามผล |
| **Background Body** | `--bg-body: #eef2f7`, `--bg-card: #ffffff` | พื้นหลังของระบบและกล่อง Card แสดงผล |

---

## 4. บทบาทผู้ใช้งานและฟังก์ชันการทำงาน (Role-Based Modules)

```mermaid
graph TD
    User([ผู้ใช้งาน Login]) --> Auth{ตรวจสอบบทบาท & JWT}
    Auth -->|ROLE_ADMIN| AdminModule[👑 ผู้ดูแลระบบ Admin]
    Auth -->|ROLE_ADVISOR| AdvisorModule[👩‍🏫 อาจารย์ที่ปรึกษา Advisor]
    Auth -->|ROLE_STUDENT| StudentModule[🎓 นักศึกษา Student]

    AdminModule --> AdminDash[📊 แดชบอร์ดผู้ดูแล + ตัวกรองรุ่น + ช่วงลงทะเบียน + รายวิชา + เกรด]
    AdminModule --> ManageAdv[👩‍🏫 จัดการอาจารย์ที่ปรึกษา + สิทธิ์ canAdmin + ประจำรุ่น]
    AdminModule --> ManageStd[👨‍🎓 จัดการนักศึกษา CRUD + CSV + ใบตรวจจบ + เข้าใช้แทน]
    AdminModule --> ManagePet[📑 รายการคำร้องวิชาการ + ดูไฟล์ PDF + อนุมัติ/ปฏิเสธ]
    AdminModule --> IngestDoc[🧠 จัดการคลังความรู้ RAG PGVector]
    AdminModule --> ManageFaq[❓ จัดการ FAQ + CSV + ทดสอบจับคู่]
    AdminModule --> ChatInsights[📈 ประวัติและสถิติการใช้งานแชท + สิทธิ์ดูประวัติ]

    AdvisorModule --> AdvDash[📋 แดชบอร์ดสรุปนักศึกษาในที่ปรึกษา + กลุ่มเสี่ยง]
    AdvisorModule --> AdvList[👥 นักศึกษาในที่ปรึกษา + ประวัติ/Advising Notes + CSV + เข้าใช้แทน]
    AdvisorModule --> AdvCourses[📚 จัดการรายวิชาที่สอน + รายชื่อ Sec + ส่งเกรด + ประกาศสอบ]

    StudentModule --> Biblio[📋 ประวัตินักศึกษา + Avatar + แก้ไขข้อมูล + สายอาชีพ]
    StudentModule --> Timetable[📅 ตารางเรียน/สอบ + ลงทะเบียนเรียนด้วยตนเอง]
    StudentModule --> Finance[💰 การเงินและทุนการศึกษา]
    StudentModule --> Grades[📊 ผลการเรียนรายภาคเรียน + GPA/GPAX]
    StudentModule --> Grad[🎓 ตรวจสอบจบ 8 เทอม + สายอาชีพบัณฑิต]
    StudentModule --> Act[⚡ กิจกรรม 17 ด้าน + ลงทะเบียนกิจกรรม]
    StudentModule --> Pet[📝 ยื่นคำร้องวิชาการ + แนบไฟล์ PDF]

    StudentModule -.-> Chatbot[🤖 BSRU CS AI Chatbot + Notifications]
    AdvisorModule -.-> Chatbot
    AdminModule -.-> Chatbot
```

### 4.1 บทบาทนักศึกษา (Student Role)
เข้าสู่ระบบด้วย Username: `student` (ใน dev profile) หรือรหัสนักศึกษา 10 หลัก

1. **ประวัตินักศึกษา (`#mod-bibliography` — `js/roles/student/profile.js`)**:
   - แสดงข้อมูลส่วนตัว, รหัสนักศึกษา, ชั้นปี, อาจารย์ที่ปรึกษา, GPA/หน่วยกิตสะสม
   - อัปโหลดรูปโปรไฟล์ Avatar (ซิงค์กับ Topbar), แก้ไขข้อมูลส่วนตัว (จัดรูปแบบชื่อภาษาอังกฤษเป็น Title Case อัตโนมัติ) และบันทึกข้อมูลสายอาชีพบัณฑิต
2. **ตารางเรียน/สอบ (`#mod-timetable` — `js/roles/student/timetableView.js`)**:
   - ตารางเรียนแบบ Matrix Grid (Desktop) และ Agenda (Mobile)
   - **ลงทะเบียนเรียนด้วยตนเอง (Self-Registration)** ในช่วงที่แอดมินเปิดให้ลงทะเบียน พร้อมแนะนำรายวิชาที่เคยเปิด, ตรวจวิชา/Sec ซ้ำ และป้องกันเวลาเรียนชนกันอัตโนมัติ
   - แสดงตารางสอบที่อาจารย์ผู้สอนประกาศ
3. **การเงิน/ทุนการศึกษา (`#mod-finance` — `js/roles/student.js`)**:
   - แสดงยอดค้างชำระ, ยอดชำระแล้ว, ข้อมูลทุน กยศ. และประวัติการชำระเงินรายภาคเรียน
4. **ผลการเรียน (`#mod-grades` — `js/roles/student/gradesView.js`)**:
   - ดูผลการเรียนแยกตามภาคเรียน, GPA รายเทอม และ GPAX สะสม (รวมเกรดจากวิชาที่อาจารย์ส่งและแอดมินประกาศผลแล้ว)
5. **ตรวจสอบจบ (`#mod-graduation` — `js/roles/student/graduationView.js`)**:
   - ตรวจสอบหน่วยกิตตามโครงสร้างหลักสูตร 8 เทอม พร้อมสลับมุมมองระหว่างตารางเต็ม (Table View) และการ์ดสรุปบนมือถือ (Mobile Cards View)
6. **กิจกรรม (`#mod-activity` — `js/roles/student/activityView.js`)**:
   - ติดตามชั่วโมงจิตอาสาและเกณฑ์กิจกรรมบังคับ 17 ด้านของ BSRU พร้อมฟอร์มลงทะเบียนกิจกรรม
7. **ยื่นคำร้องวิชาการ (`#mod-petitions` — `js/roles/student/petitionsView.js`)**:
   - ยื่นคำร้องและแนบไฟล์ PDF (ไม่เกิน 5MB) พร้อมติดตามสถานะและความเห็นตอบกลับ

### 4.2 บทบาทอาจารย์ที่ปรึกษาและผู้สอน (Advisor Role)
เข้าสู่ระบบด้วย Username: `advisor` (= `ADV-01`) หรือรหัสประจำตัวอาจารย์ (เช่น `ADV-01` ถึง `ADV-07`)

1. **แดชบอร์ดอาจารย์ (`#mod-advisor-dashboard` — `js/roles/advisor/dashboard.js`)**: สรุปจำนวนนักศึกษาในที่ปรึกษา, กราฟสัดส่วนสถานะ และการ์ดแจ้งเตือนกลุ่มเสี่ยง (Retire / Fail / Drop)
2. **นักศึกษาในที่ปรึกษา (`#mod-my-advisees` — `js/roles/advisor/advisees.js`, `risk.js`, `history.js`)**: กรองตามรุ่น/ค้นหา, ดูประวัติและบันทึกการให้คำปรึกษา (Advising Notes), ให้ AI วิเคราะห์ความเสี่ยงรายบุคคล, Import CSV, เพิ่ม/ลบนักศึกษาจำลอง และกด **"เข้าใช้แทน"** เพื่อดูมุมมองนักศึกษา
3. **จัดการรายวิชา & ประกาศสอบ (`#mod-advisor-courses` — `js/roles/advisor/courses.js`, `sectionRoster.js`, `gradeEditor.js`)**: สร้าง/แก้ไข Section ที่สอน, ดูรายชื่อนักศึกษาใน Sec, บันทึกและส่งเกรดภายในกำหนดส่ง และประกาศตารางสอบ
4. **สลับโหมดผู้ดูแลระบบ**: สำหรับอาจารย์ที่ได้รับสิทธิ์ `canAdmin = true`

### 4.3 บทบาทผู้ดูแลระบบ (Admin Role)
เข้าสู่ระบบด้วย Username: `admin`

1. **แดชบอร์ดผู้ดูแล (`#mod-admin-dashboard` — `js/roles/admin/dashboard.js` + การ์ดจัดการ)**:
   - ตัวกรองรุ่น/ช่วงปี (ทั้งหมด, 4 ปีล่าสุด, เลือกรุ่นเดี่ยว, Multi-Select Chips), Stat Cards, Status Donut Chart, Career Distribution List และ Year-over-Year Analytics (GPA Trend, Status Stacked Bar, Career Shift Matrix) + Export Career CSV
   - การ์ดจัดการบนแดชบอร์ด (พับ/กางได้ผ่าน `collapsibleCard.js`): เปิด/ปิดช่วงลงทะเบียน (`registrationPeriods.js`), บันทึกการลงทะเบียนเรียน (`registrationLog.js`), จัดการ Section รายวิชา (`sections.js`) และกำหนดวันส่ง/ประกาศผลเกรด (`grades.js`)
2. **จัดการอาจารย์ที่ปรึกษา (`#mod-manage-advisors` — `js/roles/admin/advisors.js`)**: CRUD อาจารย์, กำหนดสิทธิ์ `canAdmin` และกำหนดอาจารย์ที่ปรึกษาประจำรุ่น
3. **จัดการนักศึกษา (`#mod-manage-students` — `js/roles/admin/students.js`, `graduationAudit.js`)**: กรองรุ่น/ค้นหา/แบ่งหน้า, CRUD, ตรวจเลขบัตรประชาชน 13 หลัก, รีเซ็ตรหัสผ่าน, เปลี่ยน Sec, Import/Export CSV, จัดการ JSON ตรวจสอบจบ และ Impersonation
4. **รายการคำร้องวิชาการ (`#mod-manage-petitions` — `js/roles/admin/petitions.js`)**: กรองตามรุ่น/ประเภท/สถานะ, แบ่งหน้า, ดูไฟล์ PDF แนบ และพิจารณาอนุมัติ/ปฏิเสธ
5. **จัดการคลังความรู้ AI (`#mod-manage-knowledge` — `js/roles/admin/knowledge.js`)**: นำเข้าเอกสาร/ข้อความลง PGVector และดู/ลบเอกสารในคลังความรู้
6. **คำถามที่พบบ่อย (`#mod-manage-faq` — `js/roles/admin/faq.js`)**: CRUD, เปิด/ปิดใช้งาน, โหมดตอบตรงคำ (Exact Answer), ทดสอบจับคู่คำถาม และ Import/Export CSV
7. **ประวัติและสถิติการใช้งาน (`#mod-chat-insights` — `js/roles/admin/chatInsights.js`)**: สถิติปริมาณแชท, คำถามยอดฮิต/คำถามที่ตอบไม่ได้ (แปลงเป็น FAQ ได้ทันที), ผลประเมินความพึงพอใจ 3 ระดับ, กำหนดสิทธิ์ดูประวัติแชทเก่ารายบทบาท/รายบุคคล และเปิดอ่านประวัติแชททีละคน

---

## 5. สถาปัตยกรรมระบบความปลอดภัย (Spring Security 6 + JWT Layer)

ระบบรักษาความปลอดภัยถูกออกแบบตามมาตรฐาน **Stateless Token-Based Authentication**:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Frontend (Browser)
    participant Auth as AuthController (/api/auth/login)
    participant Rate as ChatRateLimitFilter
    participant Filter as JwtAuthenticationFilter
    participant API as Secured REST Endpoints
    participant DB as PostgreSQL Database

    Client->>Auth: POST /api/auth/login {username, password}
    Auth->>DB: ตรวจสอบ BCrypt Password & สถานะล็อกบัญชี (5 ครั้ง / 5 นาที)
    Auth-->>Client: 200 OK + JWT Token + mustChangePassword + canAdmin
    Note over Client: บันทึก Token ลง localStorage

    Client->>Filter: HTTP Request + Header [Authorization: Bearer <token>]
    Filter->>Filter: ตรวจสอบ Signature (HS256) และวันหมดอายุ (JwtUtil)
    Filter->>Filter: กำหนด Authentication ใน SecurityContextHolder
    Filter->>Rate: (เฉพาะ /api/chat) ตรวจ Sliding Window 15 req / 60s
    Rate->>API: ส่งต่อ Request ไปยัง Controller ตามสิทธิ์ RBAC
    API->>DB: ดำเนินการ CRUD ตามสิทธิ์ของ CurrentUser
    API-->>Client: ส่งคืนผลลัพธ์ JSON
```

### การตั้งค่าความปลอดภัยใน [`SecurityConfig.java`](../src/main/java/com/bsru/studentportal/config/SecurityConfig.java)
- **CSRF & Session**: ปิด CSRF และใช้ `SessionCreationPolicy.STATELESS`
- **JWT Secret**: อ่านจาก `JWT_SECRET` (อย่างน้อย 32 bytes / 256-bit) ไม่มีค่า default ในโค้ด หากไม่ตั้งค่าแอปจะไม่ยอม start
- **CORS**: อนุญาต origins จาก `APP_CORS_ORIGINS` (หากเว้นว่างจะอนุญาตเฉพาะ `localhost`, `127.0.0.1` และ LAN ภายใน)
- **Endpoint Authorization**:
  - **Permit All**: `/api/auth/**`, `/api/health`, `/api/chat/**`, `/api/forms/**`, `/api/uploads/forms/**`, `/api/activities/criteria`, `/error`
  - **Admin Only (`ROLE_ADMIN`)**: `/api/admin/**` (รวมถึง endpoint ฝั่งจัดการนักศึกษา/อาจารย์/เกรดที่ตรวจสิทธิ์เพิ่มเติมใน Controller/Service)
  - **Authenticated**: endpoint อื่น ๆ ทั้งหมดต้องแนบ JWT และตรวจสอบขอบเขตสิทธิ์ตาม `CurrentUser`
- **Rate Limiting**: [`ChatRateLimitFilter.java`](../src/main/java/com/bsru/studentportal/security/ChatRateLimitFilter.java) จำกัดการเรียก `POST /api/chat` ไม่เกิน 15 ครั้งภายในหน้าต่างเวลา 60 วินาที

---

## 6. สถาปัตยกรรมปัญญาประดิษฐ์และ Hybrid AI/RAG Pipeline

ระบบ AI Assistant ถูกพัฒนาขึ้นด้วย **LangChain4j 0.35.0** ผสาน **Bigram FAQ Matcher**, **PGVector RAG**, **Role-Scoped Database Tools** และ **Google Gemini (`gemini-3.5-flash-lite`)**:

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน (Student / Advisor / Admin / Guest)
    participant Chat as ChatController (/api/chat)
    participant Faq as FaqService (Bigram Matcher)
    participant AI as ChatbotService (@AiService)
    participant Tools as @Tools (Student / Advisor / Teaching)
    participant Retriever as ContentRetriever (PGVector)
    participant Gemini as Google Gemini 3.5 Flash Lite

    User->>Chat: POST /api/chat {message}
    Chat->>Faq: ตรวจจับคู่ FAQ (Bigram Similarity)
    alt ตรงกับ FAQ แบบ exactAnswer
        Faq-->>Chat: ส่งคำตอบจาก FAQ ทันที
    else ส่งเข้า AI Pipeline
        Chat->>AI: เรียก ChatbotService (memoryId แยกตาม userKey จาก JWT)
        AI->>Retriever: ค้นหาเอกสารจาก bsru_embeddings (Top 3, minScore >= 0.5)
        AI->>Tools: ดึงข้อมูลสดจาก DB ตามสิทธิ์ (เกรด, ตารางเรียน, กลุ่มเสี่ยง ฯลฯ)
        AI->>Gemini: System Prompt + FAQ ref + RAG Context + Tool Results + Memory (20 msgs)
        Gemini-->>AI: คำตอบภาษาไทยพร้อมข้อมูลอ้างอิง/แบบฟอร์ม
        AI-->>Chat: ส่งคำตอบ + บันทึก ChatLogEntry
    end
    Chat-->>User: 200 OK + attachments (ถ้ามีแบบฟอร์ม PDF)
```

### องค์ประกอบสำคัญใน [`AiConfig.java`](../src/main/java/com/bsru/studentportal/config/AiConfig.java) และแพ็กเกจ `ai/`
1. **ChatLanguageModel**: `GoogleAiGeminiChatModel` (Default: `gemini-3.5-flash-lite`, Temperature `0.2`, `maxOutputTokens: 8192`, Timeout `60s`, `maxRetries: 3`)
2. **EmbeddingModel**: `GoogleAiEmbeddingModel` (`gemini-embedding-001`, `outputDimensionality: 768`)
3. **EmbeddingStore & Retriever**: `PgVectorEmbeddingStore` (`bsru_embeddings`) + `EmbeddingStoreContentRetriever` (`maxResults: 3`, `minScore: 0.5`)
4. **FreshToolDataChatMemoryStore**: เก็บข้อความถาม-ตอบย้อนหลังสูงสุด 20 ข้อความต่อ `memoryId` แต่ซ่อนผลลัพธ์ `@Tool` ของรอบก่อนหน้า เพื่อบังคับให้ AI เรียกดูข้อมูลล่าสุดจากฐานข้อมูลทุกครั้ง (ป้องกันการตอบจากเกรด/ห้องเรียนเก่าที่ถูกแก้ไขแล้ว)
5. **Role-Scoped Tools**:
   - `StudentRecordTools`: ข้อมูลผลการเรียน, ตรวจสอบจบ, ตารางเรียน, คำร้อง, แบบฟอร์ม PDF ของนักศึกษาที่ล็อกอิน
   - `AdvisorTools`: ข้อมูลและกลุ่มเสี่ยงเฉพาะนักศึกษาในที่ปรึกษาของอาจารย์คนนั้น
   - `TeachingTools`: ข้อมูลลงทะเบียน, Sec และเกรดเฉพาะรายวิชา/Section ที่อาจารย์คนนั้นสอน
6. **Fallback Mode**: หากไม่ได้ตั้ง `GEMINI_API_KEY` หรือเรียก API ไม่สำเร็จ ระบบสลับไปใช้ Smart Local Fallback เพื่อตอบข้อมูลพื้นฐานและแบบฟอร์มคำร้องได้ต่อเนื่อง

---

## 7. รายการ REST API Endpoints หลัก (REST API Reference)

| กลุ่มงาน (Controller) | Endpoints หลัก | สิทธิ์และหน้าที่โดยย่อ |
|---|---|---|
| **Auth** (`AuthController`) | `GET /api/auth/config`, `POST /api/auth/login`, `POST /api/auth/change-password` | ตรวจ config หน้า login, เข้าสู่ระบบรับ JWT, เปลี่ยนรหัสผ่าน |
| **Core Portal** (`ApiController`) | `GET /api/health`, `GET /api/students/**`, `PATCH /api/students/{id}/career`, `GET/POST/PUT/DELETE /api/advisors/**`, `PUT /api/advisors/{id}/admin-privilege`, `GET/POST /api/petitions`, `PATCH /api/petitions/{id}/status` | Health check, ข้อมูลนักศึกษา/เกรด/ตรวจสอบจบ, จัดการอาจารย์และสิทธิ์ `canAdmin`, จัดการคำร้องวิชาการและสายอาชีพ |
| **Student Admin** (`StudentAdminController`) | `POST/PUT/DELETE /api/students`, `PUT /api/students/{id}/profile`, `GET /api/students/{id}/national-id`, `POST /api/students/{id}/reset-password`, `POST /api/students/import-csv`, `GET /api/students/export-csv` | CRUD นักศึกษา, แก้ไขโปรไฟล์ตนเอง, ดูเลขบัตร (Admin), รีเซ็ตรหัสผ่าน, Import/Export CSV |
| **Advisor & Cohort** (`AdvisorController`, `CohortAdvisorController`) | `GET/POST/DELETE /api/advisors/me/advisees/**`, `POST /api/advisors/me/advisees/import-csv`, `GET/POST/DELETE .../notes/**`, `GET/PUT /api/cohort-advisors/**` | จัดการนักศึกษาในที่ปรึกษา, บันทึกการให้คำปรึกษา, นักศึกษาจำลอง, กำหนดอาจารย์ประจำรุ่น |
| **Timetable & Registration** (`TimetableController`) | `GET /api/students/{id}/timetable`, `POST .../enrollments`, `POST .../self-registration`, `POST .../registration/check`, `GET/POST/PUT/DELETE /api/sections/**`, `GET/PUT /api/registration-periods`, `GET /api/enrollments` | ตารางเรียน, ลงทะเบียนด้วยตนเอง, ตรวจเวลาชน, จัดการ Section, เปิด/ปิดช่วงลงทะเบียน |
| **Grade Entry** (`GradeEntryController`) | `GET/PUT /api/sections/{sectionId}/grades`, `POST /api/sections/{sectionId}/grades/submit`, `GET/PUT /api/grade-schedules` | อาจารย์กรอก/ส่งเกรดราย Section และ Admin ตั้งกำหนดส่ง/ประกาศผลเกรด |
| **Activities** (`ActivityController`) | `GET /api/activities/criteria`, `GET/POST/DELETE /api/students/{id}/activities/**`, `PUT /api/students/{id}/activity` | เกณฑ์กิจกรรม 17 ด้าน, ลงทะเบียน/ลบกิจกรรม และ sync ความคืบหน้าตรวจสอบจบ |
| **Files & Forms** (`PetitionFileController`, `AcademicFormController`) | `POST/GET /api/petitions/{id}/attachment`, `GET /api/forms`, `GET /api/forms/{fileName}` | อัปโหลด/ดาวน์โหลด PDF แนบคำร้อง (<= 5MB) และดาวน์โหลดแบบฟอร์มทางการ 16 ฉบับ |
| **Notifications** (`NotificationController`) | `GET /api/notifications`, `PATCH /api/notifications/{id}/read`, `POST /api/notifications/read-all` | ศูนย์แจ้งเตือนแบบเรียลไทม์ |
| **Chatbot** (`ChatController`) | `POST /api/chat`, `GET/DELETE /api/chat/history`, `GET /api/chat/archive/**`, `POST /api/chat/satisfaction` | สนทนา AI, ล้าง/ดูประวัติแชท, ตรวจสิทธิ์ดูแชทเก่า, บันทึกความพึงพอใจ |
| **Admin AI & Insights** (`KnowledgeController`, `FaqAdminController`, `ChatInsightsAdminController`) | `GET/POST/DELETE /api/admin/knowledge/**`, `GET/POST/PUT/DELETE /api/admin/faqs/**`, `GET /api/admin/faqs/test`, `GET/POST .../export\|import`, `GET/PUT /api/admin/chat-insights/**` | จัดการคลังความรู้ PGVector, จัดการ FAQ + CSV + ทดสอบจับคู่, ดูสถิติแชท/ประวัติรายคน และกำหนดสิทธิ์ดูแชทเก่า |

---

## 8. โครงสร้างฐานข้อมูล (Database Tables & JPA Entities)

ระบบใช้ PostgreSQL 16 ร่วมกับ `pgvector` โดย Hibernate (`spring.jpa.hibernate.ddl-auto=update`) สร้างและดูแลตารางทั้งหมด **22 ตาราง** จากแพ็กเกจ `model/` ร่วมกับตาราง Vector Store:

| กลุ่มข้อมูล | ชื่อตาราง (Table Name) | หน้าที่หลัก |
|---|---|---|
| **บัญชีและความปลอดภัย** | `user_accounts` | บัญชีเข้าสู่ระบบ (BCrypt password, role, failedAttempts, lockedUntil, mustChangePassword) |
| **นักศึกษาและอาจารย์** | `students`, `advisors`, `cohort_advisors`, `advising_notes` | ข้อมูลนักศึกษา/สายอาชีพ/เลขบัตรประชาชน, อาจารย์ (`can_admin`), อาจารย์ประจำรุ่น, บันทึกการให้คำปรึกษา |
| **การเรียนและการลงทะเบียน** | `class_sections`, `section_enrollments`, `registration_periods` | รายวิชา/Sec/เวลาเรียน/ผู้สอน, การลงทะเบียนราย Section, ช่วงเวลาเปิด-ปิดลงทะเบียน |
| **ผลการเรียนและจบการศึกษา** | `course_grades`, `instructor_grades`, `course_grade_schedules`, `section_grade_submissions`, `graduation_audits`, `graduation_progress` | เกรดรายวิชาที่ประกาศแล้ว, เกรดที่อาจารย์กรอก, ตารางกำหนดส่ง/ปล่อยเกรด, สถานะส่งเกรด, ใบตรวจจบ JSON, ความคืบหน้าหน่วยกิต |
| **กิจกรรม คำร้อง และแจ้งเตือน** | `student_activities`, `academic_petitions`, `notifications` | ประวัติกิจกรรม 17 ด้าน, คำร้องวิชาการและไฟล์แนบ, การแจ้งเตือนผู้ใช้ |
| **AI Chatbot & Analytics** | `faq_entries`, `chat_history_entries`, `chat_log_entries`, `chat_history_access`, `satisfaction_ratings`, `bsru_embeddings` | คลัง FAQ, ประวัติแชทเซสชันปัจจุบัน, ประวัติแชทถาวร, สิทธิ์ดูแชทเก่า, ความพึงพอใจ 3 ระดับ, Vector Embeddings 768 มิติ |

---

## 9. ข้อมูลการทดสอบระบบ (Credentials & Automated Tests)

| บทบาท (Role) | Username สำหรับ Login | รหัสผ่าน (Password) | สิทธิ์ระบบ (JWT Role) |
|---|---|---|---|
| **Admin** | `admin` | `password` | `ROLE_ADMIN` |
| **Advisor** | `advisor` (= `ADV-01`) หรือ `ADV-01` ถึง `ADV-07` | `password` | `ROLE_ADVISOR` |
| **Student** | `student` (= `6621207042`) หรือ `6621207015`, `6721207088`, `6721207120`, `6821207003` | `password` | `ROLE_STUDENT` |

- **ชุดทดสอบอัตโนมัติ**:
  - Backend: `./mvnw -B test` (JUnit 5 / MockMvc 29 ไฟล์ใน `src/test/java/`)
  - Frontend Static Check: `node tests/test-wp7-frontend.mjs`
  - E2E & Chatbot Evaluation: `tests/test-e2e.mjs`, `tests/test-e2e-api.ps1`, `tests/test-chatbot.ps1`

---

## 10. ขั้นตอนการติดตั้งและรันระบบ (Quickstart & Deployment)

### วิธีที่ 1 — รันทั้งระบบด้วย Docker Compose (แนะนำ)
```powershell
copy .env.example .env
# ตั้งค่า SPRING_DATASOURCE_PASSWORD, JWT_SECRET (อย่างน้อย 32 ตัวอักษร) และ GEMINI_API_KEY (ถ้าต้องการใช้ AI จริง)
docker compose up -d --build
```
- Frontend (Nginx): `http://localhost:3000`
- Backend API: `http://localhost:8080`
- PostgreSQL + pgvector: `localhost:5432`
- *หมายเหตุ*: หากอัปเดตโค้ดบนฐานข้อมูล Docker เดิมที่มีข้อมูลอยู่แล้ว ให้รันสคริปต์ใน `database/migrations/` ตามลำดับก่อนรีสตาร์ท Backend

### วิธีที่ 2 — รันพัฒนาบนเครื่อง (Docker DB + Local Backend + XAMPP)
1. สตาร์ทฐานข้อมูล PostgreSQL + pgvector:
   ```powershell
   docker compose up -d database
   ```
2. สตาร์ท Spring Boot Backend (Port 8080, Profile `dev`):
   ```powershell
   .\start-backend.ps1
   ```
   *(หรือดับเบิลคลิก `start-backend.bat`)*
3. เปิด Apache ใน **XAMPP Control Panel** แล้วเข้าเว็บผ่าน `http://localhost/ChatbotCSBSRU/` (ห้ามเปิด `index.html` ผ่าน `file:///` เนื่องจากข้อจำกัด CORS ของ ES6 Modules)

### การหยุดระบบ (Shutdown)
- **Docker ทั้งชุด / Database**: `docker compose down` (เติม `-v` เฉพาะเมื่อต้องการล้างฐานข้อมูลใหม่ทั้งหมด)
- **Local Backend**: กด `Ctrl + C` ใน Terminal ที่รันอยู่
- **XAMPP**: กด **Stop** ที่โมดูล **Apache**
