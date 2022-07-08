1. `Route::group(array<string, string>)` 的陣列內容需要換行，並且每個屬性結尾都要附加 `,` 分號，範例：
```php
Route::group([
    'prefix' => 'admin',
    'as' => 'admin.',
    'middleware' => 'admin',
], function () {
  // ...
});
```

2. 路由規範統一制定 `Route::any(string, [class, string])` 不換行，其他屬性接在下一行，例如 `->name()`
```php
// Authentication
Route::post('logout', [LoginController::class, 'logout'])
  ->name('logout');
```

3. 路由屬性內容如果是陣列就必須換行，如果是字串則不用，範例：
```php
// middleware 內容是陣列
Route::get('email/verify/{id}/{hash}', [VerificationController::class, 'verify'])
    ->name('verification.verify')
    ->middleware([
        'signed', 'throttle:6,1',
    ]);

// middleware 內容是字串
Route::post('email/resend', [VerificationController::class, 'resend'])
    ->name('verification.resend')
    ->middleware('throttle:6,1');
```

4. 路由如果包含 `breadcrumbs` 資訊，`$trail` 的內容如果含運算子兩個以上則需換行，範例：
```php
Route::get('enable', [TwoFactorAuthenticationController::class, 'create'])
    ->name('create')
    ->breadcrumbs(function (Trail $trail) {
        $trail->parent('frontend.user.account')
            ->push(
                __('Enable Two Factor Authentication'),
                route('frontend.auth.account.2fa.create')
            );
    });
```