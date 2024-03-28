# Controllers Rules

* Never echo directly into a controller. Instead, use methods like return, response, or view to return responses.
* Keep controllers focused on a single responsibility (single responsibility principle), preventing them from becoming too large or complex.

# Models Rules

* Use descriptive and meaningful names for your models, following singular naming conventions.
* Define relationships between models using methods provided by Eloquent, such as hasOne, hasMany, belongsTo, etc.
* Use mutators and accessors in your models to manipulate and access attributes safely and consistently.

# Views Rules

* All views must be Blade.
* Never open and close PHP tags directly within views. Instead, it uses Blade syntax to integrate PHP logic in a clean and readable way.
* All views must extend from the main layout (layouts.app by default in Laravel

# Routes Rules

* All routes must be associated with a controller or a controller action, following the single controller principle for each resource.
* Use named paths whenever possible to facilitate URL generation and maintain code consistency.

# General Rules

* Follow SOLID design principles and good programming practices.
* Perform unit and integration testing to ensure functionality and code quality at all times.
