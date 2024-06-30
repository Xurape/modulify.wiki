To list the content inside a module, the command is the same as the normal listing, but you just add the module's flag:
```bash
php artisan modulify:list --module=your_module_name
```

Or, if you're using sail:

```bash
sail artisan modulify:list --module=your_module_name
```

This will list you all the controllers, models, migrations and views from the specified module.

