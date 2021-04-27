## Configuration

Piecewise SaaS is configured via variables either specified in the environment
or defined in a `.env` file (see `env.example` for an example configuration that
may be edited and copied to `.env`).

The backend parses the following configuration variables:

```
PIECEWISE_SAAS_LOG_LEVEL       # Logging level (default: error)
PIECEWISE_SAAS_DOMAIN          # The domain at which Piecewise SaaS is being hosted
PIECEWISE_SAAS_HOST            # The host Piecewise runs on (default: localhost)
PIECEWISE_SAAS_PORT            # The port to bind to (default: 3000)
PIECEWISE_SAAS_DB_HOST         # Postgres database host (default: localhost)
PIECEWISE_SAAS_DB_PORT         # Postgres port (default: 5432)
PIECEWISE_SAAS_DB_DATABASE     # Postgres database name (default: piecewise)
PIECEWISE_SAAS_DB_USERNAME     # Postgres user (default: piecewise)
PIECEWISE_SAAS_DB_PASSWORD     # Postgres password
PIECEWISE_SAAS_DB_POOL_MIN     # Postgres minimum connections (default: 0)
PIECEWISE_SAAS_DB_POOL_MAX     # Postgres max connections (default: 10)
PIECEWISE_SAAS_DB_TIMEOUT      # Postgres connection timeout (default: 0)
PIECEWISE_SAAS_MAPBOX_KEY      # The Mapbox API key to which to default Piecewise instances
```

Additionally, we use the semi-standard `NODE_ENV` variable for defining test,
staging, and production.In development mode Piecewise SaaS uses sqlite3, but
uses Postgres in production.

## OAuth2 Support

Piecewise SaaS maintains Piecewise instances with OAuth2 for authentication. **This support was made and tested for use with [Piecewise](https://github.com/m-lab/piecewise), YMMV when using a different backend.**

Piecewise-SaaS takes care of configuring the OAuth2 parameters for the Piecewise instances it manages.
