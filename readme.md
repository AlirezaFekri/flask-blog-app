# Flask Blog App

A simple blog application built with **Python**, **Flask**, and **Flask-SQLAlchemy**.

This project was created to practice working with Flask routes, HTML templates, forms, databases, and CRUD operations.

## Features

* Create new blog posts
* Display all blog posts
* View individual blog posts
* Edit existing posts
* Delete blog posts
* Store posts in a SQLite database

## Technologies

* Python
* Flask
* Flask-SQLAlchemy
* SQLite
* HTML / Jinja2

## Project Structure

```text
project/
│
├── app.py
├── database.sqlite
│
└── templates/
    ├── index.html
    ├── posts.html
    ├── addPost.html
    └── showPost.html
```

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Go to the project directory:

```bash
cd YOUR_PROJECT_FOLDER
```

Install the required packages:

```bash
pip install flask flask-sqlalchemy
```

## Run the Project

Start the Flask application:

```bash
python app.py
```

Then open your browser and go to:

```text
http://127.0.0.1:5000
```

## Routes

| Route               | Method    | Description          |
| ------------------- | --------- | -------------------- |
| `/`                 | GET       | Home page            |
| `/home`             | GET       | Home page            |
| `/posts`            | GET       | Display all posts    |
| `/add/post`         | GET, POST | Add a new post       |
| `/show/post/<id>`   | GET, POST | View and edit a post |
| `/delete/post/<id>` | GET       | Delete a post        |

## Database

The application uses **SQLite** with **Flask-SQLAlchemy**.

Each blog post contains:

* `id` – Unique post ID
* `title` – Post title
* `body` – Post content

The database is automatically created when the application starts.

## CRUD Operations

This project demonstrates the basic CRUD operations:

* **Create** – Add a new blog post
* **Read** – Display blog posts
* **Update** – Edit an existing post
* **Delete** – Remove a post

## Purpose

This is a beginner Flask project for practicing backend development and database integration with Flask.
