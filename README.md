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
- Snowflake OAuth Security Integration configured for client credentials

### Snowflake OAuth Setup

1. Create a security integration in Snowflake:

```sql
CREATE SECURITY INTEGRATION cribl_oauth
  TYPE = OAUTH
  ENABLED = TRUE
  OAUTH_CLIENT = CUSTOM
  OAUTH_CLIENT_TYPE = 'CONFIDENTIAL'
  OAUTH_REDIRECT_URI = 'https://localhost'
  OAUTH_ISSUE_REFRESH_TOKENS = FALSE
  OAUTH_ENFORCE_PKCE = FALSE;
```

2. Retrieve the client ID and secret:

```sql
SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('CRIBL_OAUTH');
```

3. Grant the integration's role access to `ACCOUNT_USAGE`:

```sql
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE TO ROLE ACCOUNTADMIN;
```

## Installation

1. Download the `.crbl` pack file or clone this repository
2. In Cribl Stream, navigate to **Processing > Packs**
3. Click **Add Pack** > **Import from File**
4. Upload the pack and configure the required variables

## Configuration

### Required Variables

| Variable | Description |
|----------|-------------|
| `snowflake_account_identifier` | Your Snowflake account identifier (e.g., `xy12345.us-east-1`) |
| `snowflake_client_id` | OAuth2 Client ID from the security integration |
| `snowflake_client_secret` | OAuth2 Client Secret (stored encrypted) |
| `snowflake_warehouse` | Warehouse for query execution (e.g., `COMPUTE_WH`) |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `snowflake_role` | `ACCOUNTADMIN` | Role with ACCOUNT_USAGE access |
| `default_splunk_index` | `snowflake` | Default destination index |
| `default_splunk_sourcetype` | `snowflake:audit` | Default sourcetype |

## Authentication

Uses OAuth2 client credentials flow via `authentication: login`:

1. Cribl posts credentials to `https://<account>.snowflakecomputing.com/oauth/token-request`
2. Receives an `access_token` in the response
3. Passes the token as `Authorization: Bearer <token>` on all SQL API requests
4. Includes `X-Snowflake-Authorization-Token-Type: OAUTH` header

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

## Troubleshooting

| Issue | Resolution |
|-------|-----------|
| 401 Unauthorized | Verify OAuth client ID/secret; ensure security integration is ENABLED |
| 403 Forbidden | Confirm the role has `IMPORTED PRIVILEGES` on the SNOWFLAKE database |
| Empty results | Check that the warehouse is running and not suspended |
| Timeout | Increase warehouse size or reduce LIMIT in query; check `jobTimeout` setting |
| 422 SQL error | Verify the role has access to ACCOUNT_USAGE views |

## License

Apache 2.0
