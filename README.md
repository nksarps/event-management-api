# Event Management API

A REST API for creating, finding and registering for events, built with Django and Django REST Framework. Users sign up with an email address, verify it, and log in to get a JSON Web Token (JWT). Verified users can create events and register for them.

## Features

- Sign-up with email verification, login with JWT, and password reset by email
- Create, read, update and delete events
- Search and filter events by name, location or organizer
- List events in the next 7 or 30 days
- Register for events
- Django admin site for users, events and registrations

## Built with

- Python and Django 4
- Django REST Framework, with Simple JWT for authentication
- SQLite
- [Courier](https://www.courier.com/) for sending email

## Getting started

You need Python 3.10 or later, and a Courier account if you want to send email.

1. Clone the repository.

   ```bash
   git clone https://github.com/nksarps/event-management-api.git
   cd event-management-api
   ```

2. Create and activate a virtual environment.

   ```bash
   python -m venv venv
   venv\Scripts\activate         # Windows
   source venv/bin/activate      # macOS and Linux
   ```

3. Install the dependencies.

   ```bash
   pip install "Django>=4.1,<5" djangorestframework djangorestframework-simplejwt python-dotenv "trycourier<6"
   ```

   Keep `trycourier` below version 6. Later versions renamed the package, and the import in this project no longer works with them.

4. Create a file named `.env` in the project root.

   ```env
   SECRET_KEY=your-django-secret-key
   AUTH_TOKEN=your-courier-auth-token
   ```

   You can generate a secret key with:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(50))"
   ```

   The Courier template IDs are set in `accounts/utils.py`. Replace them with the IDs of templates in your own Courier account. Both templates receive `username` and `link`.

5. Set up the database, create an admin user and start the server.

   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```

The API runs at `http://127.0.0.1:8000/` and the admin site at `http://127.0.0.1:8000/admin/`.

## Authentication

Log in to get an access token, then send it with each request that needs one:

```
Authorization: Bearer <access token>
```

Access tokens last 3 hours. Refresh tokens last 1 day, but there is no refresh endpoint yet, so log in again when the access token expires.

## Endpoints

Paths have no trailing slash.

### Accounts

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| POST | `/register` | Anyone | Create an account and send a verification email |
| GET | `/verify-user?token=` | Anyone | Verify an account from the emailed link |
| POST | `/login` | Anyone | Log in with `email` and `password` |
| GET | `/users` | Staff | List all users |
| POST | `/password-reset` | Anyone | Send a password reset email to `email` |
| PATCH | `/password-reset-confirm` | Anyone | Set a new `password` using the `uid` and `token` from the email |

### Events

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| GET | `/event/all` | Anyone | List all events, newest first |
| GET | `/event/<event_id>` | Anyone | Get one event |
| POST | `/event/create` | Verified user | Create an event |
| PUT, PATCH | `/event/<event_id>/update` | Organizer or staff, verified | Update an event |
| DELETE | `/event/<event_id>/delete` | Organizer or staff, verified | Delete an event |
| POST | `/event/<event_id>/register` | Verified user | Register for an event |
| GET | `/event/search?query=` | Anyone | Find events whose name, location or organizer contains the text |
| GET | `/event/filter?name=&location=&organizer=` | Anyone | Find events that match every filter given, ignoring case |
| GET | `/event/next-7-days` | Anyone | List events in the next 7 days |
| GET | `/event/next-month` | Anyone | List events in the next 30 days |

## Examples

Create an account. `middle_name` must be sent, but it can be empty.

```http
POST /register
Content-Type: application/json

{
  "username": "ama",
  "email": "ama@example.com",
  "password": "a-strong-password",
  "first_name": "Ama",
  "middle_name": "",
  "last_name": "Mensah",
  "phone_number": "+10000000000",
  "date_of_birth": "1999-01-01"
}
```

Create an event:

```http
POST /event/create
Authorization: Bearer <access token>
Content-Type: application/json

{
  "name": "Developer meetup",
  "description": "An evening of talks and networking",
  "location": "Accra",
  "date": "2027-03-15",
  "time": "18:00",
  "ticket_price": "10.00"
}
```

Response, with status 201:

```json
{
  "success": true,
  "data": {
    "id": "dd272d2e-c84e-4427-b436-79b9535a4cac",
    "name": "Developer meetup",
    "description": "An evening of talks and networking",
    "location": "Accra",
    "date": "2027-03-15",
    "time": "18:00:00",
    "ticket_price": "10.0000",
    "organizer": "ama"
  }
}
```

## Known issues

- `/password-reset-confirm` rejects valid reset links with "User does not exist".
- `/verify-user` verifies the account but then returns a 500 error.
- Requests for an event that does not exist return a 500 error, as do requests without a token to endpoints that need a verified user.

## Project structure

```
accounts/     Users, sign-up, login, email verification and password reset
events_app/   Events and event registrations
core/         Project settings and root URLs
manage.py     Django command-line tool
```

The settings are for local development: `DEBUG` is on and the database is SQLite. Change both before you deploy.

## License

This project is released under the [MIT License](LICENSE).
