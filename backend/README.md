# Backend

## Installation

Run the following commands from the project root:

```powershell
myenv\Scripts\pip install -r backend\requirements.txt
```

## Environment Variables

Create a `.env` file in the project root:

```env
CHAT_SECRET_KEY=your-random-secret-key
```

Generate a secure key using:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Never commit your `.env` file or expose your secret key.

The backend requires `CHAT_SECRET_KEY` to be configured before startup.

## Development Server

Run from the project root:

```powershell
myenv\Scripts\uvicorn backend.app.main:app --reload --host 0.0.0.0 --port 8000
```

## Database

By default, the application uses SQLite and creates `backend/wifi_chat.db` automatically.

For PostgreSQL deployment, configure the `CHAT_DATABASE_URL` environment variable.

## API Documentation

When the server is running, interactive API documentation is available at:

`http://localhost:8000/docs`

## Production

Production deployment uses Uvicorn without the development reload option. Configure the required environment variables in the hosting provider.
