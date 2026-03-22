# Chirper

A lightweight Twitter-like social media app built by following the official [Laravel Bootcamp](https://bootcamp.laravel.com/). Users can register, log in, post short messages called "chirps", and edit or delete their own posts.

---

## Screenshots

### Home Feed
![Homepage](screenshots/Homepage.png)

### Sign Up
![Sign Up](screenshots/SignUp.png)

### Sign In
![Sign In](screenshots/SignIn.png)

### Edit Chirp
![Edit Chirp](screenshots/Edit.png)

---

## Features

- User registration, login, and logout
- Post, edit, and delete chirps (160-character messages)
- Feed showing all chirps from all users
- Authorization — users can only edit or delete their own chirps
- Responsive UI built with Tailwind CSS and DaisyUI

---

## Tech Stack

- **Framework:** Laravel 13 (PHP 8.3)
- **Database:** SQLite (default) / MySQL
- **Frontend:** Blade templates, Tailwind CSS, DaisyUI 5, Vite
- **Testing:** Pest

---

## What I Built

This project follows the Laravel Bootcamp step by step:

| Step | Topic |
|------|-------|
| 1 | Setting up a Laravel project |
| 2 | Your first route |
| 3 | What is MVC? |
| 4 | Working with the database |
| 5 | Creating the Chirp model & migration |
| 6 | Showing the feed |
| 7 | Creating and storing chirps |
| 8 | Editing and deleting chirps |
| 9 | Basic authentication — Registration |
| 10 | Basic authentication — Login & Logout |

---

## Getting Started

### Prerequisites

- PHP 8.3+
- Composer
- Node.js & npm

### Installation

```bash
git clone https://github.com/Aryboy240/chirper.git
cd chirper
composer run setup
```

The `setup` script will:
1. Install Composer and npm dependencies
2. Copy `.env.example` to `.env` and generate an app key
3. Run database migrations
4. Build frontend assets

### Running Locally

```bash
composer run dev
```

This starts the Laravel dev server, queue worker, log viewer, and Vite dev server concurrently.

Visit `http://localhost:8000` in your browser.

---

## Project Structure

```
app/
├── Http/Controllers/
│   ├── ChirpController.php     # CRUD for chirps
│   └── Auth/
│       ├── Register.php
│       ├── Login.php
│       └── Logout.php
├── Models/
│   ├── Chirp.php               # belongsTo User
│   └── User.php                # hasMany Chirps
└── Policies/
    └── ChirpPolicy.php         # Only owners can edit/delete

database/migrations/
└── ..._create_chirps_table.php # id, user_id, message, timestamps

resources/views/
├── components/
│   ├── layout.blade.php        # Navbar + footer wrapper
│   └── chirp.blade.php         # Single chirp card component
├── auth/
│   ├── login.blade.php
│   └── register.blade.php
├── chirps/edit.blade.php
└── home.blade.php              # Main feed
```

---

## Running Tests

```bash
composer run test
```
