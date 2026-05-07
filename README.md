# Tungabadra Networks — SMS Technical Documentation
## Complete Enterprise-Level Developer Guide

**Version:** 2.0  
**Last Updated:** May 2026  
**Application:** Student Management System (SMS)  
**Domain:** https://sms.tungabadranetworks.in  
**Maintained By:** Tungabadra Networks, Kurnool, Andhra Pradesh  

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Database Design](#4-database-design)
5. [Backend API Reference](#5-backend-api-reference)
6. [Frontend Architecture](#6-frontend-architecture)
7. [Authentication System](#7-authentication-system)
8. [Module Breakdown](#8-module-breakdown)
9. [Deployment Guide](#9-deployment-guide)
10. [Security Overview](#10-security-overview)
11. [URL & Route Map](#11-url--route-map)
12. [Environment Configuration](#12-environment-configuration)
13. [Developer Onboarding Checklist](#13-developer-onboarding-checklist)

---

# 1. Project Overview

## What is SMS?

The **Tungabadra Networks Student Management System (SMS)** is a full-stack, production-grade web application that manages the complete lifecycle of students at Tungabadra Networks — a professional networking training institute based in Kurnool and Hyderabad, India.

The system serves **three distinct user groups** with completely separate interfaces:

| User Type | Interface | Purpose |
|-----------|-----------|---------|
| **Public Visitors** | Public website (`/`) | Browse courses, view fees, register for demo |
| **Students** | Student Portal (`/student/*`) | Enroll, pay, track progress |
| **Admins** | Admin Panel (`/dashboard`) | Manage everything |

## Business Purpose

Tungabadra Networks offers 16 networking certification courses (CCNA, CCNP, JNCIA, Palo Alto, AWS, Python, Linux and more). Before SMS existed, student management was done manually via Excel spreadsheets and WhatsApp. SMS replaces all of that with:

- Online student registration and onboarding
- Automated enrollment with QR-based payment
- Real-time campaign and batch management
- Admin analytics, lead tracking, and CRM features
- Complete student lifecycle from demo → enrolled → ongoing → completed → placed

## Problems Solved

| Before SMS | After SMS |
|-----------|---------|
| Excel spreadsheets for student data | Centralized MongoDB database |
| Manual payment tracking via WhatsApp | QR payment + receipt verification system |
| No online enrollment | Full e-commerce style enrollment flow |
| Phone-only registration | Public forms, campaigns, online signup |
| No analytics | Real-time dashboard with charts |
| No lead management | SMR (Student Management & Relations) module |

## Main Modules

```
SMS Application
├── Public Website          → Landing page, course pages, fee structure, terms
├── Student Portal          → Signup, login, campaigns, courses, cart, payment
├── Admin Panel             → Dashboard, students, analytics, CRM, campaigns
├── Form & Campaign System  → Demo and enrollment forms with batch management
├── Course & Pricing Engine → 15+ courses with GST, discounts, dynamic pricing
├── Cart & Order System     → Multi-course cart, checkout, receipt upload
├── Payment Verification    → QR code payment, admin verification workflow
├── SMR / CRM Module        → Lead management, pipeline, conversion analytics
├── UX Analytics            → Form completion tracking, drop-off analysis
└── Alert System            → Admin notifications for payments, duplicates
```

---

# 2. System Architecture

## High-Level Architecture

```mermaid
graph TB
    subgraph Public["🌐 Public Internet"]
        Browser["Student/Visitor Browser"]
    end

    subgraph Server["🖥️ Ubuntu Server 24.04 (103.206.112.24)"]
        Apache["Apache Web Server (Port 443/HTTPS)"]
        
        subgraph Frontend["⚛️ React Frontend (Build)"]
            ReactApp["React 18 SPA\n/opt/sms/frontend/build"]
        end
        
        subgraph Backend["🟢 Node.js Backend (Port 4000)"]
            Express["Express.js Server\nPM2 Process: sms-backend"]
            Routes["16 Route Modules"]
            Middleware["Auth + Upload Middleware"]
        end
        
        subgraph Database["🍃 MongoDB"]
            MongoDB["MongoDB Local\nDB: tungabadra\nPort: 27017"]
            Collections["19 Collections"]
        end
        
        Uploads["📁 File Storage\n/opt/sms/backend/uploads/\n├── logos/\n├── receipts/\n├── videos/\n└── qr/"]
    end

    Browser -->|HTTPS 443| Apache
    Apache -->|Serve static files| ReactApp
    Apache -->|/api/* ProxyPass| Express
    Apache -->|/uploads/* Alias| Uploads
    Express --> Routes
    Routes --> Middleware
    Routes --> MongoDB
    Routes --> Uploads
```

## Request Lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Apache (443)
    participant R as React App
    participant N as Node.js (4000)
    participant M as MongoDB

    B->>A: HTTPS GET /student/courses
    A->>R: Serve index.html (SPA)
    R->>B: React renders CourseCatalogPage
    B->>A: HTTPS GET /api/courses
    A->>N: ProxyPass to localhost:4000
    N->>M: Course.find({isActive:true})
    M->>N: Course documents
    N->>N: computePricing() — add GST
    N->>A: JSON response
    A->>B: Courses with pricing
```

## Authentication Flow

```mermaid
graph LR
    subgraph AdminAuth["Admin Authentication"]
        AL[Admin Login\n/admin/login] -->|POST /api/auth/login| AV[Validate bcrypt]
        AV -->|JWT signed 7d| AT[Token stored\nlocalStorage]
        AT -->|Bearer header| AP[Protected Routes\n/api/students etc]
    end

    subgraph StudentAuth["Student Authentication"]
        SL[Student Login\n/student/login] -->|POST /api/student/signin| SV[Validate bcrypt\ntype:student]
        SV -->|JWT signed 7d| ST[Token stored\ntbn_student_token]
        ST -->|Bearer header| SP[Student Routes\n/api/orders etc]
    end

    subgraph TokenCheck["Token Validation"]
        AP -->|middleware/auth.js| TC[Decode JWT\nFind Admin in DB]
        SP -->|routes/student-auth.js| TC2[Decode JWT\nCheck type=student\nFind StudentAccount]
    end
```

## Deployment Architecture

```mermaid
graph TB
    subgraph Internet["Internet"]
        Client["Client Browser"]
        DNS["DNS: sms.tungabadranetworks.in\n→ 103.206.112.24"]
    end

    subgraph VPS["Ubuntu 24.04 VPS (103.206.112.24)"]
        subgraph Apache["Apache (Port 443)"]
            HTTPS["SSL/TLS Certificate\n/etc/letsencrypt/live/"]
            VH["VirtualHost sms.conf\n/etc/apache2/sites-available/"]
            Proxy["ProxyPass /api → :4000\nAlias /uploads → /opt/sms/backend/uploads"]
        end

        subgraph PM2["PM2 Process Manager"]
            Backend["sms-backend\nNode.js Port 4000\n/opt/sms/backend/server.js"]
        end

        subgraph MongoDB["MongoDB Service"]
            DB["mongod (systemd)\nPort 27017\nDB: tungabadra"]
        end

        subgraph Files["Static Files"]
            Build["/opt/sms/frontend/build\nReact production build"]
            UploadsDir["/opt/sms/backend/uploads/\nUser-uploaded files"]
        end

        subgraph OtherServices["Existing Services (DO NOT TOUCH)"]
            Zabbix["Zabbix :2239"]
            GLPI["GLPI :80"]
            SQMS["SQMS :2237"]
            MariaDB["MariaDB :3306"]
        end
    end

    Client --> DNS
    DNS --> HTTPS
    HTTPS --> VH
    VH --> Proxy
    VH --> Build
    Proxy --> Backend
    Backend --> DB
```

---

# 3. Technology Stack

## Backend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Node.js** | v22 | Runtime environment |
| **Express.js** | 4.x | Web framework, routing |
| **MongoDB** | Latest | NoSQL database |
| **Mongoose** | 8.x | ODM for MongoDB |
| **JWT (jsonwebtoken)** | 9.x | Authentication tokens |
| **bcryptjs** | 2.x | Password hashing (cost 12) |
| **multer** | 1.x | File upload handling |
| **express-rate-limit** | 7.x | API rate limiting |
| **express-validator** | 7.x | Input validation |
| **cors** | 2.x | Cross-origin requests |
| **morgan** | 1.x | HTTP request logging |
| **dotenv** | 16.x | Environment variables |
| **PM2** | Latest | Process management |

## Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 18.x | UI framework |
| **React Router** | v6 | Client-side routing |
| **Tailwind CSS** | 3.x | Utility-first CSS |
| **Recharts** | 2.x | Charts and analytics |
| **Axios** | 1.x | HTTP client |
| **react-hot-toast** | 2.x | Toast notifications |
| **Sora** (font) | — | Display/heading font |
| **DM Sans** (font) | — | Body font |

## Infrastructure

| Component | Details |
|-----------|---------|
| **Server OS** | Ubuntu 24.04.2 LTS |
| **Web Server** | Apache 2.4 (reverse proxy) |
| **SSL** | Let's Encrypt (certbot) |
| **Process Manager** | PM2 |
| **Database** | MongoDB (systemd service) |
| **SSH Port** | 2238 |
| **Public IP** | 103.206.112.24 |

---

# 4. Database Design

## Collections Overview

```mermaid
erDiagram
    Admin {
        ObjectId _id
        String name
        String email
        String password
        String role
        Boolean isActive
        Date lastLogin
    }

    Student {
        ObjectId _id
        String studentId
        String fullName
        String email
        String phone
        String category
        Array enrollments
        String primaryCourse
        String enrollmentStatus
        String placementStatus
        Object paymentSummary
    }

    StudentAccount {
        ObjectId _id
        String fullName
        String email
        String phone
        String password
        Boolean isActive
        Date lastLogin
        ObjectId linkedStudentId
    }

    FormCampaign {
        ObjectId _id
        String title
        String slug
        String formType
        String course
        String logoUrl
        String demoVideoUrl
        Boolean isActive
        Array fields
        Number submissionCount
    }

    FormSubmission {
        ObjectId _id
        ObjectId campaignId
        String fullName
        String email
        String phone
        String course
        String lifecycleStage
        Object payment
        Number qualityScore
    }

    Order {
        ObjectId _id
        String orderId
        ObjectId studentId
        Array items
        Number subtotal
        Number totalGST
        Number totalAmount
        Object payment
        String status
    }

    Course {
        ObjectId _id
        String courseId
        String courseName
        String category
        Number actualPrice
        Number discountPrice
        Boolean isDiscountActive
        Number enrollmentCount
    }

    Program {
        ObjectId _id
        String programId
        String name
        String category
        Number basePrice
        Array includedCourses
        Object specialOffer
    }

    Cart {
        ObjectId _id
        ObjectId studentId
        ObjectId campaignId
        Array items
        Number subtotal
        Number totalGST
        Number totalAmount
        Date expiresAt
    }

    Lead {
        ObjectId _id
        String fullName
        String email
        String phone
        String course
        String stage
        String source
    }

    PaymentQR {
        ObjectId _id
        String qrImageUrl
        String upiId
        String accountName
        Boolean isActive
    }

    SiteConfig {
        ObjectId _id
        String key
        Object hero
        Object about
        Object contact
    }

    UXEvent {
        ObjectId _id
        String formId
        String eventType
        String fieldKey
        Number timeOnPage
    }

    Alert {
        ObjectId _id
        String type
        String severity
        String title
        String message
        Boolean isRead
    }

    Student ||--o{ Order : "places"
    StudentAccount ||--o{ Order : "places"
    StudentAccount ||--o{ Cart : "has"
    FormCampaign ||--o{ FormSubmission : "receives"
    Order }o--|| FormCampaign : "linked to"
    Order }o--|| FormSubmission : "linked to"
```

## Key Business Rules in Data Models

### Student Model — Auto-computed Fields

The `Student` model has a critical `recomputeSummary()` method that runs on every save:

```javascript
// Automatically computed from enrollments array:
// - primaryCourse     → last enrollment's course
// - enrollmentStatus  → best status across all enrollments
// - placementStatus   → best placement across all enrollments  
// - isStuck           → true if stuck >30 days in interview stage
// - paymentSummary    → aggregated totals from all enrollments
```

### Course Pricing Engine — GST Backend Only

```javascript
// GST_RATE = 0.18 (18%)
// All pricing computed server-side ONLY — never trust frontend:
function computePricing(course) {
  const basePrice = isDiscountActive && discountPrice ? discountPrice : actualPrice;
  const gstAmount = Math.round(basePrice * 0.18);
  const finalPrice = basePrice + gstAmount;
  return { basePrice, gstAmount, finalPrice };
}
```

### Order — Auto-generated Order ID

```javascript
// Format: TBN-{BASE36_TIMESTAMP}-{RANDOM4}
// Example: TBN-LKM3X4Y2-AB7C
orderId = `TBN-${Date.now().toString(36).toUpperCase()}-${random4}`
```

### Cart — TTL Auto-expiry

```javascript
// Cart auto-deletes after 24 hours (MongoDB TTL index)
expiresAt: { default: () => new Date(Date.now() + 24*60*60*1000) }
```

---

# 5. Backend API Reference

## Route Modules Overview

```mermaid
graph LR
    Server["server.js\nPort 4000"] --> R1["/api/auth\nAdmin login"]
    Server --> R2["/api/students\nStudent CRUD"]
    Server --> R3["/api/dashboard\nKPIs & stats"]
    Server --> R4["/api/analytics\nCharts data"]
    Server --> R5["/api/admin\nAdmin management"]
    Server --> R6["/api/leads\nSMR leads"]
    Server --> R7["/api/alerts\nNotifications"]
    Server --> R8["/api/crm\nCRM analytics"]
    Server --> R9["/api/campaigns\nBatch forms"]
    Server --> R10["/api/submissions\nForm data"]
    Server --> R11["/api/ux\nUX tracking"]
    Server --> R12["/api/student\nStudent auth"]
    Server --> R13["/api/courses\nCourse catalog"]
    Server --> R14["/api/orders\nCart & checkout"]
    Server --> R15["/api/site\nCMS config"]
    Server --> R16["/api/programs\nProgram details"]
```

## Rate Limiting

| Endpoint Group | Window | Max Requests |
|---------------|--------|-------------|
| All `/api/*` | 15 minutes | 300 |
| `/api/submissions/submit` | 1 hour | 20 |
| `/api/ux/track` | 1 minute | 60 |
| Student login | 15 minutes | 10 |

## Complete API Endpoints

### Admin Authentication — `/api/auth`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/login` | None | Admin login → returns JWT |
| GET | `/api/auth/me` | Admin JWT | Get current admin profile |
| POST | `/api/auth/register` | SuperAdmin | Create new admin account |

**Login Request:**
```json
POST /api/auth/login
{
  "email": "superadmin@tungabadra.com",
  "password": "Admin@123456"
}
```
**Login Response:**
```json
{
  "token": "eyJhbGci...",
  "admin": { "id": "...", "name": "Super Admin", "email": "...", "role": "superadmin" }
}
```

### Student Authentication — `/api/student`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/student/signup` | None | Create student account |
| POST | `/api/student/signin` | None | Student login → returns JWT |
| GET | `/api/student/me` | Student JWT | Get student profile |
| PUT | `/api/student/profile` | Student JWT | Update name/phone |
| PUT | `/api/student/password` | Student JWT | Change password |

**Student JWT Payload:**
```json
{ "id": "student_objectid", "type": "student", "iat": 1234567890, "exp": 1235172690 }
```
> Note: `type: "student"` is mandatory. The middleware rejects tokens without this field, preventing admin tokens from accessing student routes.

### Courses — `/api/courses`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/courses` | None (public) | All active courses with GST pricing |
| GET | `/api/courses/:id` | None | Single course with computed pricing |
| POST | `/api/courses` | Admin | Create course |
| PUT | `/api/courses/:id` | Admin | Update course/pricing |
| PATCH | `/api/courses/:id/toggle-discount` | Admin | Toggle discount on/off |
| POST | `/api/courses/admin/seed` | Admin | Reset to 15 default courses |

### Orders & Cart — `/api/orders`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/orders/cart` | Student | View current cart + QR |
| POST | `/api/orders/cart` | Student | Add course to cart |
| DELETE | `/api/orders/cart/:courseId` | Student | Remove course from cart |
| DELETE | `/api/orders/cart` | Student | Clear entire cart |
| POST | `/api/orders/checkout` | Student | Create order from cart |
| POST | `/api/orders/receipt/:orderId` | Student | Upload payment receipt |
| GET | `/api/orders/my-orders` | Student | Student's order history |
| GET | `/api/orders/admin/list` | Admin | All orders with filters |
| PATCH | `/api/orders/admin/:id/payment` | Admin | Verify/reject payment |
| GET | `/api/orders/admin/revenue` | Admin | Revenue analytics |
| POST | `/api/orders/admin/qr` | Admin | Upload payment QR code |
| GET | `/api/orders/admin/qr` | Admin | Get current QR |

### Campaigns — `/api/campaigns`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/campaigns/public` | None | Active campaigns (limited fields) |
| GET | `/api/campaigns` | Admin | All campaigns |
| POST | `/api/campaigns` | Admin | Create campaign + form |
| GET | `/api/campaigns/:id` | Admin | Campaign with stats |
| PUT | `/api/campaigns/:id` | Admin | Update campaign |
| PATCH | `/api/campaigns/:id/toggle` | Admin | Activate/deactivate |

> The public endpoint only returns: `title, slug, formType, course, logoUrl, demoVideoUrl, description, submissionCount` — never form fields or admin data.

### Submissions — `/api/submissions`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/submissions/submit/:slug` | None | Submit form (rate limited) |
| GET | `/api/submissions` | Admin | List with filters |
| PATCH | `/api/submissions/:id/stage` | Admin | Update lifecycle stage |
| PATCH | `/api/submissions/:id/payment` | Admin | Update payment status |
| DELETE | `/api/submissions/:id` | Admin | Delete submission |
| POST | `/api/submissions/bulk-stage` | Admin | Bulk stage update |
| GET | `/api/submissions/export` | Admin | Export CSV |

### Dashboard — `/api/dashboard`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/dashboard/kpis` | Admin | Total students, enrolled, placed etc. |
| GET | `/api/dashboard/recent` | Admin | Recent student activity |
| GET | `/api/dashboard/batches` | Admin | Batch-wise statistics |

### Programs — `/api/programs`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/programs` | None | All programs (auto-seeds if empty) |
| GET | `/api/programs/:id` | None | Single program detail |
| POST | `/api/programs/admin/seed` | Admin | Reset to 16 default programs |
| PUT | `/api/programs/:id` | Admin | Update program |

### Site Config — `/api/site`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/site/config` | None | Homepage CMS content |
| GET | `/api/site/featured-courses` | None | Top 6 courses by enrollment |
| PUT | `/api/site/config` | Admin | Update homepage content |
| PATCH | `/api/site/course/:id/media` | Admin | Update course image/video |

---

# 6. Frontend Architecture

## Component & Page Structure

```
/src
├── App.jsx                    ← Root router (all routes defined here)
├── index.js                   ← Entry point
├── index.css                  ← Global styles + Tailwind
│
├── context/
│   ├── AuthContext.jsx         ← Admin auth state (React Context)
│   └── StudentAuthContext.jsx  ← Student auth state + studentAPI axios instance
│
├── hooks/
│   └── useUXTracker.js         ← UX analytics hook (tracks form events)
│
├── utils/
│   └── api.js                  ← All admin API calls (axios instances)
│
├── components/
│   └── shared/
│       ├── Layout.jsx          ← Admin panel sidebar + outlet
│       ├── Logo.jsx            ← Company logo component
│       └── NetworkBackground.jsx ← Animated network SVG background
│
└── pages/
    ├── LandingPage.jsx         ← Public homepage
    ├── FeesPage.jsx            ← Public fee structure
    ├── TermsPage.jsx           ← Terms & conditions
    ├── CourseDetailPage.jsx    ← CCNA/CCNP/JNCIA/PCNSE/AWS syllabus
    ├── PublicFormsListPage.jsx ← Active campaigns list (public)
    ├── PublicFormPage.jsx      ← Demo/enrollment form submission
    ├── LoginPage.jsx           ← Admin login
    ├── RegisterPage.jsx        ← Admin register (superadmin only)
    ├── DemoRegisterPage.jsx    ← Legacy demo form
    │
    ├── [Admin Pages]
    │   ├── DashboardPage.jsx       ← KPI cards + charts
    │   ├── StudentsPage.jsx        ← Student list with search/filter
    │   ├── StudentDetailPage.jsx   ← Individual student profile
    │   ├── AnalyticsPage.jsx       ← Analytics charts
    │   ├── PaymentAnalyticsPage.jsx
    │   ├── AdminPage.jsx           ← Admin user management
    │   ├── CRMDashboardPage.jsx    ← SMR/CRM overview
    │   ├── LeadsPage.jsx           ← Lead list
    │   ├── LeadDetailPage.jsx      ← Lead profile
    │   ├── PipelinePage.jsx        ← Sales pipeline view
    │   ├── FormsDashboardPage.jsx  ← Form analytics
    │   ├── CampaignsPage.jsx       ← Campaign management
    │   ├── CampaignDetailPage.jsx  ← Campaign submissions + stage management
    │   ├── SubmissionsPage.jsx     ← All submissions
    │   ├── UXInsightsPage.jsx      ← UX event analytics
    │   ├── CourseManagePage.jsx    ← Course pricing + discounts
    │   └── OrdersManagePage.jsx    ← Order verification + revenue
    │
    └── student/
        ├── StudentLoginPage.jsx    ← Student sign in / sign up
        ├── CampaignsPage.jsx       ← Student dashboard after login
        ├── CourseCatalogPage.jsx   ← 15+ courses with cart
        ├── CartPage.jsx            ← Cart + QR payment + receipt
        ├── MyOrdersPage.jsx        ← Order history + status
        ├── StudentProfilePage.jsx  ← Edit profile + change password
        └── ProgramDetailPage.jsx   ← Full program details + pricing
```

## Routing Architecture

```mermaid
graph TD
    Root["/\nLandingPage"] --> Public
    Root --> StudentRoutes
    Root --> AdminRoutes

    subgraph Public["Public Routes (no auth)"]
        P1["/course/:slug\nCourse syllabus"]
        P2["/program/:id\nProgram detail"]
        P3["/courses\nCourse catalog"]
        P4["/fees\nFee structure"]
        P5["/forms\nActive forms list"]
        P6["/f/:slug\nForm submission"]
        P7["/terms\nTerms & Conditions"]
    end

    subgraph StudentRoutes["Student Routes"]
        S1["/student/login\nSign In"]
        S2["/student/signup\nSign Up"]
        S3["/student/dashboard\nCampaigns"]
        S4["/student/courses\nCourse catalog"]
        S5["/student/cart\nCart & payment"]
        S6["/student/orders\nOrder history"]
        S7["/student/profile\nProfile"]
        S8["/portal/*\nLegacy aliases"]
    end

    subgraph AdminRoutes["Admin Routes (JWT protected)"]
        A1["/admin/login\nAdmin sign in"]
        A2["/dashboard\nKPI dashboard"]
        A3["/students\nStudent management"]
        A4["/campaigns\nBatch management"]
        A5["/submissions\nForm submissions"]
        A6["/orders-admin\nPayment orders"]
        A7["/courses-admin\nCourse pricing"]
        A8["/crm\nSMR dashboard"]
        A9["/leads\nLead pipeline"]
        A10["/analytics\nAnalytics"]
    end
```

## State Management

The application uses **React Context** (no Redux) with two separate contexts:

### AuthContext (Admin)
```javascript
// Provides: { admin, loading, login, logout }
// Token stored in: localStorage ('token')
// On app load: validates token via GET /api/auth/me
```

### StudentAuthContext (Student)
```javascript
// Provides: { student, loading, signup, signin, signout }
// Token stored in: localStorage ('tbn_student_token')
// Student data: localStorage ('tbn_student')
// Exports: studentAPI — axios instance with auto-injected Bearer token
// On 401: auto-redirects to /student/login
```

---

# 7. Authentication System

## Two Completely Separate Auth Systems

```mermaid
graph LR
    subgraph Admin["Admin System"]
        A[Admin Model\nmiddleware/auth.js] -->|role: admin/superadmin| AP[Admin Panel\n/dashboard etc]
    end

    subgraph Student["Student System"]
        S[StudentAccount Model\nroutes/student-auth.js] -->|type: student in JWT| SP[Student Portal\n/student/* etc]
    end

    subgraph Shared["Shared JWT Secret"]
        JWT[JWT_SECRET\nfrom .env]
    end

    Admin --> JWT
    Student --> JWT
```

## Password Security

Both systems use **bcryptjs** with cost factor **12**:
```javascript
// Hashing: studentAccountSchema.pre('save')
this.password = await bcrypt.hash(this.password, 12);

// Verification:
bcrypt.compare(candidate, hashedPassword) → boolean
```

> Cost factor 12 means ~300ms per hash — fast enough for UX, too slow for brute force.

## JWT Token Structure

**Admin Token:**
```json
{ "id": "admin_objectid", "iat": 1234567890, "exp": 1234567890 }
```

**Student Token:**
```json
{ "id": "student_objectid", "type": "student", "iat": 1234567890, "exp": 1234567890 }
```

**Key security point:** Student middleware explicitly checks `decoded.type !== 'student'` and rejects the request. This prevents admin tokens from being used on student routes.

## Role-Based Access (Admin)

| Role | Capabilities |
|------|-------------|
| `admin` | Manage students, campaigns, submissions, orders |
| `superadmin` | All admin capabilities + create/delete admins, system config |

---

# 8. Module Breakdown

## Module 1: Public Website

**Purpose:** Marketing and information for prospective students.

**Pages:**
- `/` — Hero, courses preview, career roadmap, contact
- `/fees` — Complete fee structure table with GST breakdown
- `/course/ccna` (and ccnp, jncia, pcnse, aws) — Full syllabus pages
- `/program/:id` — Detailed program pages with included courses
- `/terms` — Terms and conditions

**Data Sources:** All data fetched from `/api/site/config`, `/api/site/featured-courses`, `/api/programs`, `/api/courses`

---

## Module 2: Campaign & Form System

**Purpose:** Admin creates batch campaigns. Students fill forms online.

```mermaid
graph TD
    Admin["Admin creates campaign\n/campaigns"] -->|POST /api/campaigns| DB[(FormCampaign\nCollection)]
    DB -->|slug generated| URL["Public URL\n/f/{slug}"]
    Student["Student opens form"] --> URL
    URL -->|POST /api/submissions/submit/:slug| Sub[(FormSubmission\nCollection)]
    Sub -->|qualityScore calculated| Admin2["Admin sees submission\n/campaigns/:id"]
    Admin2 -->|Update stage| Stage["Demo Registered →\nEnrolled →\nOngoing →\nCompleted"]
```

**Form Types:**
- `demo` — Free demo registration (name, email, phone, course interest)
- `enrollment` — Course enrollment (with course selection, profession, batch)

**Quality Score Algorithm:**
Each submission gets a quality score 0-100 based on:
- Has email (+30)
- Has phone (+25)
- Has course (+25)
- Complete name (+10)
- Has additional fields (+10)

---

## Module 3: Course Catalog & Pricing Engine

**Purpose:** Display 15+ courses with dynamic pricing and GST.

**Critical Rule — Server-Side Pricing:**
```
Student sees price → Frontend calls /api/courses
Backend computes → basePrice + 18% GST = finalPrice
Frontend NEVER calculates price — only displays what backend returns
```

**Discount System:**
- Admin toggles discount ON/OFF per course via `/api/courses/:id/toggle-discount`
- Changes reflect immediately for all students
- Frontend shows strikethrough original price when discount active

---

## Module 4: Cart & Checkout System

**Purpose:** Multi-course selection, QR payment, receipt upload.

```mermaid
graph LR
    A["Student adds course\nPOST /api/orders/cart"] -->|Fetch real price from DB| B["Cart created/updated\n24hr TTL"]
    B --> C["Student views cart\nGET /api/orders/cart"]
    C --> D["Checkout\nPOST /api/orders/checkout"]
    D -->|Prices re-verified server-side| E["Order created\nstatus: Payment Pending"]
    E --> F["Student pays via QR"]
    F --> G["Upload receipt\nPOST /api/orders/receipt/:id"]
    G --> H["Admin receives Alert"]
    H --> I["Admin verifies\nPATCH /api/orders/admin/:id/payment"]
    I -->|status: Verified| J["Order Active\nLifecycle: Ongoing"]
    I -->|status: Rejected| K["Order Cancelled"]
```

**Price Double-Verification:**
The checkout endpoint re-fetches and re-computes all prices from the database before creating the order, even if prices changed since the cart was created. This prevents price tampering.

---

## Module 5: SMR / CRM Module

**Purpose:** Lead management, conversion tracking, student relations.

**Components:**
- **Leads** — Prospective students from demo forms
- **Pipeline** — Visual Kanban-style lead progression
- **CRM Dashboard** — Conversion rates, activity feed, intelligence

**Lead Stages:**
```
New Lead → Contacted → Demo Scheduled → Demo Done → Enrolled
```

---

## Module 6: UX Analytics

**Purpose:** Track how students interact with forms to improve conversion.

**Tracked Events:**
- `form_start` — Student began filling form
- `field_focus` — Student clicked on a specific field
- `field_error` — Validation error shown
- `submit_click` — Submit button clicked
- `success` — Form submitted successfully
- `upload` — File uploaded

**Hook Usage:**
```javascript
const { trackFormStart, trackFieldFocus, trackSuccess } = useUXTracker('Demo', slug);
```

---

## Module 7: Alert System

**Purpose:** Real-time admin notifications for important events.

**Alert Types:**
| Type | Trigger | Severity |
|------|---------|---------|
| `PAYMENT_PENDING` | Student uploads receipt | info |
| `DUPLICATE_DETECTED` | Possible duplicate submission | warning |
| `PAYMENT_REJECTED` | Payment verification failed | error |

---

# 9. Deployment Guide

## Server Details

| Item | Value |
|------|-------|
| Public IP | `103.206.112.24` |
| Local IP | `192.168.0.52` |
| SSH | `ssh tbnetworks@103.206.112.24 -p 2238` |
| OS | Ubuntu 24.04.2 LTS |
| Backend path | `/opt/sms/backend/` |
| Frontend path | `/opt/sms/frontend/` |
| Build path | `/opt/sms/frontend/build/` |
| Domain | `https://sms.tungabadranetworks.in` |
| Backend port | `4000` |

## Admin Credentials

| Role | Email | Password |
|------|-------|---------|
| Super Admin | `superadmin@tungabadra.com` | `Admin@123456` |
| Admin | `admin@tungabadra.com` | `Admin@123456` |

> ⚠️ Change these passwords in production immediately.

## Standard Deployment Commands

```bash
# SSH into server
ssh tbnetworks@103.206.112.24 -p 2238

# Check backend status
pm2 status
pm2 logs sms-backend --lines 20

# Restart backend
pm2 restart sms-backend

# Rebuild frontend (MUST run sed fix first)
cd /opt/sms/frontend
sed -i "s/CRMDashboardPage/SMRDashboardPage/g" src/App.jsx
npm run build
sudo systemctl reload apache2

# Save PM2 config (run after any PM2 changes)
pm2 save

# Check all services
sudo systemctl status mongod
sudo systemctl status apache2

# Test backend health
curl http://localhost:4000/api/health
```

## Deploying New Files from Windows

```cmd
# Copy backend file:
scp -P 2238 "D:\path\to\file.js" tbnetworks@103.206.112.24:/opt/sms/backend/routes/file.js

# Copy frontend file:
scp -P 2238 "D:\path\to\Page.jsx" tbnetworks@103.206.112.24:/opt/sms/frontend/src/pages/Page.jsx

# After copying frontend files:
# SSH into server and run:
cd /opt/sms/frontend && npm run build && sudo systemctl reload apache2
```

## ⚠️ Critical Build Fix

Every time `App.jsx` is deployed, run this before building:
```bash
sed -i "s/CRMDashboardPage/SMRDashboardPage/g" /opt/sms/frontend/src/App.jsx
```
**Why:** The local codebase uses `CRMDashboardPage` but on the server the file is named `SMRDashboardPage.jsx`. This `sed` command fixes the import name mismatch.

## Apache Virtual Host Config

File: `/etc/apache2/sites-available/sms.conf`

```apache
<VirtualHost *:80>
    ServerName sms.tungabadranetworks.in
    RewriteEngine On
    RewriteRule ^(.*)$ https://sms.tungabadranetworks.in$1 [R=301,L]
</VirtualHost>

<VirtualHost *:443>
    ServerName sms.tungabadranetworks.in
    DocumentRoot /opt/sms/frontend/build

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/sms.tungabadranetworks.in/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/sms.tungabadranetworks.in/privkey.pem

    <Directory /opt/sms/frontend/build>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
        RewriteEngine On
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </Directory>

    ProxyPass /uploads !
    Alias /uploads /opt/sms/backend/uploads
    ProxyPreserveHost On
    ProxyPass /api http://localhost:4000/api
    ProxyPassReverse /api http://localhost:4000/api
</VirtualHost>
```

## One-Time Seeding Commands

```bash
# Get admin token first:
TOKEN=$(curl -s -X POST http://localhost:4000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"superadmin@tungabadra.com","password":"Admin@123456"}' \
  | grep -o '"token":"[^"]*"' | cut -d'"' -f4)

# Seed 15 courses:
curl -X POST http://localhost:4000/api/courses/admin/seed \
  -H "Authorization: Bearer $TOKEN"

# Seed 16 programs:
curl -X POST http://localhost:4000/api/programs/admin/seed \
  -H "Authorization: Bearer $TOKEN"
```

---

# 10. Security Overview

## Security Layers

```mermaid
graph TD
    Request["Incoming Request"] --> SSL["Layer 1: SSL/TLS\nHTTPS Only\nLet's Encrypt"]
    SSL --> RateLimit["Layer 2: Rate Limiting\n300 req/15min general\n20 req/hr forms\n10 req/15min login"]
    RateLimit --> CORS["Layer 3: CORS\nOnly FRONTEND_URL allowed"]
    CORS --> Validation["Layer 4: Input Validation\nexpress-validator\nAll inputs sanitized"]
    Validation --> Auth["Layer 5: Authentication\nJWT verification\nRole check\nType check (admin/student)"]
    Auth --> Business["Layer 6: Business Logic\nServer-side pricing\nDuplicate prevention\nFile type validation"]
```

## Security Checklist

| Security Measure | Implementation | Status |
|-----------------|----------------|--------|
| Password hashing | bcrypt cost 12 | ✅ |
| JWT authentication | 7-day expiry | ✅ |
| Admin/student separation | Token type check | ✅ |
| Rate limiting | express-rate-limit | ✅ |
| Input validation | express-validator | ✅ |
| File upload restrictions | image/pdf only, 10MB limit | ✅ |
| CORS protection | Whitelist FRONTEND_URL | ✅ |
| HTTPS | Let's Encrypt SSL | ✅ |
| Server-side pricing | GST computed backend only | ✅ |
| SQL injection N/A | MongoDB + Mongoose | ✅ |
| XSS protection | React auto-escapes | ✅ |

## Known Security Improvements Needed

| Issue | Risk | Fix |
|-------|------|-----|
| JWT_SECRET in .env | Medium | Use stronger random secret in production |
| Default admin passwords | High | Change immediately on new deployment |
| No email verification | Medium | Planned feature |
| No 2FA for admins | Low | Future enhancement |

## File Upload Security

```javascript
// Only these MIME types accepted for receipts:
['image/jpeg','image/jpg','image/png','application/pdf']

// Max file size: 10MB (receipts), 200MB (videos)
// Files renamed to: {timestamp}-{random6}{extension}
// Stored outside web root: /opt/sms/backend/uploads/
// Served via Apache Alias — not directly from Node.js
```

---

# 11. URL & Route Map

## Public URLs (No Login Required)

| URL | Page | Description |
|-----|------|-------------|
| `/` | LandingPage | Main public website |
| `/fees` | FeesPage | Complete fee structure |
| `/courses` | CourseCatalogPage | All courses with pricing |
| `/course/ccna` | CourseDetailPage | CCNA 200-301 syllabus |
| `/course/ccnp` | CourseDetailPage | CCNP 350-401 syllabus |
| `/course/jncia` | CourseDetailPage | JNCIA JN0-105 syllabus |
| `/course/pcnse` | CourseDetailPage | Palo Alto PCNSE syllabus |
| `/course/aws` | CourseDetailPage | AWS CLF-C02 syllabus |
| `/program/:id` | ProgramDetailPage | Program detail (16 programs) |
| `/forms` | PublicFormsListPage | Active registration forms |
| `/f/:slug` | PublicFormPage | Demo/enrollment form |
| `/terms` | TermsPage | Terms & conditions |

## Student Portal URLs

| URL | Page | Auth Required |
|-----|------|--------------|
| `/student/login` | StudentLoginPage | No |
| `/student/signup` | StudentLoginPage (signup tab) | No |
| `/student/dashboard` | StudentCampaignsPage | Yes |
| `/student/campaigns` | StudentCampaignsPage | Yes |
| `/student/courses` | CourseCatalogPage | No (enroll needs auth) |
| `/student/cart` | CartPage | Yes |
| `/student/orders` | MyOrdersPage | Yes |
| `/student/profile` | StudentProfilePage | Yes |
| `/student/program/:id` | ProgramDetailPage | No |

## Admin Panel URLs

| URL | Page | Role |
|-----|------|------|
| `/admin/login` | LoginPage | None |
| `/dashboard` | DashboardPage | Admin |
| `/students` | StudentsPage | Admin |
| `/students/:id` | StudentDetailPage | Admin |
| `/analytics` | AnalyticsPage | Admin |
| `/payments` | PaymentAnalyticsPage | Admin |
| `/admin` | AdminPage | SuperAdmin |
| `/crm` | CRMDashboardPage | Admin |
| `/leads` | LeadsPage | Admin |
| `/leads/:id` | LeadDetailPage | Admin |
| `/pipeline` | PipelinePage | Admin |
| `/forms-dashboard` | FormsDashboardPage | Admin |
| `/campaigns` | CampaignsPage | Admin |
| `/campaigns/:id` | CampaignDetailPage | Admin |
| `/submissions` | SubmissionsPage | Admin |
| `/ux-insights` | UXInsightsPage | Admin |
| `/courses-admin` | CourseManagePage | Admin |
| `/orders-admin` | OrdersManagePage | Admin |

---

# 12. Environment Configuration

## Backend `.env` File

Location: `/opt/sms/backend/.env`

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/tungabadra
JWT_SECRET=tungabadra_super_secret_jwt_key_change_in_production_2024
JWT_EXPIRES_IN=7d
NODE_ENV=development
FRONTEND_URL=https://sms.tungabadranetworks.in
```

## Frontend Environment

The React app uses `REACT_APP_API_URL=/api` which means all API calls go to `/api/*` — the same domain, so Apache proxies them to Node.js on port 4000.

```javascript
// In StudentAuthContext.jsx:
const BASE = process.env.REACT_APP_API_URL || '/api';
```

## Production Checklist

- [ ] Change `JWT_SECRET` to a random 64-character string
- [ ] Change `NODE_ENV` to `production`  
- [ ] Update `FRONTEND_URL` to actual domain
- [ ] Change default admin passwords
- [ ] Enable MongoDB authentication
- [ ] Set up automated SSL renewal (certbot)
- [ ] Configure log rotation for PM2 logs

---

# 13. Developer Onboarding Checklist

## Setup Steps for New Developer

### 1. Access the Server
```bash
ssh tbnetworks@103.206.112.24 -p 2238
# Password: [ask team lead]
```

### 2. Understand the Directory Structure
```bash
ls /opt/sms/
# backend/   → Node.js API
# frontend/  → React source + build

pm2 status           # Check if backend is running
pm2 logs sms-backend # View recent logs
curl http://localhost:4000/api/health  # Test API
```

### 3. Set Up Local Development (Windows)

```cmd
# Clone / copy the project
# Install backend dependencies:
cd backend && npm install

# Install frontend dependencies:
cd frontend && npm install

# Start backend locally:
cd backend && node server.js

# Start frontend locally:
cd frontend && npm start
```

### 4. Understand the Key Files

| File | Read This First |
|------|----------------|
| `backend/server.js` | All routes registered here |
| `backend/models/Student.js` | Core data model + business logic |
| `backend/middleware/auth.js` | How admin auth works |
| `backend/routes/student-auth.js` | How student auth works |
| `backend/routes/courses.js` | How GST pricing works |
| `frontend/src/App.jsx` | All routes defined here |
| `frontend/src/context/StudentAuthContext.jsx` | Student auth state |

### 5. Key Business Rules to Know

1. **Pricing is always server-side** — frontend never calculates prices
2. **Two separate auth systems** — Admin and Student tokens are different
3. **The `sed` fix** — Always run before building frontend
4. **Campaign slugs** — Auto-generated from title, used in public URLs
5. **Quality scores** — Auto-calculated on form submission, not editable
6. **Cart TTL** — Auto-expires after 24 hours
7. **Order IDs** — Auto-generated in format `TBN-XXXXX-XXXX`

### 6. Making a Simple Change

**Example: Update course price**
```
1. Admin logs in → /courses-admin
2. Click Edit on the course
3. Update actualPrice or discountPrice
4. Save → MongoDB updated instantly
5. All students see new price on next page load
```

**Example: Deploy a frontend fix**
```
1. Edit file locally
2. scp file to server
3. SSH to server
4. cd /opt/sms/frontend
5. sed -i "s/CRMDashboardPage/SMRDashboardPage/g" src/App.jsx
6. npm run build
7. sudo systemctl reload apache2
8. Test in browser
```

### 7. Emergency Procedures

**Backend crashed:**
```bash
pm2 restart sms-backend
pm2 logs sms-backend --lines 50  # Check what caused crash
```

**Database issues:**
```bash
sudo systemctl status mongod
sudo systemctl restart mongod
```

**Apache not serving:**
```bash
sudo apache2ctl configtest    # Check config syntax
sudo systemctl restart apache2
```

**SSL certificate expired:**
```bash
sudo certbot renew
sudo systemctl reload apache2
```

---

## Support Contacts

| Contact | Role | Number |
|---------|------|--------|
| Admissions | Course queries | 8522019509 |
| Support | Technical | 8328429509 |
| Managing Director | Escalations | 9985970044 |

---

*Document generated from actual codebase analysis — May 2026*  
*Tungabadra Networks · Kurnool, Andhra Pradesh, India*  
*© 2026 Tungabadra Networks · All rights reserved*
