# School Management System (SMS) - Architecture & Design Document

## 1. Project Overview
A comprehensive School Management System designed for Indian schools (Classes 1–12), aiming to streamline operations for Students, Teachers, Parents, and Administrators. The system prioritizes simplicity, speed, and mobile responsiveness.

## 2. Technology Stack Recommendation

### Frontend
- **Framework:** **React** (powered by **Vite**) 
  - *Reason:* Extremely fast development server, optimized production build, and a vast ecosystem.
- **Language:** **JavaScript**
- **Styling:** **Vanilla CSS**
  - *Reason:* Provides maximum control over the "Premium" and "Aesthetic" look without the bloat of frameworks. We will use modern CSS variables (Custom Properties) for theming.
- **Icons:** `lucide-react` or `react-icons` (standard, lightweight).

### Backend
- **Runtime:** **Node.js**
- **Framework:** **Express.js**
  - *Reason:* robust, scalable, and handles RESTful APIs efficiently.

### Database
- **Database:** **PostgreSQL** 
  - *Reason:* Relational data is critical for schools (Students belong to Classes, Classes have Teachers, etc.).
  - *ORM:* **Prisma** or **Sequelize** (for type-safe/easy database interaction).
  - *Alternative for Local MVP:* **SQLite** (Zero configuration, file-based).

### Authentication & Security
- **Auth:** **JWT (JSON Web Tokens)** + **Bcrypt** for password hashing.
- **RBAC:** Role-Based Access Control Middleware (Admin, Teacher, Student, Parent).

## 3. Database Schema Design (High Level)

### Core Entities
- **Users**: `id`, `username`, `password_hash`, `role` (ENUM: 'admin', 'teacher', 'student', 'parent'), `profile_completed` (boolean)
- **Profiles**: 
  - `StudentProfile`: `user_id`, `full_name`, `dob`, `admission_no`, `class_id`, `parent_id`, `address`, `blood_group`
  - `TeacherProfile`: `user_id`, `full_name`, `qualification`, `subjects` (JSON), `phone`
  - `ParentProfile`: `user_id`, `father_name`, `mother_name`, `phone_1`, `phone_2`, `email`

### Academic Structure
- **Classes**: `id`, `grade` (1-12), `section` (A, B, C), `class_teacher_id`
- **Subjects**: `id`, `name`, `code`
- **Timetable**: `class_id`, `day`, `period`, `subject_id`, `teacher_id`

### Operations
- **Attendance**: `id`, `date`, `student_id`, `status` (Present, Absent, Late, Leave), `marked_by`
- **Notices**: `id`, `title`, `content`, `audience` (All, Teachers, Parents, Class-Specific), `date_posted`
- **FeeStructure**: `class_id`, `tuition_fee`, `transport_fee`, `library_fee`, `term`
- **FeePayments**: `student_id`, `amount_paid`, `date`, `payment_mode`, `receipt_no`

### Exams & Results
- **Exams**: `id`, `name` (e.g., Half-Yearly), `start_date`, `end_date`, `class_id`
- **Marks**: `exam_id`, `student_id`, `subject_id`, `marks_obtained`, `max_marks`, `remarks`

## 4. Key Workflows

### A. Admissions (Admin)
1. Admin creates a new Student User.
2. System assigns an Admission Number.
3. Admin assigns basic details (Class, Section).
4. System generates initial credentials (sent via SMS/Email).

### B. Daily Attendance (Teacher)
1. Teacher logs in and opens "My Class".
2. UI shows a list of students with "Present" selected by default.
3. Teacher toggles "Absent" for missing students.
4. On "Submit", system updates DB and triggers SMS notification to parents of absentees.

### C. Fee Payment (Parent)
1. Parent logs in.
2. Dashboard shows "Fee Due".
3. Parent clicks "Pay Now" (Integration with Payment Gateway like Razorpay/Stripe).
4. Receipt is generated instantly.

### D. Result Generation (System/Admin)
1. Teachers enter marks for their subjects.
2. Admin clicks "Publish Results".
3. System calculates Total, Percentage, and Grade (based on CBSE/State rules).
4. Digital Report Card becomes visible on Parent/Student portal.

## 5. UI/UX Design Strategy
- **Theme:** "Clean & Intellectual" - Whitespace, readable typography (Inter/Roboto), and calming accent colors (Deep Blue for trust, Teal for growth).
- **Responsive:** Mobile-first approach. The Teacher and Parent portals must work perfectly on smartphones.
- **Dashboard:**
  - **Admin:** High-level stats (Total Fees Collected, Attendance %, New Admissions).
  - **Teacher:** Upcoming schedule, Pending attendance, Homework submission status.
  - **Parent/Student:** Notices, Homework, Fee status, Attendance graph.

## 6. Future Scalability Ideas
- **AI Attendance:** Facial recognition via classroom camera to auto-mark attendance.
- **Analytics:** Predictive modeling to identify students at risk of failing based on attendance and holistic performance.
- **Timetable Optimization:** Genetic algorithms to auto-generate conflict-free timetables for the whole school.
- **Transport Tracking:** live GPS tracking of school buses integrated into the Parent App.

---
**Status:** Design Phase Complete.
**Next Steps:** Initialize Project Structure.
