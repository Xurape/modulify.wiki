# Usage
To delete a module, just do:
```bash
php artisan modulify:delete your_module_name
```

Or, if you're using sail:

```bash
sail artisan modulify:delete your_module_name
```

This will automatically unregister the module in laravel's providers (`bootstrap\providers.php`) file.

