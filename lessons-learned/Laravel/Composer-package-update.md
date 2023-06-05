If you want to update Laravel or a composer package be careful and read the changelog of the given package.

## Laravel
In Laravel you should know if there are any breaking changes or if something changed in the following files:
- `app/Http/Kernel.php`
- `config/*.php`

Just read about the changes in the GitHub repository of [Laravel](https://github.com/laravel/laravel).

Our core packages are:
- [`laravel/laravel`](https://github.com/laravel/laravel)
- [`laravel/sanctum`](https://github.com/laravel/sanctum)
- [`laravel/scout`](https://github.com/laravel/scout)
- [`spatie/laravel-data`](https://github.com/spatie/laravel-data)
- [`spatie/laravel-backup`](https://github.com/spatie/laravel-backup)

## Composer packages
In general you have to proof if the published files (e.g. configs, html sites) of the package changed or if there are new added or old removed dependencies of the package.