**Update User Provider to your `config/auth.php` file**

```
    'guards' => [
        'web' => [
            'driver' => 'session',
            'provider' => 'firebase_users', /**** Change 'users' to 'firebase_users' ****/
        ],

        'api' => [
            'driver' => 'token',
            'provider' => 'firebase_users', /**** Change 'users' to 'firebase_users' ****/
        ],
    ],
    
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => App\User::class,
        ],
        
        
        /**** Add this firebase users provider ****/
        'firebase_users' => [
            'driver' => 'eloquent',
            'model' => Vinkas\Firebase\Auth\User::class,
        ],
        /**** ****/
    ],
```


**Add required routes to your `app/Http/routes.php` file like below**

```
Route::get('auth', 'Vinkas\Firebase\Auth\Http\AuthController@getAuth')->name('getAuth');
Route::post('auth', 'Vinkas\Firebase\Auth\Http\AuthController@postAuth')->name('postAuth');
Route::get('logout', 'Vinkas\Firebase\Auth\Http\AuthController@logout')->name('logout');
```

**Now open `/auth` (ex: `http://example.com/auth`) page in your app to see firebase auth live in action**