# Chunk Uploading

A small Laravel 11 demo of a browser-to-server chunked file upload. Dropzone.js splits a file into 1 MiB parts, and Laravel assembles the parts into one file on local disk.

## How it works

1. Open the [Blade upload page](resources/views/welcome.blade.php) and drop in a file. Dropzone uses chunking even for small files and retries failed chunks.
2. Laravel receives the chunks through the [web route](routes/web.php). The [upload controller](app/Http/Controllers/FileUploadController.php) stores each part by upload ID and chunk index in `storage/app/chunks/`.
3. When the last numbered part arrives, the controller writes the parts in index order to `storage/app/uploads/` and removes the temporary parts. The finished file stays on the server; the demo does not include a download page.

## Run locally

Requirements: PHP 8.2 or newer with Laravel's required extensions and `pdo_sqlite`, Composer 2, and a browser that can reach the Dropzone CDN. No npm build is needed for the demo.

```sh
git clone https://github.com/Ilnytskyi-Oleh/chunk-uploading.git
cd chunk-uploading
cp .env.example .env
composer install
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan serve --host=127.0.0.1
```

Visit <http://127.0.0.1:8000/> and upload a non-sensitive test file larger than 1 MiB. Check that the finished file appears in `storage/app/uploads/` and matches the original. For a first check, use a unique filename.

Run the starter test suite with `php artisan test`. It checks that the landing page responds, but does not cover the full upload flow.

## Scope

This is a local learning demo. Keep it on localhost; authentication, server-side upload validation and limits, and robust upload recovery would be needed before exposing it publicly.
