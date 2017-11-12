## Usage

### With routes
#### `PermissionsHandler\Middleware\MethodMiddleware::class`
This middleware will check for annotations written for your methods and check the permisions and roles assigned to this method, register this middleware into your kernel or where you need.
```
/**
* @PermissoinsHandler\Permissoins({"add-users"})
*/
function store(Request $request){
    // your code here
}

/**
* @PermissoinsHandler\Role({"admin"})
*/
function delete(Request $request){
    // your code here
}

```
`Permissions` and `Roles` accepts array of permissions and roles in format `{"add-users", "view-users"}` and {"super-admin", "admin"} respectively.


#### `PermissionsHandler\Middleware\RouteMiddleware::class`
This middleware used to handle permissions and roles for specific route or group.

```
Route::group(['prefix' => '/home', 'middleware' => \PermissionsHandler\Middleware\RouteMiddleware::class.':permissions@add-user,roles@admin'], function () {
    Route::resource('/', 'HomeController');
});
```
The middleware accepts two parameters `permissions` and `roles` you can set both or on of them as you need, 
the middleware will handle both. 
If you need to pass more than permission or role you can add them will the following format `permission@add-user;edit-user,roles@admin;user`

### Blade Directives
`PermissionsHandler` comes with some useful blade directives

```
@canDo('edit-user')
  current authenticated user has edit-user permission
@endcanDo

@hasPermission('delete-users')
   current authenticated user has edit-user permission
@endhasPermission

@hasRole('admin')
 current authenticated user has admin role
@endhasRole
```

### Within your code

```
$canDo = auth()->user()->canDo('add-users');
$hasPermissin = auth()->user()->hasPermissions('add-users');
$hasRole = auth()->user()->hasRole('admin');

```

### Artisan commands
* Add permission

`php artisan permissions:add --permission=add-users`

* Add Role

`php artisan permissions:add --role=admin`

* Assign permission to role

`php artisan permissions:assign --role=admin --permission=add-users

* Assign role to user

`php artisan permissions:assign --role=admin --user-id=5`

* Clear cached annoations

`php artisan permissions:clear-cached-annotations`