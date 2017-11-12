## Installation

require the package 
    
    $ composer require nagy/permissions-handler
    
 in your config/app.php add

    'providers' => [
        ...
        PermissionsHandler\PermissionsHandlerServiceProvider::class
    ],

    'aliases'   => [
        ...
        'PermissionsHandler' => PermissionsHandler\Facades\PermissionsHandlerFacade::class,
    ]

> You don't need this step in laravel5.5 `package:discover`  will do the job :)
    
Publish the package configurations

    php artisan vendor:publish --provider=PermissionsHandler\PermissionsHandlerServiceProvider

This will generate *tables migrations* and *config/permissionsHandler.php*.

Run the new migrations

    php artisan migrate

    
Include `UserTrait` trait into your User model

    use PermissionsHandler\Traits\UserTrait;

    class User extends Model
    {
        use UserTrait;