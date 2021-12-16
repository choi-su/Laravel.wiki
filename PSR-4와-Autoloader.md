### PSR-4 와 Autoloader
***
### 개요
PHP 표준 권고(PSR)

정규화 된 클래스 이름의 형식은 아래와 같다.

`\<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>` ;

ex) `Namespace \App\Other` ;

`use \App\Other\SecondClass` ;

위의 규격을 준수하여 개발시 php5.10 버전부터 내장된 spl_autoload_register() 함수를 이용하여 경로설정을 쉽게할 수 있다. 

하지만 spl_autoload_register()를 호출하여 일일이 등록해야 하지만, 컴포저는 자체적으로 /vendor/autoload.php 에서 기능을 제공한다.

네임스페이스와 오토로더를 사용하지 않을경우 아래처럼 코드를 작성해야한다.

```php
#index.php
include_once __DIR__"/app/FirstClass.php";
include_once __DIR__"/app/other/SecondClass.php"; 
include_once __DIR__"/app/other/OtherClass.php";

$var = new FirstClass();
$var-> CodeTest();
```
네임스페이스와 오토로더를 사용할 경우 아래처럼 작성가능하다
```php
#index.php
require __DIR__"/vendor/autoload.php";

use \App\FirstClass;
use \App\Other\SecondClass;
use \App\Other\OtherClass;

$var = new FirstClass();
$var-> CodeTest();
```
### PSR-4 적용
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

use App\FirstClass; 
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
출처 : https://studyposting.tistory.com/54