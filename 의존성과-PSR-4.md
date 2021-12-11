의존성 👍 

`컴포저는 PHP 의존성 관리 도구이다. 프로젝트에서 요구하는 의존 라이브러리를 선언하고 프로젝트에 설치하는 것을 도와준다.`

의존성 관리
컴포저는 패키지 관리자가 아니다. 그렇다, "패키지"나 라이브러리를 다루기는 하지만 프로젝트 단위로 관리하고 프로젝트 디렉토리 (예: vendor) 안에서 설치 한다. 기본적으로 절대 전역 설치하지는 않는다. 그래서 의존성 관리자이다.

컴포저는 다음과 같은 문제를 해결 해 준다.

1.  몇몇 라이브러리에 의존하는 프로젝트가 있다.
1.  어떤 라이브러리는 다른 라이브러리에 의존적이다.
1.  의존성을 선언한다.
1.  컴포저는 설치에 필요한 패키지의 버전을 찾아서 설치한다 (프로젝트에 다운 받는 것을 의미한다).

의존성 선언
프로젝트를 생성하고 로그 기록하는 라이브러리가 필요하다고 해보자. monolog를 사용하기로 결정했다. 프로젝트에 추가하기 위해 해야 할 일은 composer.json 파일에 프로젝트 의존성을 선언하는 것이다.

{
 "require": {
  "monolog/monolog": "1.2.*"
 }
}
우리는 프로젝트가 어떤 monolog/monolg 패키지를 요구하는지 간단하게 작성했다. 모든 버전은 1.2로 시작한다.

시스템 요구

`컴포저는 PHP 5.3.2 이상이어야 동작한다. 몇몇 세심한 PHP 설정과 컴파일 표시가 필요하지만 설치 프로그램을 진행할 때 호환성에 대한 경고가 표시 된다.`

지역설치

`curl -sS https://getcomposer.org/installer | php`

전역 설치

`curl -sS https://getcomposer.org/installer | php`
`mv composer.phar /usr/local/bin/composer`

컴포저 이용하기

`php composer.phar install`


오토로딩


`require __DIR__ . '/vendor/autoload.php';`

PSR-4 네임스페이스 규칙 👍 


psr-4는 위의 컴포저 의존성과 밀접한 관계가 있다.
PHP5에 오토로딩 기능이 추가되었지만 라이브러리를 오토로딩하려면 직접 spl_autoload_register 메소드를 호출하여 일일이 등록해야 한다. 
외부 라이브러리를 사용할 경우 일일이 이를 등록하는 것은 만만한 작업이 아니다.

PSR-4 는 PSR-0 을 대체하는 새로운 오토로딩 표준으로 다음과 같이 정규화된 클래스 이름(FQCN; Fully Qualified Class Name) 을 규정하고 있으며 이를 준수하여 패키지를 개발할 경우 패캐지 관리자인 컴포저를 통해 손쉽게 의존성 있는 모든 패키지를 로딩할 수 있다.


`\<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>`

위의 규칙을 지키면 include_once 대신에 use를 사용하여 훨씬 편하게 개발 할 수 있다


`use App\FirstClass;`
`use App\Other\SecondClass;`
`use App\Other\OtherClass;`


사실 아직 잘 모르겠다 
