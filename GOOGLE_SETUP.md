# Fix Google Sign-In

## Checklist

1. **`.env` file** in project root (not only `.env.example`):
```bash
cp .env.example .env
```

2. **GOOGLE_CLIENT_ID** in `.env` (Web application OAuth client)

3. **Authorized JavaScript origins** in Google Cloud Console:
   - `http://127.0.0.1:8700`
   - `http://localhost:8700`

4. **Open via server**, not file://
```bash
python run_server.py
```
Open: http://127.0.0.1:8700/login.html

5. Check http://127.0.0.1:8700/api/health → `"google_enabled": true`

6. Restart server after every `.env` change.
