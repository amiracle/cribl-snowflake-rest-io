# Snowflake REST Collector IO

Cribl Stream collector pack that gathers security and audit data from Snowflake via the SQL REST API (`/api/v2/statements`).

## Data Collected

| Collector | View | Schedule | Sourcetype |
|-----------|------|----------|------------|
| Login History | `SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY` | Every 5 min | `snowflake:login` |
| Query History | `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY` | Every 5 min | `snowflake:query` |
| Access History | `SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY` | Every 15 min | `snowflake:access` |
| Sessions | `SNOWFLAKE.ACCOUNT_USAGE.SESSIONS` | Every 15 min | `snowflake:session` |

## Prerequisites

- Cribl Stream 4.17.0 or later
- Snowflake account with `ACCOUNT_USAGE` access
- RSA key pair for JWT authentication

## Authentication Setup (Key Pair JWT)

### Step 1: Generate RSA Key Pair

```bash
# Generate private key
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt

# Generate public key
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
```

### Step 2: Assign Public Key to Snowflake User

```sql
-- Create a service user (or use an existing one)
CREATE USER cribl_collector
  TYPE = SERVICE
  DEFAULT_ROLE = ACCOUNTADMIN
  DEFAULT_WAREHOUSE = COMPUTE_WH;

-- Assign the public key (paste contents without header/footer)
ALTER USER cribl_collector SET RSA_PUBLIC_KEY='MIIBIjANBgkqh...your_key_here...';

-- Grant access to ACCOUNT_USAGE
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE TO ROLE ACCOUNTADMIN;
```

### Step 3: Generate JWT Token

Use the helper script to generate a JWT (valid up to 60 minutes):

```python
#!/usr/bin/env python3
"""Generate a Snowflake JWT for key pair authentication."""
import hashlib
import base64
import time
import jwt  # pip install PyJWT cryptography
from cryptography.hazmat.primitives import serialization

# Configuration
ACCOUNT = "MYORG-MYACCOUNT"  # Uppercase account identifier
USER = "CRIBL_COLLECTOR"      # Uppercase username
PRIVATE_KEY_PATH = "rsa_key.p8"

# Load private key
with open(PRIVATE_KEY_PATH, "rb") as f:
    private_key = serialization.load_pem_private_key(f.read(), password=None)

# Get public key fingerprint
public_key_bytes = private_key.public_key().public_bytes(
    serialization.Encoding.DER,
    serialization.PublicFormat.SubjectPublicKeyInfo
)
sha256_hash = hashlib.sha256(public_key_bytes).digest()
fingerprint = "SHA256:" + base64.b64encode(sha256_hash).decode()

# Build JWT
now = int(time.time())
payload = {
    "iss": f"{ACCOUNT}.{USER}.{fingerprint}",
    "sub": f"{ACCOUNT}.{USER}",
    "iat": now,
    "exp": now + 3600,  # 60 minutes
}

token = jwt.encode(payload, private_key, algorithm="RS256")
print(token)
```

### Step 4: Configure Cribl Pack Variables

Paste the generated JWT into the `snowflake_jwt_token` variable in Cribl Stream.

**Important:** The JWT expires after 60 minutes. For production use, set up a cron job or external process to regenerate the token and update the Cribl variable via the API.

## Installation

1. Download the `.crbl` pack file or clone this repository
2. In Cribl Stream, navigate to **Processing > Packs**
3. Click **Add Pack** > **Import from File**
4. Upload the pack and configure the required variables

## Configuration

### Required Variables

| Variable | Description |
|----------|-------------|
| `snowflake_account_identifier` | Account identifier for URLs (e.g., `myorg-myaccount`) |
| `snowflake_account_locator` | Uppercase account locator for JWT (e.g., `MYORG-MYACCOUNT`) |
| `snowflake_user` | Snowflake user with RSA public key assigned |
| `snowflake_jwt_token` | Pre-generated JWT signed with RSA private key |
| `snowflake_warehouse` | Warehouse for query execution (e.g., `COMPUTE_WH`) |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `snowflake_role` | `ACCOUNTADMIN` | Role with ACCOUNT_USAGE access |
| `default_splunk_index` | `snowflake` | Default destination index |
| `default_splunk_sourcetype` | `snowflake:audit` | Default sourcetype |

## Authentication Flow

1. Cribl posts the JWT to `https://<account>.snowflakecomputing.com/oauth/token-request` with `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer`
2. Snowflake validates the JWT signature against the user's registered public key
3. Returns an `access_token` (OAuth token)
4. Cribl passes the token as `Authorization: Bearer <token>` with `X-Snowflake-Authorization-Token-Type: OAUTH` header on SQL API requests

## API Details

Each collector issues a POST to `/api/v2/statements` with a JSON body containing:
- `statement` — SQL query with time-window filter based on state tracking
- `database` — `SNOWFLAKE`
- `schema` — `ACCOUNT_USAGE`
- `warehouse` — Configured warehouse
- `role` — Configured role

Responses contain a `data` array with row results and `resultSetMetaData` with column definitions.

## State Tracking

Each collector tracks the latest timestamp from successfully collected events. On subsequent runs, only records newer than the last-seen timestamp are fetched. First-run lookback is 7 days.

## Rate Limiting & Retries

- Exponential backoff: 1s initial, 2x multiplier, 20s max
- Retries on HTTP 429 (Too Many Requests) and 503 (Service Unavailable)
- Max 5 retry attempts per request
- Respects `Retry-After` header

## JWT Token Renewal

The JWT token has a maximum lifetime of 60 minutes. For unattended operation, automate token renewal:

```bash
# Example cron job (every 50 minutes)
*/50 * * * * /path/to/generate_jwt.py | curl -s -X PATCH \
  "https://your-cribl-leader:9000/api/v1/m/default/packs/cribl-snowflake-rest-io/vars/snowflake_jwt_token" \
  -H "Authorization: Bearer <cribl_api_token>" \
  -H "Content-Type: application/json" \
  -d "{\"value\": \"$(cat)\"}"
```

## Troubleshooting

| Issue | Resolution |
|-------|-----------|
| `invalid_client` | Wrong JWT format or user doesn't have RSA key assigned |
| `invalid_grant` | JWT expired or wrong grant_type; regenerate token |
| 401 Unauthorized | Token expired; regenerate JWT |
| 403 Forbidden | Role lacks `IMPORTED PRIVILEGES` on SNOWFLAKE database |
| Empty results | Check warehouse is running and not suspended |
| Timeout | Increase warehouse size or reduce LIMIT; check `jobTimeout` |
| 422 SQL error | Verify role has access to ACCOUNT_USAGE views |

## License

Apache 2.0
