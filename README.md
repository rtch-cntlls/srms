# SRMS — Student Records Management System

A web application for managing student Form 137 permanent records. It helps organize student information, track document uploads and releases, and maintain student records.

<p align="center">
  <img src="public/readme.png" alt="SRMS - Form 137 Student Records Management System" width="100%" />
</p>

## 📌 Project Information

| **Detail** | **Description** |
|---|---|
| Project Category | Full-Stack Web Application |
| Application | Student Records Management System |
| Developed | April - December 2026 |
| Platform | Web Application |

## Features

- **Student Records Management** – Add, view, update, and manage student records.
- **Document Tracking** – Keep track of uploaded student documents.
- **Record Releases** – Monitor and record the release of student documents.

## Technology Stack

| Technology | Purpose |
|---|---|
| ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white) | Application framework |
| ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) | User interface |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Programming language |
| ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white) | UI components and layout |
| ![Bootstrap Icons](https://img.shields.io/badge/Bootstrap_Icons-7952B3?style=flat&logo=bootstrap&logoColor=white) | Interface icons |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Custom styling |
| ![Lucide](https://img.shields.io/badge/Lucide-000000?style=flat&logo=lucide&logoColor=white) | Interface icons |
| ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white) | Backend, database, authentication, and storage |
| ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chart.js&logoColor=white) | Data visualization |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rtch-cntlls/srms.git
   ```

2. Navigate to the project folder:

   ```bash
   cd srms
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env.local` file and configure your Supabase credentials:

   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.
