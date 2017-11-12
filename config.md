## Config
After publishing the packages file you find a file called `permissionsHandler.php` under config directory

#### `'user' => \App\User::class`

user model which permissionsHandler will play with

#### `'redirectUrl' => null`

redirect url in case of the user doesn't authorized to do action



#### `'aggressiveMode' => false`

Aggressive Mode define the attitude of PermissionsHandler for handling permissions and roles

`true`: 
1. Method SHOULD has permissions or roles assigned to allow access, if no, then this method considered as a private and no direct access is allowed
2. User SHOULD has all the permissions or roles assigned to this method to allow access

`false`:
1. If there are no permissions or roles for this method then its considered as a public and PermissionsHandler will allow access
2. If the user has one of the assigned permissions or role to the method then allow access



#### `'excludedRoutes' => ['login', 'register']`

exlude routes paths from PermissionsHandler hands



#### `cacheExpiration' => 60`

Database cache expiration time in minutes
