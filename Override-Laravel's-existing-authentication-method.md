**Change table name**

Replace table name from **`firebase_users`** to **`users`** in database migration file `database\migrations\2016_07_26_220000_create_firebase_users_table.php`

**Replace `app\User.php` file with code below**

```
<?php

namespace App;

use Vinkas\Firebase\Auth\User as Authenticatable;

class User extends Authenticatable
{

    protected $table = "users";

}
```

**Replace `app\Http\Controllers\Auth\AuthController.php` file with code below**

```
<?php

namespace App\Http\Controllers\Auth;

use Vinkas\Firebase\Auth\Http\AuthController as BaseController;
use App\User;

class AuthController extends BaseController
{

  /**
   * Create a new user instance after a valid registration.
   *
   * @param  array  $data
   * @return User
   */
  protected function create(array $data)
  {
      return User::create([
          'id' => $data['id'],
          'name' => $data['name'],
          'email' => $data['email'],
          'photo_url' => $data['photo_url'],
      ]);
  }

}
```

**Add required routes to your `app/Http/routes.php` file like below**

```
Route::get('auth', 'Auth\AuthController@getAuth')->name('getAuth');
Route::post('auth', 'Auth\AuthController@postAuth')->name('postAuth');
Route::get('logout', 'Auth\AuthController@logout')->name('logout');
```

**Now open `/auth` (ex: `http://example.com/auth`) page in your app to see firebase auth live in action**