# 🏫 SatitSchool - ระบบบริหารจัดการสารสนเทศโรงเรียนสาธิต (School Management System)

[![PHP](https://img.shields.io/badge/PHP-7.4%2B%20%7C%208.x-777BB4?style=flat&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 1. System Overview (ภาพรวมระบบ)

**SatitSchool** คือระบบบริหารจัดการสารสนเทศสถานศึกษา (School Information Management System) แบบครบวงจร พัฒนาขึ้นด้วยภาษา **PHP (PDO)** ร่วมกับ **MySQL Database** 

### 🎯 ปัญหาที่ระบบนี้เข้ามาแก้ไข (Problem Statement)
ในโรงเรียนหรือสถานศึกษาทั่วไป การจัดการข้อมูลนักเรียน การจัดตารางเรียน-ตารางสอน การตัดเกรด และการเช็คชื่อเข้าเรียน มักประสบปัญหาดังนี้:
1. **การกระจัดกระจายของข้อมูล**: ข้อมูลนักเรียนและครูเก็บแยกกันในไฟล์ Excel/กระดาษ ทำให้ค้นหาและอัปเดตยาก
2. **ความยุ่งยากในการจัดตารางเรียน**: เกิดปัญหาตารางสอนชนกันระหว่างครูผู้สอนหรือห้องเรียน
3. **ความล่าช้าในการประมวลผลเกรด**: ครูต้องคำนวณคะแนนเก็บและคะแนนสอบด้วยตนเอง ส่งผลให้เกิดข้อผิดพลาด
4. **ขาดการเข้าถึงข้อมูลแบบเรียลไทม์**: นักเรียนและผู้ปกครองไม่สามารถตรวจสอบผลการเรียน หรือเวลาเรียนย้อนหลังได้ทันที

**SatitSchool** ถูกออกแบบมาเพื่อรวมศูนย์ข้อมูล (Centralized Database) พร้อมระบบควบคุมสิทธิ์ตามบทบาท (Role-Based Access Control - RBAC) ทำให้การบริหารจัดการโรงเรียนเป็นไปอย่างถูกต้อง รวดเร็ว ปลอดภัย และตรวจสอบได้

---

## 🚀 2. Key Features (ฟังก์ชันการทำงานหลัก)

ระบบถูกแบ่งตามระดับสิทธิ์ของผู้ใช้งาน (RBAC) เป็น 3 สิทธิ์หลัก:

### 👑 ผู้ดูแลระบบ (System Administrator)
- **ระบบจัดการผู้ใช้งาน (User & Role Management)**: เพิ่ม แก้ไข ระงับสิทธิ์ บัญชีผู้ใช้ (Admin, Teacher, Student)
- **ระบบจัดการข้อมูลครู (Teacher Management)**: จัดการข้อมูลประวัติ รหัสประจำตัวครู สังกัดหมวดวิชา และรูปโปรไฟล์
- **ระบบจัดการข้อมูลนักเรียน (Student Management)**: จัดการข้อมูลนักเรียน รหัสนักเรียน เลขที่ และการจัดเข้าห้องเรียน
- **ระบบจัดการห้องเรียนและระดับชั้น (Classroom Management)**: กำหนดระดับชั้น (ม.1 - ม.6) อาคาร ชั้น และอาจารย์ที่ปรึกษา
- **ระบบจัดตารางเรียน/ตารางสอน (Schedule Management)**: จัดตารางเรียนรายสัปดาห์ (วัน/เวลา/วิชา/ห้อง/ครูผู้สอน) พร้อมระบบตรวจจับตารางชนกัน
- **ระบบจัดการรายวิชา (Subject Management)**: กำหนดรหัสวิชา ชื่อวิชา หน่วยกิต และคำอธิบายรายวิชา

### 👨‍🏫 ครูผู้สอน (Teacher)
- **ระบบตัดเกรดและบันทึกผลการเรียน (Grading System)**: บันทึกคะแนนเก็บ/คะแนนสอบ คำนวณเกรดเฉลี่ยอัตโนมัติ
- **ระบบเช็คชื่อเข้าเรียน (Attendance Tracking)**: บันทึกการมาเรียน (มา, สาย, ขาด, ลา) รายวัน/รายวิชา
- **ตารางสอนส่วนตัว (My Teaching Schedule)**: ตรวจสอบตารางสอนประจำสัปดาห์ของตนเอง

### 🎓 นักเรียน (Student)
- **ตรวจสอบผลการเรียน (My Grades)**: ดูผลการเรียน คะแนนสอบ และเกรดเฉลี่ยรายวิชา
- **ตรวจสอบตารางเรียน (My Schedule)**: ดูตารางเรียนประจำสัปดาห์ วิชา และห้องเรียน
- **ตรวจสอบเวลาเรียน (My Attendance)**: ตรวจสอบประวัติการเข้าเรียน สถิติการมาเรียน สาย ขาด ลา

---

## 📐 3. System Architecture & Diagrams (แผนภาพสถาปัตยกรรมและออกแบบระบบ)

### 🏗️ สถาปัตยกรรมระบบ (System Architecture)

```mermaid
graph TD
    Client[Web Browser Client\nHTML5 / Vanilla CSS / JavaScript]
    
    subgraph Web Server Application
        Auth[RBAC Auth System\ncheck_auth.php / check_role.php]
        AdminMod[Admin Modules\nStudents / Teachers / Schedules]
        TeacherMod[Teacher Modules\nGrading / Attendance]
        StudentMod[Student Modules\nMy Grades / My Schedule]
        PDO[PHP PDO Database Interface\nincludes/db.php]
    end

    DB[(MySQL Database\nsatitschool)]

    Client <-->|HTTP / HTTPS| Auth
    Auth --> AdminMod
    Auth --> TeacherMod
    Auth --> StudentMod
    AdminMod <--> PDO
    TeacherMod <--> PDO
    StudentMod <--> PDO
    PDO <-->|Prepared Statements| DB
```

---

### 🗄️ แผนภาพความสัมพันธ์ข้อมูล (Entity-Relationship Diagram - ERD)

```mermaid
erDiagram
    ROLES ||--o{ USERS : "has role"
    USERS ||--o| TEACHERS : "profiles"
    USERS ||--o| STUDENTS : "profiles"
    GRADES ||--o{ CLASSROOMS : "contains"
    ACADEMIC_YEARS ||--o{ CLASSROOMS : "valid in"
    TEACHERS ||--o{ CLASSROOMS : "advises"
    STUDENTS ||--o{ STUDENT_CLASSROOMS : "enrolled in"
    CLASSROOMS ||--o{ STUDENT_CLASSROOMS : "has students"
    CLASSROOMS ||--o{ SCHEDULES : "scheduled for"
    SUBJECTS ||--o{ SCHEDULES : "taught in"
    TEACHERS ||--o{ SCHEDULES : "teaches"
    STUDENTS ||--o{ ACADEMIC_RECORDS : "evaluates"
    SUBJECTS ||--o{ ACADEMIC_RECORDS : "graded in"
    STUDENTS ||--o{ ATTENDANCES : "records"
    SCHEDULES ||--o{ ATTENDANCES : "attached to"

    USERS {
        int id PK
        string username UK
        string password_hash
        int role_id FK
        enum status
    }
    TEACHERS {
        int id PK
        int user_id FK
        string teacher_code UK
        string first_name
        string last_name
        string department
    }
    STUDENTS {
        int id PK
        int user_id FK
        string student_code UK
        string first_name
        string last_name
    }
    CLASSROOMS {
        int id PK
        int grade_id FK
        string room_name
        string building
        int advisor_id FK
    }
    SCHEDULES {
        int id PK
        int classroom_id FK
        int subject_id FK
        int teacher_id FK
        enum day_of_week
        time start_time
        time end_time
    }
```

---

### 🔄 แผนภาพการทำงานระบบ (System Workflow / Use Case Overview)

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน (Admin/Teacher/Student)
    participant UI as หน้าเว็บ (Frontend)
    participant Server as PHP Engine & RBAC
    participant DB as Database (MySQL)

    User->>UI: ป้อน Username & Password
    UI->>Server: ส่งข้อมูลเข้าสู่ระบบ (process_login.php)
    Server->>DB: ตรวจสอบข้อมูลในตาราง users
    DB-->>Server: คืนค่า User Object & role_id
    Server-->>UI: กำหนด Session & Redirect ตาม Role
    
    alt Role: Admin
        UI-->>User: แสดง Admin Dashboard (จัดการครู, นักเรียน, ตารางเรียน)
    else Role: Teacher
        UI-->>User: แสดง Teacher Dashboard (บันทึกเกรด, เช็คชื่อ)
    else Role: Student
        UI-->>User: แสดง Student Portal (ดูเกรด, ดูตารางเรียน)
    end
```

---

## 🛠️ 4. Tech Stack (เทคโนโลยีที่ใช้)

- **Backend**: PHP 7.4+ / 8.x (ใช้ **PDO** ป้องกัน SQL Injection 100%)
- **Database**: MySQL 8.0 / MariaDB (InnoDB Engine, Foreign Key Constraints)
- **Frontend**: HTML5, Vanilla CSS3 (Custom Design System, Flexbox/Grid Layout), JavaScript (ES6)
- **Web Server**: Apache (XAMPP / Nginx Supported)

---

## 💾 5. Database Installation & Setup Guide (วิธีการติดตั้งฐานข้อมูล)

สามารถติดตั้งฐานข้อมูลได้ 2 วิธีตามความสะดวก:

### 🔹 วิธีที่ 1: ติดตั้งผ่าน Command Line / Command Prompt (แนะนำสำหรับ Developer)

1. เปิด XAMPP Control Panel และกด **Start** ที่ **Apache** และ **MySQL**
2. เปิด Terminal / Command Prompt ในโฟลเดอร์โปรเจกต์ แล้วรันคำสั่งนำเข้า Schema:
   ```bash
   mysql -u root < database_schema.sql
   ```
3. สั่งสร้างข้อมูลตัวอย่าง (10 ครู, 60 นักเรียน, ตารางเรียน, เกรด, เช็คชื่อ):
   ```bash
   php seed_data.php
   ```

---

### 🔹 วิธีที่ 2: ติดตั้งผ่าน phpMyAdmin (ผ่าน Web Browser)

1. เปิด XAMPP Control Panel แล้วกดเปิด **MySQL -> Admin** (หรือเข้าผ่าน URL: `http://localhost/phpmyadmin`)
2. คลิกเมนู **SQL** ด้านบน แล้ววางคำสั่ง หรือ คลิกแท็บ **Import (นำเข้า)**
3. เลือกไฟล์ `database_schema.sql` จากโฟลเดอร์โปรเจกต์ แล้วกด **Go (ดำเนินการ)**
4. เมื่อสร้าง Database เสร็จเรียบร้อย ให้เปิด Browser ไปที่ URL:
   ```text
   http://localhost/satitschool/seed_data.php
   ```
   ระบบจะแสดงข้อความ `Data Refreshed Successfully!` หมายความว่าติดตั้งข้อมูลเรียบร้อยแล้ว

---

## 🔑 6. Test Accounts (บัญชีทดสอบระบบ)

หลังจากการรัน `seed_data.php` คุณสามารถทดลองเข้าสู่ระบบด้วยบัญชีต่างๆ ดังนี้:

| สิทธิ์การใช้งาน (Role) | Username | Password | รายละเอียด |
| :--- | :--- | :--- | :--- |
| **Admin (ผู้ดูแลระบบ)** | `admin` | `admin123` | สิทธิ์สูงสุด จัดการข้อมูลทั้งหมด |
| **Teacher (ครูผู้สอน)** | `T1001` - `T1010` | `123456` | ตัวอย่าง: `T1001` (ครูประจำวิชา) |
| **Student (นักเรียน)** | `student001` - `student060` | `123456` | ตัวอย่าง: `student001` (นักเรียน ม.1/1) |

---

## 📝 7. Directory Structure (โครงสร้างไฟล์ในโปรเจกต์)

```text
satitschool/
├── api/                   # RESTful APIs สำหรับดึงข้อมูลด่วน
├── css/                   # Stylesheets
├── includes/              # ไฟล์ส่วนกลาง (db.php, check_auth.php, header, footer)
├── js/                    # Client-side JavaScript Scripts
├── uploads/               # โฟลเดอร์เก็บรูปภาพโปรไฟล์ครู/นักเรียน
├── academic_records.php   # ระบบจัดการผลการเรียน
├── attendance.php         # ระบบบันทึกเวลาเรียน
├── classrooms.php         # ระบบจัดการห้องเรียน
├── database_schema.sql    # ไฟล์โครงสร้าง SQL ฐานข้อมูล
├── index.php              # หน้า Dashboard หลัก
├── login.php              # หน้าเข้าสู่ระบบ
├── my_grades.php          # หน้าดูผลการเรียน (นักเรียน)
├── my_schedule.php        # หน้าดูตารางเรียน (นักเรียน)
├── schedules.php          # ระบบจัดตารางเรียน
├── seed_data.php          # Script สร้างข้อมูลจำลองอัตโนมัติ
├── students.php           # ระบบจัดการนักเรียน
├── subjects.php           # ระบบจัดการวิชาเรียน
├── teachers.php           # ระบบจัดการครูผู้สอน
└── README.md              # เอกสารอธิบายโปรเจกต์
```

---
Developed with ❤️ for Satit School Information System Demonstration.
