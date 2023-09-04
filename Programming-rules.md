# Why do we have rules

The purpose of this manual is to keep a unique way to code, following good practices and obeying to the designed architechture. These are the rules for:

## 1. Glossary of terms:
- Guest: person who access the application whithout log in.
- User: person who access the application after log in.
- Moderator: user that is member of an alliance who is able to accept new members, kick out other members, appoint other member as moderator or withdraw this role to other member(except for the founder).
- Administrator: super user who is able to make CRUDs from the admin panel, and the user who owns the countries that no one has bought or that have been lifted.

## 1. Controllers:
1. Controllers will be located at `miguapa-mundi\app\Http\Controllers`.
2. The way to name the controllers will be using pascal case, following the struture `<descriptiveName>Controller`, for example: `HomeController` (The same name for the php file). Where descriptiveName must be in singular.
3. The way to name the methods for the controller will be using camel case. 
4. It is mandatory to asign the type of return and the type of the parameters of each method of the controller.
5. Controllers must not have any kind of reusable logic, like validations.
6. We will use a variable `$viewData`, a key=>value array that stores the context for the blade view, in case that we return a `View`.
7. Avoid to render the same view for different controllers, redirect to the route that renders the view in those cases.
8. Don't mix indentation, spacing or localization of delimeters (parenthesis or brackets). Follow the [Programming styles' guide](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Programming-styles'-guide).

## 2. Views:
1. Views will be located at `miguapa-mundi\resources\views` and you must create a folder for each great component or section of the web application.
2. The way to name the views will be using camel case, following the struture `<descriptiveName>.blade.php`, for example: `index.blade.php`.
3. The way to access to attributes of model's instances is mandatory through the getters.
4. When you reference some route in _href_ attributes, use the notation `{{ route(' routeName') }}`.
5. Don't mix indentation, spacing or localization of delimeters (parenthesis or brackets). Follow the [Programming styles' guide](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Programming-styles'-guide).

## 3. Routes:
1. Routes will be located at `miguapa-mundi\routes\web.php` for the views rendering.
2. Routes will keep a standard form of one line, following the structure `Route::<method>('<url>', 'App\Http\Controllers\<nameController>@<controllerMethod>')->name('<routeName>');`, linking always a route with a controller's method.
3. Don't mix indentation, spacing or localization of delimeters (parenthesis or brackets). Follow the [Programming styles' guide](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Programming-styles'-guide).

## 4. Migrations:
1. Migrations will be located at `miguapa-mundi\database\migrations` and will be created after running in terminal the comand `php artisan make:migration create_<tableName>_table`.
2. The way to name "tableName" is using snake case, and using the name in plural.
3. Here you add the attributes according to the class diagram that you can find in the [Documentation](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Documentation).
4. Don't mix indentation, spacing or localization of delimeters (parenthesis or brackets). Follow the [Programming styles' guide](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Programming-styles'-guide).

## 5. Models:
1. Models will be located at `miguapa-mundi\app\Models` and will be created after running in terminal the comand `php artisan make:model <modelName>`.
2. The way to name "modelName" is using pascal case, and using the name in singular.
3. It is mandatory to add a set of comments specifying the attributes before the creation of getters and setters, to have an easy access to the attributes of that table.
4. The way to name the methods for the model will be using camel case. 
5. It is mandatory to asign the type of return and the type of the parameters of each method of the model.
6. Don't mix indentation, spacing or localization of delimeters (parenthesis or brackets). Follow the [Programming styles' guide](https://github.com/juanfepi27/Miguapa-Mundi/wiki/Programming-styles'-guide).

- IMPORTANT: if you are not going to use the Factory you can delete it and its importation

## 6. Git/Github:
1. Make commits as small as functional.
2. Every commit will have the following structure: `<commitType>:<briefDescription>`, where the different types are:
  - **feature**: new functionality or view in the app.
  - **update**: modify an already created functionality.
  - **bug**: a problem that appears while you where modifying an already created functionalty.
  - **fix**: solving a bug. It must have the same name than the bug.
  - **other**: any other modification that it is not considered before. For example: documentation or code style fix.

- IMPORTANT: if you have problems naming your commits or you consider you can join some of them here are 2 useful videos:
  - [Rename your commits](https://youtu.be/xpTQ80GtGkE?si=l5Fg0sDOwYPjVpqp)
  - [Mix your commits](https://youtu.be/S_mY7k7LPv8?si=i15qQpsC700QJvUA)