# Setup rf-sales-flow-api on local

## 1. rf-sales-flow-api

___

Create docker-composer.yml:

```yml
version: "3"
services:
    db:
        image: postgres
        container_name: postgres-rabbit-care
        restart: always
        environment:
        POSTGRES_PASSWORD: postgres
        POSTGRES_USER: postgres
        ports:
            - 5432:5432
        networks:
            - rabbitcare
    redis:
        image: redis
        restart: unless-stopped
        ports:
            - 6379:6379
```

Use a `DatabaseManager` or anything to create a new database for the project.

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

And Update .env

```env
...
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=sales_db
DB_USERNAME=postgres
DB_PASSWORD=postgres

CACHE_DRIVER=redis
SESSION_DRIVER=redis
SESSION_CONNECTION=default
QUEUE_CONNECTION=redis

REDIS_HOST=localhost
REDIS_PASSWORD=null
REDIS_PORT=6379

LGT_API_URL=


PAYMENT_SERVICE_API_URL=

LEAD_SERVICE_API_URL=

FSP_API_URL=
FSP_API_TOKEN=
...
```

## 2. Run rf-financialtransaction

___

Create Database rf_payment
Create VS Code Config to Run Project with Debug mode:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Payment service debug",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "main.go",
            "env": {
                "DB_URL":"postgres://postgres:postgres@localhost/payment?sslmode=disable&connect_timeout=5",
                "LOG_QUERY":"true",
                "DB_TRACE":"true",
                "LOG_PAYLOAD":"false",
                "TRACE_ENABLE":"false", 
                "LISTEN_ADDRESS":"0.0.0.0:9000",
                "LISTEN_ADDRESS_HTTP":"0.0.0.0:8500",
                "WEBHOOK_ADDRESS_HTTP": "0.0.0.0:8501",
                "THREEDSECURE":"true",
                "OMISE_PUBLIC_KEY": "pkey_test_5ovdfsmrnn5bz92e2b5",
                "OMISE_SECRET_KEY": "skey_test_5ovdfsmrnuxfh496xeb",
            }
        }
    ]
}
```

Press `F5` to run.

## 3. Run rf-lead

___

Create Database rf_lead

Run `migrations` in `sql` folder.

Create VS Code Config to Run Project with Debug mode:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Lead Service Debug",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "main.go",
            "env": {
                "DB_URL":"postgres://postgres:postgres@localhost/rf_lead?sslmode=disable",
                "LOG_QUERY":"true",
                "DB_TRACE":"true",
                "LOG_PAYLOAD":"false",
                "TRACE_ENABLE":"false", 
                "LISTEN_ADDRESS":"0.0.0.0:9001",
                "LISTEN_ADDRESS_HTTP":"0.0.0.0:8600",
            }
        }
    ]
}
```

Press `F5` to run.

## 4. BFF API

___

- [x] Apply/Revert Voucher
- [x] Payment Integrate
- [ ] ...
