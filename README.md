# Core - E-commerce API written in Laravel

## Dev Env

I use Laravel Sail for dev env.


## Run the dev env

create a dev .env file like:

```bash
cp .env.dev .env
```

and then:

```bash
sail up -d
```

run migrations:

```bash
sail artisan migrate
```

and finally

```bash
sail npm install && sail npm run dev
```
