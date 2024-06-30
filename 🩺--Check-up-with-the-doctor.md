We all need to go to the doctor sometimes, so does Modulify.
To do the checking, we can use:
```bash
php artisan modulify:doctor
```

Or, if you're using sail:

```bash
sail artisan modulify:doctor
```

This will check:
- Your laravel version for compatibility
- Your Modulify version for updates
- The controller's status compared to the providers.php file

Yet to implement:
- Models, Views and Migrations status

This shall produce an output like this:

<img width="1470" alt="Screenshot 2024-06-30 at 18 35 18" src="https://github.com/Xurape/modulify/assets/41197101/0cd6d9fd-30fe-4121-a4b9-806943170b7c">

if nothing is wrong, or this:

<img width="1470" alt="Screenshot 2024-06-30 at 18 36 35" src="https://github.com/Xurape/modulify/assets/41197101/6a236ae4-2477-4a52-9da0-d25947514b82">

if there are any errors detected.

The doctor is still a rookie, it's his first job after the degree, if you know what I mean :p