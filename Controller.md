### 방법
1) 설정 파일(config/voyager.php)에서 "controllers"의 'namespace'를   
`TCG\\Voyager\\Http\\Controllers` 에서 원하는 namespace 명으로 변경한다  
(`App\\Http\\Controllers\\Voyager` 를 권장함)
2) 아래 명령어를 사용하여 `{project}/app/Http/Controller` 디렉터리에   
voyager 기본 Controller를 publish 한다(overriding 해서 사용)
```
php artisan voyager:controllers
```
