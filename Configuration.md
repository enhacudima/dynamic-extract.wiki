All configuration well be place on config file at app/config/dynamic-extract.php. after modification please run: `php artisan config:cache`

### Auth
* `auth: boolean 
If is true you must implement Laravel Auth`
* `sign_out: string logout url`
* `model: string user class like App\User::class`

### Permission
* `permission.active: string force use permissions`
### Permission list
* `config: string all user must have this permission to make configurations`
* `extract: string all user must have this permission to make extract`
* `view_all: string all user must have this permission to access all extracted file`

### Data base
* `db_connection: string`

### Preview Data 
* `preview_limit: integer`
* `interval: integer interval refresh Extract files`

### Prefix
* `prefix: string  prefix your route name and folder name`

### Queue
* `queue: string make it true if you plan to use queue process`

### Email
* `email: array when you set queue true you have a chance to set you email`