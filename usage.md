## Usage

### With routes and methods
Permissions Handler comes with three middlewares `MethodMiddleware`, `PermissionMiddleware` and `RoleMiddleware`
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
* @Owns(relation="posts", parameter="id")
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
* parameter (required) <br>
the request paramter which PermissionsHandler get its value from the request, for example `parameter="id"` then PermissionsHandler will search for parameter "id" in the request `$request->id`.
* key (optional) <br>
```$user->{$this->relation}->contains($this->key, $request->{$this->attribute});``` <br>
as you see `key` is the attribute that we search by. by default the `parameter` paramter is the `key` paramters unless you decide something else then you have to deine your `parameter` and `key` parameter.



#### **PermissionMiddleware**
This middleware used to handle the permissions for specific groups or routes.<br>
register the route into the kernel.php 
```
protected $routeMiddleware = [
    'permissions' => PermissionsHandler\Middleware\PermissionMiddleware::class
]
```

then you can use it as the following:

```
// permissions
Route::group(['middleware' => ['permissions:add-user']], function () {
    //
});
```
If you need to pass more than one permission, you can pass them with the following format `add-user|edit-user`. <br>
The middleware accepts additional boolean parameter `$requireAll`, it validates that the user must has all the permissions in the first parameter, default is `false`.


#### **RoleMiddleware**
This middleware used to handle the roles for specific groups or routes.<br>
It's working the same as `PermissionsMiddleware`


### Blade Directives
`PermissionsHandler` comes with some useful blade directives
 * **`@can`**
Due to the integration with the built-in laravel Gate, so you can simply use the `can` directive as the following
`can` ensures that the logged in user has a specific permission<br>
examples:
`@can('edit-users`)

* **`@permission`**
  `@permissions` directive ensures that that authenticated user as a permission or a set of permissions
examples:
`@permission('delete-users')`<br>
or <br>
`@permission($permissionModel)` <br>
or <br>
`@permission($collectionoOfPermissions)` <br>
or <br>
`@permission(['edit-users', 'delete-users'])` <br>
`@permission` directive accepts second paramter `requireAll=false|true` when this parameter is false that means the user should has at least one permission not nessissary all, with `true` then he should has all the permissions passed in the first arguments.

* **`@role`**
  `@role` directive ensures that that authenticated user as a role or a set of roles
examples:
`@role('user')`<br>
or <br>
`@role($roleModel)` <br>
or <br>
`@role($collectionoOfRoles)` <br>
or <br>
`@role(['admin', 'super-admin'])` <br>
`@role` directive accepts second paramter `requireAll=false|true` when this parameter is false that means the user should has at least one role not nessissary all, with `true` then he should has all the roles passed in the first arguments.


### Within your code
##### **User**
  * **check for permission**
```
$hasPermission = $user->hasPermission('add-users'); 
// or
$hasPermission = $user->hasPermission(['add-users', 'view-users]); // default requireAll is false
// or has all the permissions
$hasPermission = $user->hasPermission(['add-users', 'view-users], true);
// or
$hasPermission = $user->hasPermission($permissionModel);
// or
$hasPermission = $user->hasPermission($collectionOfPermissionModel); // default requireAll is false
// or
$hasPermission = $user->hasPermission($collectionOfPermissionModel, true);
```
```
$hasRole = $user->hasRole('admin');
// or has one of any role
$hasRole = $user->hasRole(['user', 'admin]);
// or has all the roles
$hasRole = $user->hasRole(['user', 'admin], true);
```
```
/** 
 * accepts model or collection
 */
$user->assignRole(Role::whereName('admin')->first());
```
```
/** 
 * accepts model or collection
 */
$adminRole = Role::whereName('admin')->first();
$user->unAssignRole($adminRole);
```
```
/**
 * remove all the assigned roles
 */
$user->unAssignAllRoles();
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
 * accepts model or collection
 */
$role->assignPermission(Permission::find(1));
```
```
/**
 * accepts model or collection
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