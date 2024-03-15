# How to install BingoSurvey (in development mode)

Wether you want to contribute or just to mess around with BingoSurvey, here are the steps to install it.

1. Clone the repository.

2. Create a virtual environment using venv:
```bash
python -m venv venv
```

3. Install the required packages using pip:
```bash
pip install -r requirements.txt
```

4. Create a ``.env`` file in the root directory with the following contents:
```
SECRET_KEY="<your_secret_key>"
DATABASE_URI="mysql://username:password@address:port/database"
SESSION_COOKIE_SECURE=<True/False>
SESSION_COOKIE_HTTPONLY=<True/False>
SESSION_COOKIE_SAMESITE="<Strict/Lax/None>"
```
``SECRET_KEY`` is used to encrypt the session cookies. To generate one, consider using the ``secrets`` module in Python. For example:
```python
import secrets
secret_key = secrets.token_hex(25)
print(secret_key)
```
You can change the length of the secret key by changing the number in ``secrets.token_hex()``. Replace ``your_secret_key`` with the generated secret key.

``DATABASE_URI`` is the URI to your database. The general format is ``mysql://username:password@address:port/database``. Replace ``username``, ``password``, ``address``, ``port``, and ``database`` with your database's information. If your database software is different, you can change the URI to match your database's URI. Keep in mind that this app was developed using SQLAlchemy, so the URI should be compatible with SQLAlchemy.

``SESSION_COOKIE_SECURE`` determines if the session cookie is secure. If you are using HTTPS, set this to ``True``. If you are using HTTP, set this to ``False``.

``SESSION_COOKIE_HTTPONLY`` determines if the session cookie is HTTP only. If you want to prevent JavaScript from accessing the session cookie, set this to ``True``. If you want JavaScript to access the session cookie, set this to ``False``.

``SESSION_COOKIE_SAMESITE`` determines the SameSite attribute of the session cookie. If you want to prevent the session cookie from being sent in a cross-site request, set this to ``"Strict"``. If you want the session cookie to be sent in a cross-site request, set this to ``"Lax"``. If you want the session cookie to be sent in a cross-site request and you want to prevent the session cookie from being sent in a cross-site request from a different site, set this to ``"None"``.

5. Run the app using either ``start_dev.sh`` or ``start_dev.bat``:

For Linux and macOS:
```bash
./start_dev.sh
```

For Windows:
```powershell
start_dev.bat
```

6. The server will display the address and port that the app is running on. Open a web browser and navigate to that address and port, and you're good to go!
