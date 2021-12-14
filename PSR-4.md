### PSR-4 
***
PHP 표준 권고(PSR)

표준규격은 아래와 같다

`\<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>`

include 대신 use 를 사용하여 편의성이 올라간다.

***
`트리구조`
```
laravel.dev/psr4_test
├── app
│   ├── FirstClass.php
│   └── Other
│       ├── OtherClass.php
│       └── SecondClass.php
├── composer.json
├── composer.lock
└─── index.php
```
`composer.json`
```json
{
  "require": {
    "php": ">=5.6.0"
  },
  "autoload": {
    "psr-4": {
      "App\\": "app/" //네임스페이스 설정 
    }
  },
}
```
설정후 컴포저를 실행 해줘야한다 

`$ composer dump-autoload`

실행후 /vendor/composer/autoload_psr4.php 파일을 보면 내가 설정한 네임스페이스가 적용 되어있다.

`FirstClass.php`
```php
<?php

namespace App; //app/과 같은취급

class FirstClass //클래스선언

{
    public function CodeTest()
    {
        return "FirstClass::CodeTest called";
    }

    public static function sCodeTest()
    {
        return "FirstClass::sCodeTest called";
    }
}
```
`SecondClass.php`
```php
<?php
namespace App\Other; //app/other

class SecondClass
{
    public function CodeTest()
    {
        return "SecondClass::CodeTest called";
    }

    public static function sCodeTest()
    {
        return "SecondClass::sCodeTest called";
    }

}
```
`OtherClass.php`
```php
<?php
namespace App\Other; // app/other

class OtherClass
{
    public static function CodeTest()
    {
        return "OtherClass::CodeTest";
    }
}
```
``index.php``
```php
<?php
require './vendor/autoload.php'; // 선언해 줌으로써 psr-4에 명시해줬던 네임스페이스를 자동으로 불러와준다 /app

use App\FirstClass; //includ_once(G5PATH."/app/FirstClass.php") 와 같다
use App\Other\SecondClass;
use App\Other\OtherClass;

print_r(FirstClass::sCodeTest());
print_r(SecondClass::sCodeTest());

$first = new FirstClass();
print_r($first->CodeTest());

$second = new SecondClass();
print_r($second->CodeTest());

print_r(OtherClass::CodeTest());
```
지금은 사용하고 있지 않지만 앞으로 진행할 라라벨 프로젝트에서는 꼭 사용해야겠다

출처 : https://smaugflare.blogspot.com/2017/05/php-psr-4.html