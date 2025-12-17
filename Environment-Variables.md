Most things in Centra are configurable via Environment Variables.
| Variable | Description | Default |
|----------|-------------|----------|
| `PORT` | sets the port on which the webserver starts | `3000` |
| `CENTRA_API_KEY` | provided a string here will set the key used to protect the content api  | _none_ |
| `CONTENT_ROOT` | sets the directory where the server will look for content | `/content` |
| `KEYS_DIR` | sets the directory where the server will place the ssh keys | `/keys` |
| `GITHUB_REPO_URL` | sets the GitHub repo from which the content is served | _none_ |
| `CORS_ALLOWED_ORIGINS` | list of allowed origins | `*` |
| `CORS_ALLOWED_METHODS` | list of allowed methods | `["GET","HEAD","OPTIONS"]` |
| `CORS_ALLOWED_HEADERS` | list of allowed request headers | `*` |
| `CORS_EXPOSED_HEADERS` | list of headers exposed to the browser | `["Cache-Control","Content-Language","Content-Length","Content-Type","Expires","Last-Modified"]` |
| `CORS_ALLOW_CREDENTIALS` | whether credentials (cookies/auth headers) are allowed | `false` |
| `CORS_MAX_AGE` | max age of preflight cache (in seconds) | `360` |
| `SSH_PRIVATE_KEY` | ssh private key used for communication with git | _none_ |
| `SSH_PUBLIC_KEY` | ssh public key used for communication with git | _none_ |
| `LOG_LEVEL` | sets the log level | `INFO` |
| `LOG_STRUC` | turns off pretty printing of the logs and logs in plain json  | `false` |
| `WEBHOOK_SECRET` | secret used for the webhook secret validation (providing none will disable it) | _none_ |
| `RATELIMIT_QUOTA` | decides how many requests a client can send during a minute (`time.Minute`) | `100` |

WEBHOOK_SECRET | secret used for the webhook secret validation (providing none will disable it) | none
-- | -- | --
RATELIMIT_QUOTA | decides how many requests a client can send during a minute (time.Minute) | 100

