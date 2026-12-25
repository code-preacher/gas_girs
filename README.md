# Gas Station Location System

Helps users find gas stations on a map.

## Features

- View stations with descriptions, images and coordinates
- Send feedback
- Admins manage locations, feedback and users

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/gas_girs.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `gas` and import `sql/gas.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/gas_girs/`.

## Database tables

`admin`, `complain`, `geodata`, `map`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `inc/` | Shared includes |
| `sql/` | Database file |
| `user/` | User pages |
