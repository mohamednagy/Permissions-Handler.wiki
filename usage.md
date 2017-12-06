## **Usage**

### **With routes and methods**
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
Paramters: <br>

 - relation (required)<br>
the eloquent relation
 - parameter (required) <br>
the request paramter which PermissionsHandler get its value from the request, for example `parameter="id"` then PermissionsHandler will search for parameter "id" in the request `$request->id`.
 - key (optional) <br>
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


### **Blade Directives**
`PermissionsHandler` comes with some useful blade directives
 

 - **`@can`**
 Due to the integration with the built-in laravel Gate, so you can simply use the `can` directive as the following
`can` ensures that the logged in user has a specific permission<br> <br>
examples:
`@can('edit-users`)

 - **`@permission`**
  `@permissions` directive ensures that that authenticated user as a permission or a set of permissions <br><br> examples:
`@permission('delete-users')` // accepts string<br>
`@permission(['edit-users', 'delete-users'])` // accepts array of strings<br>
`@permission($permissionModel)` // accepts model<br>
`@permission($collectionoOfPermissions)` // accepts Collection<br> <br>
`@permission` directive accepts second paramter `requireAll=false|true` when this parameter is false  that means the user should has at least one permission not nessissary all, with `true` then he should has all  the permissions passed in the first arguments.

 - **`@role`**
  `@role` directive ensures that that authenticated user as a role or a set of roles <br><br>
examples:
`@role('user')` // accepts string<br>
`@role(['admin', 'super-admin'])` // accepts array of strings<br>
`@role($roleModel)` // accepts model<br>
`@role($collectionoOfRoles)` // accepts Collection<br> <br>
`@role` directive accepts second parameter `requireAll=false|true` when this parameter is false  that means the user should has at least one role not necessary all, with `true` then he should has all  the permissions passed in the first arguments.


### **Within your code**
#### **User**
  

 - **check for permissions**
```
$hasPermission = $user->hasPermission('add-users'); 
// or
$hasPermission = $user->hasPermission(['add-users', 'view-users']); // default requireAll is false
// or has all of these permissions
$hasPermission = $user->hasPermission(['add-users', 'view-users'], true);
// or
$hasPermission = $user->hasPermission($permissionModel);
// or
$hasPermission = $user->hasPermission($collectionOfPermissionModel); // default requireAll is false
// or
$hasPermission = $user->hasPermission($collectionOfPermissionModel, true);
```
 - **check for roles**

```
$hasRole = $user->hasRole('user'); 
// or
$hasRole = $user->hasRole(['amdin', 'super-admin']); // default requireAll is false
// or has all of these roles
$hasRole = $user->hasRole(['admin', 'super-admin'], true);
// or
$hasRole = $user->hasRole($roleModel);
// or
$hasRole = $user->hasRole($collectionOfRoleModel); // default requireAll is false
// or user must has all of these roles
$hasRole = $user->hasRole($collectionOfRoleModel, true);
```

 - **assign roles**
```
$user->assignRole('admin'); // as a string
$user->assignRole('admin', 'super-admin'); // as parameters
$user->assignRole(['admin', 'super-admin']); // as array of strings
$user->assignRole($userModel); // as a Model
$user->assignRole($adminModel, $superAdminModel); // as parameters
$user->assignRole($rolesCollection); // as a Collection
```
 - **revoke roles**
```
$user->revokeRole('admin'); // as a string
$user->revokeRole('admin', 'super-admin'); // as parameters
$user->revokeRole(['admin', 'super-admin']); // as array of strings
$user->revokeRole($userModel); // as a Model
$user->revokeRole($adminModel, $superAdminModel); // as parameters
$user->revokeRole($rolesCollection); // as a Collection
```

#### **Role**
- **check for permissions**
```
$hasPermission = $role->hasPermission('add-users'); 
// or
$hasPermission = $role->hasPermission(['add-users', 'view-users']); // default requireAll is false
// or has all of these permissions
$hasPermission = $role->hasPermission(['add-users', 'view-users'], true);
// or
$hasPermission = $role->hasPermission($permissionModel);
// or
$hasPermission = $role->hasPermission($collectionOfPermissionModel); // default requireAll is false
// or
$hasPermission = $role->hasPermission($collectionOfPermissionModel, true);
```
 - **assign permissions**
```
$role->assignPermission('add-users'); // as a string
$role->assignPermission('add-users', 'edit-users'); // as parameters
$role->assignPermission(['add-users', 'edit-users']); // as array of strings
$role->assignPermission($permissionModel); // as a Model
$role->assignPermission($permissionModel1, $permissionModel2); // as parameters
$role->assignPermission($permissionsCollection); // as a Collection
```
 - **revoke permissions**
```
$role->revokePermission('add-users'); // as a string
$role->revokePermission('add-users', 'edit-users'); // as parameters
$role->revokePermission(['add-users', 'edit-users']); // as array of strings
$role->revokePermission($permissionModel); // as a Model
$role->revokePermission($permissionModel1, $permissionModel2); // as parameters
$role->revokePermission($permissionsCollection); // as a Collection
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
`php artisan permissions:clear-cache ---annotations`

* Clear cached database <br>
`php artisan permissions:clear-cache ---db`