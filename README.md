# Resume Categorization System

A full-stack web application that automatically analyzes PDF resumes, extracts technical skills and keywords, and categorizes candidates into suitable professional domains.

## 🚀 Features

- Upload resumes in PDF format.
- Automatically extract text using PDF.js.
- Analyze technical skills and relevant keywords.
- Categorize resumes into 10 professional domains.
- Responsive and user-friendly interface.
- Secure in-memory file processing without permanent server-side storage.

## 📂 Supported Categories

1. Frontend Developer
2. Backend Developer
3. Full Stack Developer
4. Software Developer
5. Data Analyst
6. Data Scientist
7. UI/UX Designer
8. Networking and IT Support
9. Digital Marketing
10. Other

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Vite
- Axios
- Lucide Icons
- CSS

**Backend:**
- Node.js
- Express.js
- REST API
- Multer
- PDF.js

## ⚙️ Installation & Setup

Clone the repository:

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd "Resume Categorization"
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm run dev
```

The command starts both servers:

- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## 🧪 Sample Resumes

Sample PDF resumes are available in the `test-samples/` directory:

- frontend_resume.pdf
- data_analyst_resume.pdf
- ui_ux_resume.pdf
- fullstack_resume.pdf

Upload these files to test the categorization system.

## 🔒 Security

Uploaded resumes are processed in memory and are not permanently stored on the server.

## 🎯 Project Objective

The goal of this project is to simplify resume screening by automating skill extraction and candidate categorization, reducing manual effort and improving the efficiency of the recruitment process.

---

**Developed as a Full-Stack Web Development Project.**
