## Usage

### With routes and methods
Permissions Handler comes with two middlewares `MethodMiddleware` and `RouteMiddleware`
#### **MethodMiddleware**
This middleware will check for annotations written for your methods and check the permisions and roles assigned to this method, register this middleware into your `kernel.php` under `$middleware` to use it globaly over your system or `middlewareGroups` to use over groups or register it anywhere else according to you needs.
```
/**
* @Permissions({"add-posts"})
*/
function store(Request $request){
    // your code here
}

/**
* @Roles({"admin"})
*/
function delete(Request $request){
    // your code here
}

 
/**
* @Owns(relation="posts", attribute="id")
*/
function update(Request $request){
    // your code here
}

```
`Permissions` and `Roles` accepts array of permissions and roles in format `{"add-users", "view-users"}` and `{"super-admin", "admin"}` respectively. <br>

You can pass extra optional parameter `requireAll=true` (default is *false*) to enforce the user to has all the permissions and roles to be able to access the method, for example
```
/**
* @Permissions({"add-posts", "edit-posts"}, requireAll=true)
*/
function store(Request $request){
    // your code here
}
```

`Owns` annotation dives more deeper, its used to ensure that the user owns a specific resource, for example, only the post owner can edit the post, so you need to ensure that the user own the post via a relation.<br>
**Paramters** <br>
* relation (required)<br>
the eloquent relation
* attribute (required) <br>
the request paramter which PermissionsHandler get its value from the request, for example `attribute="id"` then PermissionsHandler will search for parameter "id" in the request `$request->id`.
* key (optional) <br>
```$user->{$this->relation}->contains($this->key, $request->{$this->attribute});``` <br>
as you see `key` is the attribute that we search by. by default the `attribute` paramter is the `key` paramters unless you decide something else then you have to deine your `attribute` and `key` parameter.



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