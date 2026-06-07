# University Education Management — Codebase Reference

> **Purpose:** Frontend development reference for building a React/Next.js UI on top of this Odoo 18 backend module.
> **Module:** `education_university_management` v18.0.1.0.0 by Cybrosys Technologies
> **Backend:** Odoo 18 (Python ORM, XML views, JSON-RPC + REST API)

---

## Table of Contents

1. [Tech Stack & Architecture](#1-tech-stack--architecture)
2. [Directory Structure](#2-directory-structure)
3. [Data Models (Schema)](#3-data-models-schema)
4. [API / HTTP Routes](#4-api--http-routes)
5. [Business Logic Flows](#5-business-logic-flows)
6. [Roles & Permissions](#6-roles--permissions)
7. [Status / State Machines](#7-status--state-machines)
8. [Key Relationships Diagram](#8-key-relationships-diagram)
9. [Frontend Integration Notes](#9-frontend-integration-notes)

---

## 1. Tech Stack & Architecture

| Layer | Technology |
|---|---|
| Backend framework | **Odoo 18** (Python, ORM, XML) |
| Database | PostgreSQL (via Odoo ORM) |
| HTTP API | Odoo JSON-RPC (`/web/dataset/call_kw`) + custom HTTP routes |
| Auth | Odoo session-based auth (`auth='user'`) + public routes (`auth='public'`) |
| Existing frontend | Odoo QWeb templates (server-side rendered) |
| Module dependencies | `mail`, `hr_recruitment`, `account`, `website` |

**Odoo API access from a custom frontend:**
- All model data is accessible via Odoo's JSON-RPC API at `/web/dataset/call_kw`
- Session login: `POST /web/session/authenticate`
- Model read: `call_kw` with `method: 'search_read'`
- The custom HTTP routes (controllers) are also callable directly

---

## 2. Directory Structure

```
education_university_management/
├── __manifest__.py           # Module metadata, dependencies, data files list
├── __init__.py
│
├── models/                   # All database models (Python ORM)
│   ├── university_academic_year.py
│   ├── university_course.py
│   ├── university_department.py
│   ├── university_semester.py
│   ├── university_batch.py
│   ├── university_subject.py
│   ├── university_syllabus.py
│   ├── university_faculty.py
│   ├── university_application.py
│   ├── university_student.py
│   ├── university_document_type.py
│   ├── university_document.py
│   ├── university_attendance.py
│   ├── university_attendance_line.py
│   ├── university_timetable.py
│   ├── timetable_period.py
│   ├── timetable_schedule_line.py
│   ├── university_exam_type.py
│   ├── university_exam.py
│   ├── exam_subject_line.py
│   ├── exam_valuation.py
│   ├── exam_valuation_line.py
│   ├── exam_result.py
│   ├── results_subject_line.py
│   ├── fee_category.py
│   ├── fee_type.py
│   ├── fee_structure.py
│   ├── fee_structure_line.py
│   ├── account_move.py       # Extends Odoo invoicing for fee receipts
│   ├── account_journal.py    # Extends journals with is_fee flag
│   ├── res_partner.py        # Extends partner with is_student/is_parent
│   └── reject_reason.py
│
├── controllers/              # HTTP route handlers
│   ├── education_university_management.py   # Student portal routes
│   └── education_online_application.py      # Public online admission routes
│
├── wizard/                   # Transient models (dialogs)
│   └── application_reject.py  # Reject application wizard
│
├── views/                    # XML UI definitions (Odoo backend)
│   └── *.xml                 # One file per model/menu
│
├── security/
│   ├── education_university_management_groups.xml   # Role definitions
│   └── ir.model.access.csv                          # Model-level permissions
│
└── data/
    ├── ir_sequence_data.xml          # Auto-increment sequences
    ├── mail_template_data.xml        # Email templates
    └── online_application_menu_data.xml
```

---

## 3. Data Models (Schema)

### 3.1 Academic Structure

#### `university.academic.year`
Academic year container (e.g. "2024-2025").

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Display name |
| `start_date` | Date | Required |
| `end_date` | Date | Required |
| `is_active` | Boolean | Soft-delete / hide |

---

#### `university.course`
Top-level programme (e.g. "B.Sc Computer Science").

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Required |
| `category` | Selection | `ug` / `pg` / `diploma` |
| `no_semester` | Integer | Total semesters in course |

---

#### `university.department`
Department within a course (e.g. "Computer Science Dept").

| Field | Type | Notes |
|---|---|---|
| `name` | Char | |
| `code` | Char | Required; used in semester naming |
| `course_id` | Many2one → `university.course` | Required |
| `semester_ids` | One2many → `university.semester` | List of semesters |

---

#### `university.semester`
A semester within a department. Name is auto-computed as `{dept_code}/Sem {N}`.

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Computed: `CS/Sem 1` |
| `semester_no` | Integer | Required |
| `department_id` | Many2one → `university.department` | Required |
| `syllabus_ids` | One2many → `university.syllabus` | Syllabus entries |

---

#### `university.batch`
A group of students in a specific semester + academic year.
Name auto-computed as `{semester.name} - {academic_year.name}`.

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Readonly, auto-computed on create |
| `semester_id` | Many2one → `university.semester` | Required |
| `department_id` | Many2one (related) | Via semester |
| `academic_year_id` | Many2one → `university.academic.year` | Required |
| `batch_strength` | Integer | Max students |
| `faculty_id` | Many2one → `university.faculty` | Batch tutor |
| `batch_student_ids` | One2many → `university.student` | All students |

---

### 3.2 Subjects & Syllabus

#### `university.subject`

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Subject name |
| `code` | Char | Subject code (e.g. CS101) |
| `type` | Selection | `compulsory` / `elective` |
| `is_language` | Boolean | |
| `is_lab` | Boolean | |
| `weightage` | Float | Default 1.0 |
| `description` | Text | |

---

#### `university.syllabus`
Maps a subject to a semester with hours and module details.
Name auto-computed as `{semester.name}/{subject.code}-Syllabus`.

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Readonly, auto-computed |
| `subject_id` | Many2one → `university.subject` | Required |
| `semester_id` | Many2one → `university.semester` | Required |
| `department_id` | Many2one (related) | Via semester |
| `subject_code` | Char (related) | |
| `subject_weightage` | Float (related) | |
| `total_hrs` | Float | Teaching hours |
| `description` | Text | Module details |

---

### 3.3 People

#### `university.faculty`

| Field | Type | Notes |
|---|---|---|
| `name` | Char | First name, Required |
| `last_name` | Char | |
| `image` | Binary | Photo |
| `date_of_birth` | Date | Required |
| `email` | Char | Required |
| `phone` | Char | |
| `mobile` | Char | Required |
| `gender` | Selection | `male` / `female` / `other` |
| `blood_group` | Selection | A+, A-, B+, O+, O-, AB+, AB- |
| `degree_id` | Many2one → `hr.recruitment.degree` | |
| `subject_line_ids` | Many2many → `university.subject` | Subjects they teach |
| `employee_id` | Many2one → `hr.employee` | Linked HR employee |
| `father_name` | Char | |
| `mother_name` | Char | |
| `guardian_id` | Char | (stored as text, not a relation) |

**Action:** `action_create_employee()` — creates `hr.employee` from faculty data.

---

#### `university.student`
Inherits `res.partner` (the Odoo contact model) via `_inherits`.

| Field | Type | Notes |
|---|---|---|
| `partner_id` | Many2one → `res.partner` | Required, cascade delete |
| `admission_no` | Char | Auto-sequence, readonly |
| `application_no` | Char | Application reference |
| `application_id` | Many2one → `university.application` | Source application |
| `user_id` | Many2one → `res.users` | Portal login account |
| `middle_name` | Char | |
| `last_name` | Char | |
| `date_of_birth` | Date | |
| `gender` | Selection | `male` / `female` / `other` |
| `blood_group` | Selection | |
| `mother_tongue` | Char | |
| `caste` | Char | |
| `religion` | Char | |
| `nationality_id` | Many2one → `res.country` | |
| `guardian_id` | Many2one → `res.partner` | Domain: `is_parent=True` |
| `father_name` | Char | |
| `mother_name` | Char | |
| `semester_id` | Many2one → `university.semester` | Current semester |
| `department_id` | Many2one (related) | Via semester |
| `course_id` | Many2one (related) | Via department |
| `batch_id` | Many2one → `university.batch` | |
| `academic_year_id` | Many2one → `university.academic.year` | |
| `is_same_address` | Boolean | Present == permanent address |
| `per_street/city/zip/state/country` | Various | Permanent address fields |
| `company_id` | Many2one → `res.company` | |

Inherited from `res.partner`: `name`, `email`, `mobile`, `phone`, `street`, `city`, `zip`, `state_id`, `country_id`, `image_1920`

---

### 3.4 Admissions

#### `university.application`
Application workflow: `draft → verification → approve → done` (or `reject`).

| Field | Type | Notes |
|---|---|---|
| `application_no` | Char | Auto-sequence, readonly |
| `name` | Char | First name, Required |
| `middle_name` | Char | |
| `last_name` | Char | |
| `image` | Binary | Photo |
| `email` | Char | Required |
| `mobile` | Char | Required |
| `phone` | Char | |
| `date_of_birth` | Date | Required; must be ≥18 years old |
| `gender` | Selection | `male` / `female` / `other` |
| `blood_group` | Selection | |
| `nationality_id` | Many2one → `res.country` | |
| `mother_tongue` | Char | |
| `religion` | Char | |
| `caste` | Char | |
| `admission_date` | Datetime | Defaults to now |
| `academic_year_id` | Many2one → `university.academic.year` | |
| `course_id` | Many2one → `university.course` | Required |
| `department_id` | Many2one → `university.department` | Required |
| `semester_id` | Many2one → `university.semester` | Required |
| `batch_id` | Many2one → `university.batch` | |
| `guardian_id` | Many2one → `res.partner` | Required; `is_parent=True` |
| `father_name` | Char | |
| `mother_name` | Char | |
| `street/city/zip/state_id/country_id` | Various | Current address |
| `is_same_address` | Boolean | |
| `per_street/city/zip/state/country` | Various | Permanent address |
| `prev_institute` | Char | Previous education |
| `prev_course` | Char | |
| `prev_result` | Char | |
| `description` | Text | Notes |
| `state` | Selection | See state machine below |
| `verified_by_id` | Many2one → `res.users` | Who verified |
| `reject_reason_id` | Many2one → `reject.reason` | If rejected |
| `document_count` | Integer (computed) | # of attached docs |
| `active` | Boolean | Soft delete |

**Actions / Transitions:**
- `action_send_verification()` → draft → verification (requires ≥1 document)
- `action_verify_application()` → verification → approve (requires all docs in 'done')
- `action_reject()` → any → reject
- `action_create_student()` → approve → done; creates `university.student` + portal user

---

#### `university.document.type`
Document type master (e.g. "Marksheet", "ID Proof"). Fields: `name` (Char).

---

#### `university.document`

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Auto-sequence reference number |
| `document_type_id` | Many2one → `university.document.type` | Required |
| `application_ref_id` | Many2one → `university.application` | |
| `attachment_ids` | Many2many → `ir.attachment` | Required; actual files |
| `description` | Text | |
| `state` | Selection | `draft` / `correction` / `done` |
| `verified_date` | Date | |
| `verified_by_id` | Many2one → `res.users` | |
| `responsible_verified_id` | Many2one → `hr.employee` | |

**Actions:** `action_verify_document()` → done; `action_need_correction()` → correction

---

### 3.5 Attendance

#### `university.attendance`

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Set to date string on create |
| `batch_id` | Many2one → `university.batch` | Required |
| `faculty_id` | Many2one (related) | Via batch |
| `date` | Date | Required, default today |
| `state` | Selection | `draft` / `done` |
| `is_attendance_created` | Boolean | Lines populated flag |
| `is_all_marked_morning` | Boolean | Bulk mark flag |
| `is_all_marked_afternoon` | Boolean | Bulk mark flag |
| `attendance_line_ids` | One2many → `university.attendance.line` | Per-student rows |

**Actions:**
- `action_create_attendance_line()` — populates lines for all batch students (prevents duplicates)
- `action_mark_all_present_morning()` / `action_un_mark_all_present_morning()`
- `action_mark_all_present_afternoon()` / `action_un_mark_all_present_afternoon()`
- `action_attendance_done()` — computes full/half day absents, sets state = done

---

#### `university.attendance.line`

| Field | Type | Notes |
|---|---|---|
| `attendance_id` | Many2one → `university.attendance` | |
| `student_id` | Many2one → `university.student` | |
| `batch_id` | Many2one → `university.batch` | |
| `date` | Date | |
| `is_present_morning` | Boolean | |
| `is_present_afternoon` | Boolean | |
| `full_day_absent` | Integer | 0 or 1, computed on done |
| `half_day_absent` | Integer | 0 or 1, computed on done |

---

### 3.6 Timetable

#### `timetable.period`
Defines named time slots (e.g. "Period 1", "08:00–09:00").

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Required |
| `time_from` | Float | Start time (hours decimal, e.g. 8.5 = 8:30 AM) |
| `time_to` | Float | End time |
| `company_id` | Many2one → `res.company` | |

---

#### `university.timetable`
One timetable per batch (constraint enforced).

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Computed: `{batch.name}/Schedule` |
| `batch_id` | Many2one → `university.batch` | Required; unique |
| `academic_year_id` | Many2one (related) | Via batch |
| `mon_timetable_ids` | One2many → `timetable.schedule.line` | Monday lines |
| `tue_timetable_ids` | One2many → `timetable.schedule.line` | Tuesday lines |
| `wed_timetable_ids` | One2many → `timetable.schedule.line` | Wednesday lines |
| `thur_timetable_ids` | One2many → `timetable.schedule.line` | Thursday lines |
| `fri_timetable_ids` | One2many → `timetable.schedule.line` | Friday lines |
| `sat_timetable_ids` | One2many → `timetable.schedule.line` | Saturday lines |
| `company_id` | Many2one → `res.company` | |

---

#### `timetable.schedule.line`

| Field | Type | Notes |
|---|---|---|
| `timetable_id` | Many2one → `university.timetable` | Required |
| `period_id` | Many2one → `timetable.period` | Required |
| `faculty_id` | Many2one → `university.faculty` | Required |
| `subject_id` | Many2one → `university.subject` | Required |
| `week_day` | Selection | `0`=Mon, `1`=Tue, …, `5`=Sat, `6`=Sun |
| `time_from` | Float (related) | From period |
| `time_till` | Float (related) | From period |
| `batch_id` | Many2one → `university.batch` | Auto-set from timetable |

---

### 3.7 Exams

#### `university.exam.type`
Simple master: `name` (Char). E.g. "Mid Term", "Final".

---

#### `university.exam`

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Auto-set on confirm: `{type}/{date} ({batch})` |
| `exam_type_id` | Many2one → `university.exam.type` | Required |
| `batch_id` | Many2one → `university.batch` | |
| `academic_year_id` | Many2one (related) | Via batch |
| `start_date` | Date | Required; must be ≤ end_date |
| `end_date` | Date | Required |
| `state` | Selection | `draft` / `ongoing` / `close` / `cancel` |
| `subject_line_ids` | One2many → `exam.subject.line` | Subjects in this exam |
| `company_id` | Many2one → `res.company` | |

**Actions:** `action_confirm_exam()` (requires ≥1 subject), `action_close_exam()`, `action_cancel_exam()`

---

#### `exam.subject.line`
Each subject scheduled within an exam.

| Field | Type | Notes |
|---|---|---|
| `exam_id` | Many2one → `university.exam` | |
| `subject_id` | Many2one → `university.subject` | Required |
| `date` | Date | Exam date for this subject |
| `time_from` | Float | Start time |
| `time_to` | Float | End time |
| `mark` | Integer | Max marks for this subject |
| `company_id` | Many2one → `res.company` | |

---

#### `exam.valuation`
Mark entry sheet for a specific subject × batch × exam combination. One valuation per subject/batch/exam (enforced on create).

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Set to exam name on complete |
| `exam_id` | Many2one → `university.exam` | Required; domain: state=ongoing |
| `batch_id` | Many2one (related) | Via exam |
| `subject_id` | Many2one → `university.subject` | Required |
| `evaluator_id` | Many2one → `university.faculty` | |
| `mark` | Float | Max mark |
| `pass_mark` | Float | Required |
| `state` | Selection | `draft` / `completed` / `cancel` |
| `date` | Date | Valuation date |
| `is_mark_sheet_created` | Boolean | Lines populated flag |
| `valuation_line_ids` | One2many → `exam.valuation.line` | Per-student rows |
| `subject_ids` | Many2many (computed) | Subjects in the exam |
| `academic_year_id` | Many2one (related) | Via batch |
| `company_id` | Many2one → `res.company` | |

**Actions:**
- `action_create_mark_sheet()` — creates `exam.valuation.line` for all batch students
- `action_valuation_completed()` — creates/updates `exam.result` and `results.subject.line` records for each student
- `action_set_to_draft()` — reverses completed valuation, deletes result lines
- `action_cancel_valuation()`

---

#### `exam.valuation.line`

| Field | Type | Notes |
|---|---|---|
| `valuation_id` | Many2one → `exam.valuation` | |
| `student_id` | Many2one → `university.student` | |
| `mark_scored` | Float | Marks entered by evaluator |
| `is_pass` | Boolean | Computed from mark vs pass_mark |

---

#### `exam.result`
Auto-created when valuation is completed. One result per student per exam.

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Exam name |
| `exam_id` | Many2one → `university.exam` | |
| `batch_id` | Many2one → `university.batch` | |
| `student_id` | Many2one → `university.student` | |
| `academic_year_id` | Many2one (related) | |
| `subject_line_ids` | One2many → `results.subject.line` | Per-subject results |
| `total_pass_mark` | Float (computed) | Sum of all subject pass marks |
| `total_max_mark` | Float (computed) | Sum of all subject max marks |
| `total_mark_scored` | Float (computed) | Sum of all marks scored |
| `is_overall_pass` | Boolean (computed) | True only if all subjects passed |
| `company_id` | Many2one → `res.company` | |

---

#### `results.subject.line`

| Field | Type | Notes |
|---|---|---|
| `result_id` | Many2one → `exam.result` | |
| `subject_id` | Many2one → `university.subject` | |
| `max_mark` | Float | |
| `pass_mark` | Float | |
| `mark_scored` | Float | |
| `is_pass` | Boolean | |

---

### 3.8 Fees

#### `fee.category`
Groups fee types for accounting separation (e.g. "Institutional", "Hostel").

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Required |
| `journal_id` | Many2one → `account.journal` | Required; domain: `is_fee=True` |

---

#### `fee.type`
Inherits `product.product` (Odoo product). Each fee type is a product.

| Field | Type | Notes |
|---|---|---|
| `product_id` | Many2one → `product.product` | Required, cascade |
| `payment_type` | Selection | `onetime` / `permonth` / `peryear` / `sixmonth` / `threemonth` |
| `category_id` | Many2one → `fee.category` | Required |
| `currency_id` | Many2one → `res.currency` | Defaults to company currency |

---

#### `fee.structure`
A named fee structure combining multiple fee types for a given academic year and category.

| Field | Type | Notes |
|---|---|---|
| `name` | Char | Required |
| `academic_year_id` | Many2one → `university.academic.year` | Required |
| `category_id` | Many2one → `fee.category` | Required |
| `currency_id` | Many2one → `res.currency` | |
| `structure_line_ids` | One2many → `fee.structure.line` | Fee items |
| `amount_total` | Float (computed) | Sum of all line amounts |
| `description` | Text | |

---

#### `fee.structure.line`

| Field | Type | Notes |
|---|---|---|
| `fee_structure_id` | Many2one → `fee.structure` | |
| `fee_type_id` | Many2one → `fee.type` | |
| `fee_amount` | Float | |

---

#### `account.move` (extended)
Odoo invoices extended for fee collection.

| Added Field | Type | Notes |
|---|---|---|
| `student_id` | Many2one → `university.student` | Select student |
| `student_name` | Char (related) | |
| `semester_id` | Many2one (related) | Via student |
| `batch_id` | Many2one (related) | Via student |
| `fee_category_id` | Many2one → `fee.category` | Selects category |
| `fee_structure_id` | Many2one → `fee.structure` | Selects structure |
| `fee_structure_ids` | Many2many (computed) | Structures in category |
| `is_fee` | Boolean | True when fee_category is set |
| `journal_id` | Many2one (related) | Auto-set from category |
| `partner_id` | Many2one (related) | Auto-set from student |

On selecting a `fee_structure_id`, invoice lines are auto-populated from `fee.structure.line`.

---

### 3.9 Supporting Models

#### `res.partner` (extended)
| Field | Notes |
|---|---|
| `is_student` | Boolean — student partners |
| `is_parent` | Boolean — guardian/parent partners |

#### `account.journal` (extended)
| Field | Notes |
|---|---|
| `is_fee` | Boolean — marks journal as a fee journal |

#### `reject.reason`
Simple master: `name` (Char). Reasons for rejecting an application.

---

## 4. API / HTTP Routes

All routes are on the Odoo website (`website=True`).

### Public Routes (no login required)

| Method | URL | Controller | Description |
|---|---|---|---|
| GET | `/university` | `OnlineAdmission.university_contact_us` | University info/contact page |
| GET | `/applyonline` | `OnlineAdmission.online_admission` | Online admission form with dropdowns: departments, courses, semesters, academic years, document types |
| POST | `/admission/submit` | `OnlineAdmission.register_admission` | Submit application form; creates `res.partner` (guardian), `university.application`, `ir.attachment`, `university.document` |

**Form fields for `/admission/submit` POST:**

| Field | Notes |
|---|---|
| `first_name` | Student first name |
| `last_name` | Student last name |
| `mother` | Mother's name (also creates guardian partner) |
| `father` | Father's name |
| `phone` | Mobile |
| `email` | Email |
| `date` | Date of birth |
| `academic_year` | ID of `university.academic.year` |
| `tongue` | Mother tongue |
| `course` | ID of `university.course` |
| `department` | ID of `university.department` |
| `semester` | ID of `university.semester` |
| `communication_address` | Street address |
| `image` | File upload (photo) |
| `att` | File upload (document attachment) |
| `doc_type` | ID of `university.document.type` |

---

### Authenticated Student Portal Routes (login required)

| Method | URL | Controller | Description |
|---|---|---|---|
| GET | `/my` or `/my/home` | `StudentPortal.home` | Redirects: students → `/home`, others → standard Odoo portal |
| GET | `/home` | `StudentPortal.student_portal` | Student portal home page |
| GET | `/student/info` | `StudentPortal.student_info` | Student personal details (name, gender, etc.) |
| GET | `/student/documents` | `StudentPortal.student_documents` | Documents submitted with application |
| GET | `/student/exam/results` | `StudentPortal.student_exam_result` | All exam results for the student |
| GET | `/student/result` | `StudentPortal.exam_subject` | Subject-wise breakdown of exam results |

**Data passed to portal templates:**

`/student/info` → `values = { full_name, student (record), gender }`
`/student/documents` → `docs` (list of `university.document`)
`/student/exam/results` → `data` (list of `exam.result`)
`/student/result` → `exam` (exam.result), `line` (results.subject.line records)

---

### Odoo JSON-RPC API (for React integration)

Login:
```http
POST /web/session/authenticate
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "call",
  "params": {
    "db": "<database_name>",
    "login": "<email>",
    "password": "<password>"
  }
}
```

Read records:
```http
POST /web/dataset/call_kw
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "call",
  "params": {
    "model": "university.student",
    "method": "search_read",
    "args": [[["batch_id", "=", 5]]],
    "kwargs": {
      "fields": ["name", "admission_no", "semester_id", "batch_id"],
      "limit": 50
    }
  }
}
```

---

## 5. Business Logic Flows

### 5.1 Student Admission Flow

```
Public User
    │
    ▼ GET /applyonline (form with courses, depts, semesters)
    │
    ▼ POST /admission/submit
    │   → Creates res.partner (guardian)
    │   → Creates university.application [state=draft]
    │   → Creates ir.attachment + university.document [state=draft]
    │
Admin/HOD
    │
    ▼ Reviews application → action_send_verification()
    │   → Validates: ≥1 document exists
    │   → state = 'verification'
    │
    ▼ Verifies each university.document → action_verify_document()
    │   → document.state = 'done'
    │
    ▼ action_verify_application()
    │   → Validates: ALL documents in 'done' state
    │   → state = 'approve'
    │
    ├─ Reject: action_reject() → state = 'reject' (wizard opens for reason)
    │
    ▼ action_create_student()
        → Creates university.student (copies all application fields)
        → Creates res.users (portal account, login=email)
        → state = 'done'
        → Returns student form view
```

**Student gets portal login** (email/password) and can access `/student/*` routes.

---

### 5.2 Exam & Results Flow

```
HOD/Faculty
    │
    ▼ Create university.exam
    │   [state=draft, batch, type, dates, subject_line_ids]
    │
    ▼ action_confirm_exam()
    │   → Validates ≥1 subject
    │   → name set to "{type}/{date} ({batch})"
    │   → state = 'ongoing'
    │
    ▼ Create exam.valuation (per subject × batch)
    │   → Validates: only one valuation per subject/batch/exam
    │   [state=draft]
    │
    ▼ action_create_mark_sheet()
    │   → Creates exam.valuation.line for each student in batch
    │   → is_mark_sheet_created = True
    │
    ▼ Enter marks per student in valuation lines
    │
    ▼ action_valuation_completed()
    │   → For each student:
    │     - Finds or creates exam.result (student × exam × batch)
    │     - Creates results.subject.line (subject marks)
    │   → state = 'completed'
    │   (Repeat for each subject in exam)
    │
    ▼ exam.result auto-computes:
        → total_mark_scored, total_max_mark, total_pass_mark
        → is_overall_pass (True only if ALL subjects passed)
```

---

### 5.3 Attendance Flow

```
Faculty/HOD
    │
    ▼ Create university.attendance (batch + date)
    │
    ▼ action_create_attendance_line()
    │   → Validates: no done attendance for same batch+date
    │   → Validates: batch has students
    │   → Creates university.attendance.line per student
    │
    ▼ Mark attendance:
    │   - Individual: set is_present_morning / is_present_afternoon per line
    │   - Bulk: action_mark_all_present_morning() etc.
    │
    ▼ action_attendance_done()
        → Computes full_day_absent (both sessions absent)
        → Computes half_day_absent (one session absent)
        → state = 'done'
```

---

### 5.4 Fee Collection Flow

```
Setup (one-time):
    account.journal [is_fee=True]
        → fee.category [journal_id]
            → fee.type [product, payment_type, category]
                → fee.structure [academic_year, category, lines]
                    → fee.structure.line [fee_type, amount]

Collection:
    HOD/Accounts
        │
        ▼ Create account.move (invoice)
        │   - Select student_id → auto-fills partner, semester, batch
        │   - Select fee_category_id → filters fee_structure_ids
        │   - Select fee_structure_id → auto-fills invoice lines from structure
        │
        ▼ Confirm invoice → standard Odoo accounting flow
```

---

### 5.5 Timetable Setup

```
Setup:
    timetable.period [name, time_from, time_to]

    university.timetable [batch]  (one per batch, enforced)
        │
        └─ timetable.schedule.line per slot:
               [period, faculty, subject, week_day(0-5)]
```

---

## 6. Roles & Permissions

Three custom roles in the **University** category:

| Role | Inherits | CRUD | Notes |
|---|---|---|---|
| **Staff** (Faculty) | `base.group_user` | Read/Write/Create (no Delete on most) | Can manage most records except cannot delete |
| **Head of Department** (HOD) | Staff | Full CRUD on all models | Standard admin-level access |
| **Principal** | HOD | Same as HOD | Admin and root users auto-assigned |

**Portal users** (students after admission):
- Read own `university.student` record
- Read/create `university.document`

**Public users** (unauthenticated):
- Can submit online applications (`ir.sequence` access granted for application numbering)
- Read document types for the form

---

## 7. Status / State Machines

### Application States
```
draft → verification → approve → done
          ↓                ↓
        reject           reject
```

### Document States
```
draft → done
  ↓
correction → done
```

### Exam States
```
draft → ongoing → close
           ↓
         cancel
```

### Exam Valuation States
```
draft → completed
  ↓
cancel
(completed can reset to draft via action_set_to_draft — also deletes result lines)
```

### Attendance States
```
draft → done
```

### Fee Receipt States
```
Standard Odoo invoice: draft → posted → paid/cancelled
```

---

## 8. Key Relationships Diagram

```
university.academic.year
        │
        ├─ university.batch ────────────── university.semester
        │       │                                  │
        │       ├─ university.student              ├─ university.department
        │       ├─ university.faculty              │         │
        │       ├─ university.timetable            │         └─ university.course
        │       ├─ university.attendance           │
        │       ├─ university.exam                 └─ university.syllabus
        │       └─ fee.structure                           │
        │                                          university.subject
        │                                                  │
        └─ fee.structure                           exam.subject.line
                │                                          │
                └─ fee.structure.line              university.exam
                        │
                    fee.type ──────────── product.product
                        │
                    fee.category
                        │
                    account.journal

university.application ──────┐
        │                    │
        ├─ university.document    │
        │                    │
        └─ university.student ◄──┘
                │
                ├─ res.partner (inherits)
                ├─ res.users (portal login)
                └─ exam.result
                        │
                        └─ results.subject.line

exam.valuation ──────────────────── exam.valuation.line
      │                                     │
  university.exam                    university.student
  university.subject
  university.faculty (evaluator)
```

---

## 9. Frontend Integration Notes

### Authentication Strategy
- Odoo uses **session cookies** — login via `/web/session/authenticate`, then send `Cookie` header with all subsequent requests.
- For React/Next.js, use an API proxy layer (Next.js API routes) to forward requests to Odoo and avoid CORS issues.
- Portal students authenticate with email (their login) set during `action_create_student()`.

### Key Data Fetching Patterns

**Get student info for logged-in user:**
```js
// search_read university.student where partner matches logged-in user
model: 'university.student'
domain: [['partner_id', '=', currentUser.partner_id]]
fields: ['name', 'middle_name', 'last_name', 'admission_no', 'semester_id', 'batch_id', 'department_id', 'course_id', 'gender', 'date_of_birth']
```

**Get exam results for a student:**
```js
model: 'exam.result'
domain: [['student_id', '=', studentId]]
fields: ['exam_id', 'batch_id', 'total_mark_scored', 'total_max_mark', 'is_overall_pass']
```

**Get subject-wise results:**
```js
model: 'results.subject.line'
domain: [['result_id', '=', resultId]]
fields: ['subject_id', 'max_mark', 'pass_mark', 'mark_scored', 'is_pass']
```

**Get timetable for a batch:**
```js
model: 'timetable.schedule.line'
domain: [['batch_id', '=', batchId]]
fields: ['week_day', 'period_id', 'subject_id', 'faculty_id', 'time_from', 'time_till']
```

**Get attendance summary for a student:**
```js
model: 'university.attendance.line'
domain: [['student_id', '=', studentId]]
fields: ['date', 'is_present_morning', 'is_present_afternoon', 'full_day_absent', 'half_day_absent']
```

### Suggested Frontend Modules / Pages

| Page | Data Sources | Role |
|---|---|---|
| Online Application Form | GET `/applyonline` data | Public |
| Application Submitted Confirmation | Static | Public |
| Student Dashboard | `university.student`, `exam.result`, `university.attendance.line` | Student |
| Student Profile | `university.student` | Student |
| Documents | `university.document` | Student |
| Exam Results | `exam.result`, `results.subject.line` | Student |
| Timetable | `timetable.schedule.line`, `timetable.period` | Student |
| Applications List | `university.application` | HOD/Staff |
| Application Detail + Workflow | `university.application`, `university.document` | HOD |
| Student List | `university.student` | HOD/Staff |
| Attendance Entry | `university.attendance`, `university.attendance.line` | Staff |
| Exam Management | `university.exam`, `exam.subject.line` | HOD |
| Mark Entry | `exam.valuation`, `exam.valuation.line` | Staff |
| Fee Receipts | `account.move` (is_fee=True) | HOD |
| Academic Setup | courses, departments, semesters, batches, subjects | HOD/Principal |
| Faculty Management | `university.faculty` | HOD |

### Important Business Rules to Enforce in Frontend

1. **Age validation:** Date of birth must result in age ≥ 18 on application submission.
2. **Document requirement:** Application cannot be sent to verification without at least 1 document.
3. **Batch uniqueness:** One timetable per batch; one attendance per batch per date; one valuation per subject/batch/exam.
4. **Exam confirmation:** Cannot confirm exam without at least 1 subject.
5. **Valuation completion:** Completing a valuation auto-generates/updates `exam.result` — don't create results manually.
6. **Fee structure:** Invoice lines auto-populate from fee structure — expose this as a selection, not manual line entry.
7. **Student portal redirect:** If `res.partner.is_student = true`, redirect to student portal, not the standard account portal.
8. **Semester naming:** Computed as `{department.code}/Sem {semester_no}` — display consistently.
9. **Time fields:** Stored as Float (hours in decimal). Convert: `8.5` → `8:30 AM`.

### Odoo JSON-RPC Call Wrapper (example)

```typescript
async function callOdoo(model: string, method: string, args: any[], kwargs: Record<string, any> = {}) {
  const response = await fetch('/odoo/rpc', {  // proxied in Next.js
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      jsonrpc: '2.0',
      method: 'call',
      params: { model, method, args, kwargs }
    })
  });
  const data = await response.json();
  if (data.error) throw new Error(data.error.message);
  return data.result;
}

// Usage
const students = await callOdoo('university.student', 'search_read', [
  [['batch_id', '=', batchId]]
], {
  fields: ['name', 'admission_no', 'semester_id'],
  limit: 100
});
```

---

*Generated from codebase analysis — `education_university_management` v18.0.1.0.0*
