## Steps
1. Checkout project
2. Run `npm install`
3. Create under `api > src > config` a `secret.json`. The contents should look like:
```json
{
    "database": {
        "host": "example.host",
        "user": "example_user",
        "password": "example_password",
        "db": "example_db"
    },
    "auth": {
        "secret": "example_secret"
    }
}
```

## Start
From to the projects root directory run:

#### Frontend
`ng serve` (Angular Devserver with Webpack)

#### Backend
`npm run api` (Node.js with ts-node for TypeScript)