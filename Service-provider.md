### Service provider

***

### 공식문서의 서비스 프로바이더 정의

서비스 프로바이더는 라라벨 애플리케이션의 부팅(부트스트래핑)의 가장 핵심이라고 할 수 있습니다. 여러분의 애플리케이션과 마찬가지로 라라벨의 모든 코어 서비스는 서비스 프로바이더를 통해서 부트스트래핑 됩니다.

그런데 "부트스트래핑" 이란 과연 무엇을 의미하는 것일까요? 일반적으로는 서비스 컨테이너에 바인딩을 등록하는 것을 포함해서 이벤트 리스너, 미들웨어 그리고 라우트등을 등록 하는 것을 의미합니다. 서비스 프로바이더는 애플리케이션 구성의 핵심입니다.

라라벨에 포함되어 있는 config/app.php 파일을 열어 본다면 providers 배열을 볼 수 있을 것입니다. 배열 안에 있는 모든 서비스 프로바이더 클래스가 애플리케이션에 로드됩니다. 대부분의 프로바이더는 "지연된" 프로바이더입니다. 이 말은 모든 요청에 대해서 반드시 로드되지 않고 실제로 필요할 때에 로드 된다는 것을 의미합니다.

위는 공식문서에서의 서비스 프로바이더의 정의입니다.

**_서비스 프로바이더의 역할은 서비스 컨테이너에 바인딩을 등록하는 역할을 합니다._**

### 서비스 프로바이더 작성하기

***
모든 서비스 프로바이더는 Illuminate\Support\ServiceProvider 클래스를 상속받습니다. 
대부분의 서비스 프로바이더는 register 와 boot 메소드를 가지고 있습니다. register 메소드 안에서는 서비스 컨테이너에 등록만을 하도록 합니다. register 메소드안에서는 다른 이벤트 리스너나 라우트 또는 기타 기능의 일부등을 등록하지 말아야 합니다.

아티즌 CLI에서는 make:provider 명령어를 통해서 새로운 프로바이더를 생성할 수 있습니다.

`php artisan make:provider RiakServiceProvider`

공식문서의 예제는 다음과 같습니다.
```php
<?php #RiakServiceProvider.php

namespace App\Providers; //네임스페이스 선언

use Riak\Connection; 
use Illuminate\Support\ServiceProvider; //서비스프로바이더 상속

class RiakServiceProvider extends ServiceProvider 
{ 
    /** 
     * Register bindings in the container. 
     * 
     * @return void 
     */ 
    public function register() 
    { 
        // register Method
        // 이 곳에서는 서비스 컨테이너에 바인딩하는 코드만 작성해야한다.
        $this->app->singleton(Connection::class, function ($app) { 
            return new Connection(config('riak')); 
        }); 
    }
    public function boot()
    {
        // boot Method
        // 다른 모든 서비스 프로바이더들이 등록된 후 호출됨
        // 즉, Bootstrap 이 완료 된 뒤에 호출, 다른 서비스 프로바이더 사용 가능
        // 생성자에 Type-Hinting 으로 의존성 주입도 가능하다.
        view()->composer('view', function () {
            //
        });
    }
} 
```

RiakServiceProvider클래스를 만들고  ServiceProvider를 상속받습니다.
그후 register 메서드를 작성하고 그안에 $this-app을 이용하여 서비스 컨테이너에 등록하고 싶은 클래스를 등록합니다.

 

boot 메소드는 모든 서비스프로바이더의 register가 작업을 수행한 뒤 실행됩니다.

부트스트래핑 과정에 필요한 작업이 있다면 작성하여 사용 하면 됩니다.
마지막으로 config/app.php에 서비스 프로바이더를 등록하여 사용하면 됩니다.

### bindings 와 singletons 속성
***
서비스 프로바이더가 동일한 바인딩 여러개를 등록할때 일일이 등록하는 대신에 bindings 와 singletons 속성을 사용 할 수 있습니다.
```php
<?php

namespace App\Providers;

use App\Contracts\DowntimeNotifier;
use App\Contracts\ServerProvider;
use App\Services\DigitalOceanServerProvider;
use App\Services\PingdomDowntimeNotifier;
use App\Services\ServerToolsProvider;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * All of the container bindings that should be registered.
     *
     * @var array
     */
    public $bindings = [
        ServerProvider::class => DigitalOceanServerProvider::class,
    ];

    /**
     * All of the container singletons that should be registered.
     *
     * @var array
     */
    public $singletons = [
        DowntimeNotifier::class => PingdomDowntimeNotifier::class,
        ServerProvider::class => ServerToolsProvider::class,
    ];
}
```
### 프로바이더 등록하기
***


```php
<? php 
#config/app.php
//...//
'providers' => [
        //...//
        /*
         * Application Service Providers...
         */
        App\Providers\AppServiceProvider::class,
        App\Providers\AuthServiceProvider::class,
        // App\Providers\BroadcastServiceProvider::class,
        App\Providers\EventServiceProvider::class,
        App\Providers\RouteServiceProvider::class,
        
        /*
         * Custom Application Service Providers...
         */
        App\Providers\RiakServiceProvider::class,
       
        //...//
],
```

### 지연된(deferred),서비스 프로바이더
***
지연된 서비스 프로바이더는 말 그대로 서비스 컨테이너에 등록(register) 을 지연시킵니다.
지연시키게 될 경우 프로바이더가 필요할때만 등록을 진행하기때문에 애플리케이션 성능향상에 효과가 있습니다.

프로바이더를 지연(defer) 로딩 하려면, \Illuminate\Contracts\Support\DeferrableProvider 인터페이스를 구현하고 provides 메소드를 정의하면 됩니다. provides 메소드는 프로바이더에 의해서 바인딩이 등록된 서비스 컨테이너를 리턴해야 합니다.
```php
<?php

namespace App\Providers;

use Illuminate\Contracts\Support\DeferrableProvider;//지연구현
use Illuminate\Support\ServiceProvider;
use Riak\Connection;

class RiakServiceProvider extends ServiceProvider implements DeferrableProvider
{
    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        $this->app->singleton(Connection::class, function ($app) {
            return new Connection($app['config']['riak']);
        });
    }

    /**
     * Get the services provided by the provider.
     *
     * @return array
     */
    public function provides()
    {
        return [Connection::class]; //provides 에서는 프로바이더가 등록한 서비스를 리턴하면 됩니다.
    }
}
```

**`Register 메소드 = 이 곳에서는 서비스 컨테이너에 바인딩하는 코드만 작성해야한다.`**

**`Boot 메소드 = 다른 모든 서비스 프로바이더들이 등록된 후 호출됨`**

**`bindings 와 singletons 속성 = 서비스 프로바이더가 동일한 바인딩 여러개를 등록한다면 일일이 등록하는것 대신에 사용가능`**

**`deferred 프로바이더 = 서비스 컨테이너에 등록을 지연시킵니다 애플리케이션 성능향상`**

