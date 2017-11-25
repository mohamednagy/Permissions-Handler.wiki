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



#### **RouteMiddleware**
This middleware used to handle permissions and roles for specific groups.<br>
register the route into the kernel.php 
```
protected $routeMiddleware = [
    'routes' => PermissionsHandler\Middleware\RouteMiddleware::class
]
```

then you can use it as the following:

```
// permissions
Route::group(['middleware' => ['routes:permissions@add-user]], function () {
    //
});

// roles
Route::group(['middleware' => ['routes:roles@admin]], function () {
    //
});

// both permissions and roles
Route::group(['middleware' => ['routes:permissions@add-user,roles@admin]], function () {
    //
});
```
The middleware accepts two parameters `permissions` and `roles` you can set both or on of them as you need, 
the middleware will handle both. 
If you need to pass more than permission or role you can add them with the following format `permission@add-user;edit-user,roles@admin;user`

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
* **User**
```
/**
* accepts string
*/
$canDo = auth()->user()->canDo('add-users');
```
```
/**
 * accepts string or array of strings
 */
$hasPermissin = auth()->user()->hasPermission('add-users'); 
```
```
/**
 * accepts string or array of strings
 */
$hasRole = auth()->user()->hasRole('admin');
```
```
/** 
 * accepts model or array of models
 */
$adminRole = Role::whereName('admin')->first();
auth()->user()->assignRole($adminRole);
```
```
/** 
 * accepts model or array of models
 */
$adminRole = Role::whereName('admin')->first();
auth()->user()->unAssignRole($adminRole);
```
```
/**
 * remove all the assigned roles
 */
auth()->user()->unAssignAllRoles();
```

* **Role**
```
/** 
 * accepts string or model
 */
$role->hasPermission('perm1');
```
```
/**
 * accepts model or array of models
 */
$role->assignPermission(Permission::find(1));
```
```
/**
 * accepts model or array of models
 */
$role->unAssignPermission(Permission::find(1));
```
```
/**
 * unassign all permissions
 */
$role->unAssignAllPermissions();
```

### Artisan commands
* Add permission <br>
`php artisan permissions:add --permission=add-users`

* Add Role <br>
`php artisan permissions:add --role=admin`

* Assign permission to role <br>
`php artisan permissions:assign --role=admin --permission=add-users`

* Assign role to user <br>
`php artisan permissions:assign --role=admin --user-id=5`

* Clear cached annoations <br>
`php artisan permissions:clear-cached-annotations`