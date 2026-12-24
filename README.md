# StockFlow

StockFlow tracks inventory, sales, purchase orders, suppliers, and employees. It uses Laravel 12, SQLite, Inertia.js, React 19, and Tailwind CSS 4.

<p align="center">
    <img width="932" height="436" alt="Screenshot 2026-07-10 150557" src="https://github.com/user-attachments/assets/214fce2f-61f9-4d08-8747-8de366bbb783" />
</p>

## Local development

For a fresh checkout, copy `.env.example` to `.env` and create an empty `database/database.sqlite` file. Then run these commands from the project root.

```sh
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```

Open [StockFlow](http://127.0.0.1:8000) and register an account.

The repository includes compiled frontend assets in `public/build`. To edit the frontend, run `npm ci` once, then use `npm run dev` in a second terminal. Run `npm run build` to refresh the compiled assets.
