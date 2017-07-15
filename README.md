# Task API

Simple RESTful Task API built with Laravel 5.4

## Endpoints

- `GET /api/tasks` - Get all tasks
- `POST /api/tasks` - Create a task
- `GET /api/tasks/{id}` - Get a task
- `PUT /api/tasks/{id}` - Update a task
- `DELETE /api/tasks/{id}` - Delete a task

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Task Schema

```json
{
  "id": 1,
  "title": "Task title",
  "description": "Task description",
  "completed": false,
  "created_at": "2017-07-15T12:00:00",
  "updated_at": "2017-07-15T12:00:00"
}
```
