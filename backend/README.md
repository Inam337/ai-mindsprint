# Backend - AI Mindsprint

Python backend with Supabase database connection.

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Configure environment variables:
   - Copy `.env.example` to `.env` (or use the existing `.env` file)
   - Add your Supabase API key to the `SUPABASE_KEY` variable in `.env`
   - You can find your API key in your Supabase project settings:
     - Go to https://supabase.com/dashboard
     - Select your project
     - Go to Settings > API
     - Copy the "anon" or "service_role" key

3. Run the application:
```bash
python app.py
```

Or using uvicorn directly:
```bash
# Using main.py (recommended)
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Or using app.py directly
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

## API Endpoints

- `GET /` - Root endpoint
- `GET /health` - Health check
- `GET /api/test` - Test Supabase connection

## Supabase Connection

The Supabase client is configured in `config.py` and can be imported in other modules:

```python
from config import get_supabase_client

supabase = get_supabase_client()
# Use supabase client for database operations
```

## Environment Variables

- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_KEY` - Your Supabase API key (anon or service_role)

## Troubleshooting

### If you get a `TypeError: Client.__init__() got an unexpected keyword argument 'proxy'` error:

This is a dependency version conflict. Try the following:

1. **Uninstall and reinstall dependencies:**
   ```bash
   # On Windows
   reinstall_deps.bat
   
   # On Linux/Mac
   chmod +x reinstall_deps.sh
   ./reinstall_deps.sh
   
   # Or manually:
   pip uninstall -y supabase gotrue postgrest storage3 realtime httpx
   pip install -r requirements.txt
   ```

2. **Or use a virtual environment (recommended):**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On Linux/Mac
   source venv/bin/activate
   
   pip install -r requirements.txt
   ```

3. **Make sure your `.env` file exists and has the SUPABASE_KEY set**

