<div align="center">

# 💚 She Can Foundation — Internship Selection Task

**A clean, responsive contact submission form built as part of the Full Stack Development Internship selection process for She Can Foundation.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[Features](#-features) • [How It Works](#-how-it-works) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

This repository contains the selection task submission for the **She Can Foundation Full Stack Development Internship**. The project is a self-contained, single-file web page (`selectiontask.html`) featuring a clean, accessible contact form with client-side validation and instant submission feedback — no external libraries or build steps required.

---

## ✨ Features

- 📝 **Structured Contact Form** — Collects the user's **Name**, **Email**, and **Message**.
- ✅ **Built-in Validation** — Uses native HTML5 `required` attributes and `type="email"` validation before allowing submission.
- ⚡ **Instant Feedback** — Intercepts the form submit event with JavaScript (preventing page reload), displays `"Form Submitted Successfully"`, and automatically resets the fields.
- 🎨 **Clean Card Layout** — Centered white form card with soft drop shadow on a neutral `#f2f2f2` backdrop and an interactive green (`#4CAF50`) submit button with hover styling.
- 📱 **Viewport-Ready** — Includes responsive viewport metadata and clean spacing for readability across screen sizes.
- 📦 **Zero Dependencies** — Pure HTML, embedded CSS, and embedded JavaScript in a single portable file.

---

## 🔄 How It Works

1. User enters their **Name**, valid **Email address**, and **Message**.
2. Clicking **Submit** triggers native HTML5 validation for all required fields.
3. On valid submission, JavaScript calls `event.preventDefault()` to handle the submission smoothly without refreshing the page.
4. A green confirmation message (`Form Submitted Successfully`) appears below the button, and the form clears itself via `form.reset()`.

---

## 🚀 Getting Started

No installation or server is required!

### 1. Clone the repository

```bash
git clone https://github.com/satyananda-123/Full-Stack-Development-She-Can-Foundation-Internship.git
cd Full-Stack-Development-She-Can-Foundation-Internship
```

### 2. Open in your browser

Double-click **`selectiontask.html`** or open it with any modern browser (Chrome, Edge, Firefox, Safari).

---

## 📁 Project Structure

```text
Full-Stack-Development-She-Can-Foundation-Internship/
├── selectiontask.html   # Complete form UI, styling, and submission script
└── README.md            # Project documentation
```

---

## 💡 Future Enhancements

- Connect form submissions to a backend REST API and database to persist messages.
- Add inline custom error messages and character count for the message field.
- Include email notifications upon successful submission.

---

## 👨‍💻 Author

**Satyananda Sahoo** — [@satyananda-123](https://github.com/satyananda-123)

<div align="center">

⭐ *Thank you for checking out this internship submission!*

</div>
