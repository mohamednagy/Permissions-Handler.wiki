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
@canDo(['edit-user'])
  current authenticated user has edit-user permission
@endcanDo

@hasPermissions(['delete-users'])
   current authenticated user has edit-user permission
@endhasRole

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
`php artisan permissions:add --role=admin --permission=add-useres`

Adding if not exists and assigning a permission to specific role, Both role and permission option is required.

`php artisan permissions:assign` --role=admin --user-id=5`

Adding if not exists a role to specific user

`php artisan permissions:php artisan permissions:clear-cached-annotations`

Clear the cached annotations for the whole app