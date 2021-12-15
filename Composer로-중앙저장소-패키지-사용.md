### Composer로 중앙저장소 패키지 사용하기

***
Composer에서는 Packagist 라는 패키지저장소를 운영하고 있습니다. 

저는 그중에서 `Monolog` 라는 로깅 패키지를 컴포저를 이용해서 사용해보겠습니다.

### Monolog 사용

***
우선 Packagist에 접속한다.

![1](https://user-images.githubusercontent.com/78801479/146109780-e1712a04-cc80-4cff-a5ed-94cb19deda33.png)

그후 monolog 검색

![2](https://user-images.githubusercontent.com/78801479/146109784-0b58910e-b32f-4d44-b8a5-477e13b98efb.png)

검색후 클릭하여 들어가면 정보와 요구사항등이 나온다

![3](https://user-images.githubusercontent.com/78801479/146109788-3bec4443-390b-4759-a209-e2af69200859.png)

아래로 스크롤하면 install 하는법과 사용방법이 나온다

![4](https://user-images.githubusercontent.com/78801479/146109792-355ac231-2be6-4297-8842-f9fa3ac886b1.png)

### 실습

***
blog dir에서 `$ composer require monolog/monolog/` 커맨드 입력

monolog.blade.php 파일 생성 후 경로지정

![image](https://user-images.githubusercontent.com/78801479/146110824-da46f6b1-1348-49d1-a18f-abf34422ca3b.png)

홈페이지를 새로고침 후

![image](https://user-images.githubusercontent.com/78801479/146110989-9ae88d7e-2fea-4500-987c-282872cc967a.png)

폴더를 보면 app.log가 생성되어있다

![image](https://user-images.githubusercontent.com/78801479/146111038-c3b397ad-c4aa-48aa-9f50-69add96e3cd9.png)

내부에 로그가 찍힌것을 확인 할 수 있습니다

![image](https://user-images.githubusercontent.com/78801479/146111075-0f628fa8-0e21-4627-bb9c-56db2bf44439.png)

참조 : https://packagist.org/