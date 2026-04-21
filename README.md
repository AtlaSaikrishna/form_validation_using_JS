# 🔐 Login Form Project

A simple and responsive **Login Form** built using **HTML, CSS, and JavaScript (ES Modules)**.
This project includes form validation, password toggle, and user authentication using local data.

---

## 🚀 Features

* ✅ User input validation
* ✅ Show / Hide password functionality
* ✅ Dynamic success & error messages
* ✅ Clean and responsive UI
* ✅ Redirect to dashboard on successful login
* ✅ Uses JavaScript Modules (`import/export`)

---

## 📁 Project Structure

```
project-folder/
│
├── index.html       # Login page
├── style.css        # Styling
├── script.js        # Main JavaScript logic
├── data.js          # User data (mock database)
└── dashboard.html   # Redirect page after login
```

---

## 🛠️ Technologies Used

* HTML5
* CSS3 (Grid, Flexbox, Responsive Design)
* JavaScript (ES6 Modules)

---

## ⚙️ How It Works

1. User enters **username and password**
2. Form validation checks:

   * Empty fields
   * Valid credentials
3. If valid:

   * Shows success message
   * Redirects to `dashboard.html`
4. If invalid:

   * Shows error message

---

## 🔑 Sample User Data

```js
export const users = [
  {
    email: "test@gmail.com",
    passkey: "12345"
  },
  {
    email: "admin@gmail.com",
    passkey: "admin123"
  }
];
```

---

## ▶️ How to Run

1. Download or clone the repository
2. Open project in VS Code
3. Run using Live Server OR open `index.html` in browser

---

## 📸 UI Preview

* Simple login form with gradient background
* Input validation with colored messages
* Password visibility toggle

---

## ⭐ Conclusion

This project is a beginner-friendly example to understand:

* Form handling
* DOM manipulation
* JavaScript modules
* Basic authentication logic

---

⭐ Feel free to fork, modify, and improve!
