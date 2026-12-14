# OAuth2 token refresh fix (Python)

A take-home debugging task. The HTTP client in `app/http_client.py` accepts a token as an `OAuth2Token`, a plain dict or nothing, but it only refreshed missing or expired `OAuth2Token` objects. A dict token was never refreshed, so requests went out with stale credentials.

I changed the check so any token that isn't a valid `OAuth2Token` gets refreshed. The full write-up, with edge cases the tests still don't cover, is in [EXPLANATION.md](EXPLANATION.md).

## Run the tests

```bash
pip install -r requirements.txt
python -m pytest -v
```

Or with Docker:

```bash
docker build -t token-fix .
docker run --rm token-fix
```
