## No3 할 일 생성할 때 기한 설정하기
> [사공이 많은 할일 목록 애플리케이션 기능 목록](https://docs.google.com/spreadsheets/d/11WQDfvgTCVr6ciEZcNvdnsOWow_m7ygDC9w6EnxbO2g/edit#gid=0)

### database의 due_date 컬럼 추가
- `php artisan make:migration add_due_date_to_tasks_table --table=tasks`로 Migration 생성
- `ProjectROOT`/database/migrations/`타임스탬프`_add_due_date_to_tasks_table.php 파일 편집
  - up() 메소드에 추가
```php
  Schema::table('tasks', function (Blueprint $table) {
    $table->timestamp('due_date')->nullable()->comment('만료일'); // due_date 컬럼 추가
  });
```
  - down() 메소드에 추가
```php
  Schema::table('tasks', function (Blueprint $table) {
    $table->dropColumn('due_date'); // due_date 컬럼 삭제
  });
```
- `php artisan migrate`로 DB에 컬럼 생성

> **사용중인 mariaDB의 인덱스 길이 문제**
> ``ProjectROOT`/app/Providers/AppServiceProvider.php' 파일의 boot() 메소드에 추가
```php
  public function boot(){
    Schema::defaultStringLength(191); // MariaDB 인덱스 길이 문제
  }
```

