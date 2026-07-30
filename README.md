<div align="center">

# 🌉 Grameen Service Connect
### Village to City Help Platform — Bridging Rural Needs with Urban Resources

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://mysql.com)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

> 🏫 **SDP-01 Final Project** · Department of Computer Science & Engineering
> BGC Trust University Bangladesh · Submitted: December 03, 2025

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [API Reference](#-api-reference)
- [Team](#-team)
- [License](#-license)

---

## 🌾 Overview

**Grameen Service Connect** is a full-stack web platform that bridges the gap between rural citizens (help seekers) and urban volunteers or service providers. By digitizing service requests, enabling real-time messaging, and facilitating file sharing, the platform empowers rural communities with direct access to city resources.

Despite the growing internet penetration in Bangladesh, rural citizens still face enormous barriers in accessing urban professional services — legal, medical, agricultural, and technical. **Grameen Service Connect** removes these barriers through a structured, role-based digital platform that connects need with capability.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **JWT Authentication** | Secure token-based login & registration system |
| 👥 **Role-Based Access** | Three roles — Help Seeker, Volunteer & Admin |
| 📋 **Service Requests** | Create, browse & manage requests with file attachments |
| 💬 **Real-Time Messaging** | Direct messaging between help seekers and volunteers |
| 🖼️ **File Uploads** | Multer-powered avatar & document upload support |
| 📊 **Admin Dashboard** | Full platform oversight — users, requests & messages |
| 🌐 **Bilingual Ready** | i18n-ready architecture supporting Bangla & English |
| 📱 **Responsive UI** | Mobile-first design optimized for all screen sizes |

---

## 🛠 Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | 19 | Component-based UI framework |
| **TypeScript** | 5.8 | Type-safe development |
| **Vite** | 6.2 | Lightning-fast build tool & dev server |
| **Zustand** | 5.0 | Lightweight global state management |
| **React Router DOM** | 7.9 | Client-side routing with protected routes |
| **Tailwind CSS** | 3.x | Utility-first responsive styling |
| **Axios** | Latest | HTTP client with JWT interceptors |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Node.js** | 16+ | Server runtime |
| **Express** | 4.x | REST API framework |
| **TypeScript** | 5.x | Type-safe server-side logic |
| **MySQL** | 8.0+ | Relational database |
| **mysql2** | Latest | MySQL driver with promise support |
| **JWT** | Latest | Secure token-based authentication |
| **Multer** | Latest | File upload middleware |
| **bcrypt** | Latest | Secure password hashing |

---

## 🏗 System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                       PRESENTATION TIER                          │
│         React 19 + TypeScript  ·  Vite  ·  Tailwind CSS         │
│          Zustand State  ·  Axios  ·  React Router DOM            │
└──────────────────────────┬───────────────────────────────────────┘
                           │ HTTP REST (Axios)
┌──────────────────────────▼───────────────────────────────────────┐
│                      APPLICATION TIER                            │
│                                                                  │
│  ┌───────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │   Express REST    │  │   Auth Engine    │  │ File Engine  │  │
│  │  Route Handlers   │  │  JWT · bcrypt    │  │   Multer     │  │
│  │  Controllers      │  │  Middleware      │  │  Static Srv  │  │
│  └───────────────────┘  └──────────────────┘  └──────────────┘  │
│                                                                  │
└──────────────────────────┬───────────────────────────────────────┘
                           │ mysql2 Driver
┌──────────────────────────▼───────────────────────────────────────┐
│                         DATA TIER                                │
│              MySQL 8.0  ·  /uploads (Static Files)               │
│         Users · Requests · Messages · Testimonials               │
└──────────────────────────────────────────────────────────────────┘
```

**Data Flow:**
1. **Help Seeker** submits a service request → Axios POST with optional file attachments
2. **Express API** authenticates JWT → validates role → stores in MySQL
3. **Volunteer** browses requests → accepts & sends message via REST API
4. **Admin** monitors platform → manages users, requests & content
5. **Multer** handles file storage → served as static assets

---

## 📁 Project Structure

```
grameen-service-connect/
│
├── 📂 grameen-service-connect/       # Main application
│   │
│   ├── 📂 components/                # Reusable React UI components
│   │   ├── Footer.tsx
│   │   ├── Header.tsx
│   │   ├── Icon.tsx
│   │   ├── Logo.tsx
│   │   ├── RequestCard.tsx
│   │   └── TestimonialCard.tsx
│   │
│   ├── 📂 pages/                     # Route-level page components
│   │   ├── HomePage.tsx
│   │   ├── LoginPage.tsx
│   │   ├── RegisterPage.tsx
│   │   ├── AllRequestsPage.tsx
│   │   ├── MyRequestsPage.tsx
│   │   ├── SubmitRequestPage.tsx
│   │   ├── RequestDetailsPage.tsx
│   │   ├── ProfileDashboard.tsx
│   │   ├── AdminMessagesPage.tsx
│   │   ├── AboutPage.tsx
│   │   └── ContactPage.tsx
│   │
│   ├── 📂 context/                   # React Context providers
│   ├── 📂 hooks/                     # Custom React hooks
│   ├── 📂 lib/                       # Axios API client & utilities
│   ├── 📂 store/                     # Zustand global state stores
│   ├── 📂 public/                    # Static assets & images
│   │
│   ├── 📂 server/                    # Node.js + Express backend
│   │   ├── 📂 src/
│   │   │   ├── 📂 controllers/       # Route controllers
│   │   │   ├── 📂 routes/            # API route definitions
│   │   │   ├── 📂 middleware/        # JWT auth middleware
│   │   │   ├── 📂 config/            # DB & app configuration
│   │   │   └── index.ts              # Server entry point
│   │   ├── 📂 uploads/               # Uploaded files (not committed)
│   │   └── 📂 sql/                   # DB schema & migrations
│   │
│   ├── App.tsx                       # Root component & router
│   ├── index.tsx                     # App entry point
│   ├── types.ts                      # TypeScript type definitions
│   ├── .env.example                  # Environment variable template
│   ├── package.json
│   └── vite.config.ts
│
├── LICENSE                           # MIT License
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `v16+` — [Download](https://nodejs.org/)
- **MySQL** `8.0+` — [XAMPP](https://www.apachefriends.org/) recommended for local dev
- **npm** or **yarn** package manager

---

### Backend Setup

**1. Navigate to the server directory:**
```bash
cd grameen-service-connect/server
```

**2. Install dependencies:**
```bash
npm install
```

**3. Create environment file:**
```bash
# Create server/.env with the following:
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=grameen_service_connect
JWT_SECRET=your_super_secret_jwt_key_here
PORT=5000
```

**4. Set up the database:**
```bash
# Import schema into MySQL (via XAMPP or CLI):
mysql -u root -p grameen_service_connect < sql/schema_with_description.sql
```

**5. Start the backend server:**
```bash
npm run dev
```

Server runs at **`http://localhost:5000`**

---

### Frontend Setup

**1. Navigate to the frontend root:**
```bash
cd grameen-service-connect
```

**2. Create your environment file:**
```bash
cp .env.example .env
# Edit .env and set VITE_API_BASE_URL=http://localhost:5000/api
```

**3. Install dependencies:**
```bash
npm install
```

**4. Start the development server:**
```bash
npm run dev
```

App available at **`http://localhost:5173`**

---

## 📡 API Reference

> **Base URL:** `http://localhost:5000/api`
> **Auth Header:** `Authorization: Bearer <token>`

### Authentication
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | ❌ | Register a new user |
| `POST` | `/auth/login` | ❌ | Login & receive JWT token |
| `GET` | `/auth/profile` | ✅ JWT | Get current user profile |

### Users
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/users/:id` | ✅ JWT | Get user profile by ID |
| `PUT` | `/users/:id` | ✅ JWT | Update profile & avatar |

### Service Requests
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/requests` | ✅ JWT | Create new request (with files) |
| `GET` | `/requests` | ✅ JWT | List all requests (with filters) |
| `GET` | `/requests/:id` | ✅ JWT | Get request details |
| `PUT` | `/requests/:id` | ✅ JWT | Update request status |
| `GET` | `/requests/my-requests` | ✅ JWT | Get authenticated user's requests |

### Messages
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/messages` | ✅ JWT | Send a message |
| `GET` | `/messages?requestId=` | ✅ JWT | List messages for a request |

### Testimonials
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/testimonials` | ✅ JWT | Submit a testimonial |
| `GET` | `/testimonials` | ❌ | List all testimonials |

---

## 🧪 Testing

Manual testing checklist for critical functionality:

- ✅ User registration and authentication flow
- ✅ Service request creation with file uploads
- ✅ Profile updates with avatar changes
- ✅ Inter-user messaging system
- ✅ Role-based access control & permissions
- ✅ Admin dashboard operations

---

## 👥 Team

### Project Leadership
| Name | Role | Student ID |
|---|---|---|
| **Md. Tahmidul Alam Ahad** | Project Lead | 230241121 |
| **Abdur Rahman** | Co-Lead | 230241117 |

### Development Team
| Name | Role | Student ID |
|---|---|---|
| **M. Tawsif Hossain** | Full-Stack Developer | 230241120 |
| **Md. Saiful Islam Fahim** | Frontend Developer | 230241122 |
| **Mehrub Hossen** | Backend Developer | — |

**Supervised By:**  
**Mrs. Ferdous Ara**  
*Assistant Professor*  
*Department of Computer Science & Engineering*  
*BGC Trust University Bangladesh*

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ for rural-urban connectivity in Bangladesh**

*BGC Trust University Bangladesh · SDP-01 · December 2025*

</div>
