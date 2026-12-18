<div align="center">

# 💼 JobJunction

**A freelancing marketplace where clients post jobs and freelancers apply.**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white)

</div>

JobJunction is our final project for the undergraduate **Web Technologies** course. It's a full freelancing marketplace built with plain PHP in an MVC structure, MySQL, JavaScript with AJAX, HTML, CSS, XML and JSON, hosted locally with XAMPP.

> Forked from the team repository [Estiyak-rubs/WEB-TECHNOLOGIES_Final-project](https://github.com/Estiyak-rubs/WEB-TECHNOLOGIES_Final-project).

## ✨ Features

**🧑‍💼 Clients**
- Post, edit and delete jobs
- See who applied and update each application's status
- Search for freelancers

**🧑‍💻 Freelancers**
- Browse and search jobs, then apply
- Track the status of every application

**🛡️ Admins**
- Add, view, edit and delete users

**💬 Everyone**
- Sign up and log in with form validation
- Inbox and messages
- Profile with picture upload, and account settings

## 🚀 Run it

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy the `Final_Project` folder into XAMPP's `htdocs` folder.
3. In phpMyAdmin, import `Final_Project/freelancingmarketplace.sql`.
4. Open http://localhost/Final_Project/ in your browser.

The database settings are in `Final_Project/model/db.php` (XAMPP defaults: user `root`, no password).

## 🗂️ Project structure

```
Final_Project/
  model/        database access: users, jobs, applications, messages
  view/         pages: dashboards, job post and view, inbox, profile, settings
  controller/   request handlers
  asset/        CSS and JavaScript (AJAX)
  freelancingmarketplace.sql
```

## 👥 Team

- Estiyak Rubaiat
- Zuhaer Al Sadat
- Mridul Kanti Kundu
- MD. Miran Hossain
- Maliha Mehjabin Mahi
