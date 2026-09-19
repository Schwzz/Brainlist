# 🧠 BrainLIST

A simple, customizable task and productivity manager built with **HTML, CSS, and JavaScript**.

BrainLIST was originally created as a **school project** and evolved into a fully interactive task management app with task scheduling, priorities, search, statistics, themes, and multiple viewing modes.

## ✨ Features

### 📋 Task Management

* Create, edit, and delete tasks
* Mark tasks as completed
* Add optional notes to tasks
* Set a date and time for tasks
* Pin important tasks
* Assign **High**, **Medium**, or **Low** priority
* Automatically detect overdue tasks
* See remaining time for upcoming tasks

### 🔎 Search, Sort & Filter

* Search through your tasks instantly
* Sort tasks by:

  * Name
  * Priority
  * Time
* Filter tasks by:

  * All
  * Pending
  * Completed

### 📊 Statistics & Progress

* View overall task progress
* Track completed and overdue tasks
* See priority breakdowns
* View task insights and statistics

### 🎨 Customization

* Light mode
* Dark mode
* Multiple background themes
* Cyberpunk-inspired dark themes
* Glassmorphism-inspired light themes
* Three different task layouts:

  * Default
  * Card
  * Compact

### 💾 Local Storage

Your tasks and preferences are stored locally in your browser using `localStorage`.

This means BrainLIST does not require a backend or database to keep your tasks between browser sessions.

## 🛠️ Built With

* **HTML5**
* **CSS3**
* **JavaScript**
* **Browser Local Storage**

The project is currently contained in a single HTML file: `BL-FINAL.html`.

## 🚀 Getting Started

### Option 1: Open Directly

Clone the repository:

```bash
git clone https://github.com/Schwzz/Brainlist.git
```

Open the project folder and launch:

```text
BL-FINAL.html
```

in your preferred web browser.

### Option 2: Download

Download the repository as a ZIP from GitHub, extract it, and open `BL-FINAL.html`.

No installation, build process, or dependencies are required.

## 📁 Project Structure

```text
Brainlist/
├── BL-FINAL.html
├── LICENSE
└── README.md
```

## 💡 How It Works

BrainLIST keeps task data inside the browser's local storage.

Each task can contain:

```text
Title
Notes
Date & Time
Priority
Completed status
Pinned status
```

User preferences such as the selected theme, background, view mode, and sorting option are also saved locally.

## 🎯 Project Goals

BrainLIST was created to explore the development of a practical productivity application while experimenting with:

* Front-end web development
* JavaScript state management
* DOM manipulation
* Browser storage
* Responsive UI design
* Interactive components
* Task scheduling logic
* Data visualization and statistics
* Theme customization

## 🔒 Privacy

BrainLIST does not require an account or a server.

Task data is stored locally in the browser through `localStorage`. No cloud synchronization or backend database is included in the current version.

Because data is stored in the browser, clearing the site's browser data can also remove saved tasks.

## 📜 License

This project is licensed under the **MIT License**.

See [`LICENSE`](LICENSE) for the full license text.

## 👤 Author

**Swartzz**

GitHub: [@Schwzz](https://github.com/Schwzz)

---

> Made originally for a school project.
>
> Built to keep tasks organized without making productivity complicated.
