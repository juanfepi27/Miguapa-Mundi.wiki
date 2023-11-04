# Requirements
- php that supports laravel 10.*
- composer

# Installation
To install our project and run it follow these steps:

1. Clone our repository or download the code
2. Move to the folder called miguapa-mundi: `cd miguapa-mundi`
3. Run in the terminal the following command `composer install`
4. Clone the .env file:
> - Create a file called .env in the root of the project (miguapa-mundi/)
> - Copy and paste the .env.example content in the last created file
> - Modify the personal data (database port, server port, and others)
> - Modify the mail sending options if you want to use the change/reset password option. You can follow the guide that is post in this [web](https://www.codersvibe.com/how-to-send-email-with-gmail-smtp-in-laravel)
5. Run in the terminal the following command `php artisan key:generate`
6. Run in the terminal the following command `php artisan migrate`
7. Run in the terminal the following command `php artisan storage:link`

Finally to run the app, run in the terminal the following command `php artisan serve`
