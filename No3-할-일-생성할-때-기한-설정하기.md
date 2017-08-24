## No3 할 일 생성할 때 기한 설정하기
> [사공이 많은 할일 목록 애플리케이션 기능 목록](https://docs.google.com/spreadsheets/d/11WQDfvgTCVr6ciEZcNvdnsOWow_m7ygDC9w6EnxbO2g/edit#gid=0)

### database의 due_date 컬럼 추가
- .env 파일에 DB 접속 정보 설정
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
> `ProjectROOT`/app/Providers/AppServiceProvider.php' 파일의 boot() 메소드에 추가
```php
use Illuminate\Support\Facades\Schema;
  // ...
  public function boot(){
    Schema::defaultStringLength(191); // MariaDB 인덱스 길이 문제
  }
```

### 날짜 선택 UI
- 라이브러리 [Bootstrap 3 Datepicker v4](http://eonasdan.github.io/bootstrap-datetimepicker/) 추가
  - `ProjectROOT`/public/css/bootstrap-datetimepicker.min.css
  - `ProjectROOT`/public/js/bootstrap-datetimepicker.min.js

- 의존성(?)라이브러리 [Moments.js](https://momentjs.com/)도 추가
  - `ProjectROOT`/public/js/moment.js

- 레이아웃 스타일 `@yield('append_css')`와 `@yield('append_scripts')` 추가
  - `ProjectROOT`/resources/views/layouts/app.blade.php
```html
<!-- head 태그 사이 -->
    <!-- Styles -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet">
    {{-- <link href="{{ elixir('css/app.css') }}" rel="stylesheet"> --}}
    @yield('append_css')

<!-- 하단 </body> 직전 -->
    <!-- JavaScripts -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
    {{-- <script src="{{ elixir('js/app.js') }}"></script> --}}
    @yield('append_scripts')

```
  - `ProjectROOT`/resources/views/tasks/index.blade.php
```html
@section('append_css')
  <link href="{{ elixir('css/bootstrap-datetimepicker.min.css') }}" rel="stylesheet">
@endsection

// @section('content') ~ @endsection

@section('append_scripts')
  <script src="{{ elixir('js/moment.js') }}"></script>
  <script src="{{ elixir('js/bootstrap-datetimepicker.min.js') }}"></script>
  <script type="text/javascript">
  $( document ).ready(function() { // console.log('document-ready!');
    $('#due-date').datetimepicker({format: 'YYYY-MM-DD HH:mm:ss'}); // 데이터 피커 작동
      // 부트스트랩 데이트 피커 : https://github.com/Eonasdan/bootstrap-datetimepicker/
  });
  </script>
@endsection
```

- 레이아웃 html에 추가
  - `ProjectROOT`/resources/views/tasks/index.blade.php
  - 이름 입력과 추가 버튼 사이에 사용
```html
<!-- 달력 컴포넌트 -->
  <div class="form-group">
    <label for="due-date" class="col-sm-3 control-label">Due Date</label>

    <div class="col-sm-6">
      <div class='input-group date' id='due-date'>
          <input type='text' class="form-control" name="due_date" />
          <span class="input-group-addon">
              <span class="glyphicon glyphicon-calendar"></span>
          </span>
      </div>
    </div>
  </div>
```

- javascript로 컴포넌트 동작
  - `ProjectROOT`/resources/views/tasks/index.blade.php
```html
@section('append_scripts')
  <script type="text/javascript">
  $( document ).ready(function() { // console.log('document-ready!');
    $('#due-date').datetimepicker({format: 'YYYY-MM-DD HH:mm:ss'}); // 데이터 피커 작동
      // 부트스트랩 데이트 피커 : https://github.com/Eonasdan/bootstrap-datetimepicker/
  });
  </script>
@endsection
```