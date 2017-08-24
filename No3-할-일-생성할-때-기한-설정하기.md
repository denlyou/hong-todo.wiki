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

### 데이터 처리
- due_date컬럼에 저장되도록 모델 수정
  - `ProjectROOT`/app/Task.php 파일 수정
    - $fillable 변수에 due_date 컬럼 추가
```php
    protected $fillable = [
      'name',
      'due_date' // 완료일
    ];
```
- due_date컬럼에 만료일 저장되도록 컨트롤러 수정
  - `ProjectROOT`/app/Http/Controllers/TaskController.php 파일 수정
    - store 메소드에 저장하도록 추가
```php
    public function store(StoreTaskRequest $request) {
        $request->user()->tasks()->create([
            'name' => $request->name,
            'due_date' => $request->due_date // 완료일 추가
        ]);

        return redirect('/tasks');
    }
```

- D-day 구하는 메소드 추가
  - `ProjectROOT`/app/Task.php 파일 수정
    - getDdays($now) 메소드 추가
```php
    /* D-Day 구하기 */
    public function getDdays( $now )
    {
        date_default_timezone_set('Asia/Seoul'); // 한국시간 문제
        // return ;
        $result = "UNLIMIT";
        if ( isset($this->due_date) ) {
          $now_date = date('Y-m-d', $now);
          $due_date = substr($this->due_date, 0,10);
          if ( $now_date == $due_date ) return "D-Day";
          $_days = (strtotime($due_date.' 00:00:00')-strtotime($now_date.' 00:00:00')) / 86400 ; // 24*60*60
          if ($_days < 0) { // 지났으면 D+
            $result = "D-".abs($_days);
          }else{ //
            $result = "D+".abs($_days);
          }
        }
        return $result;
    }
```

- 현재 시간은 한번만 구해서 전달하도록 컨트롤러 수정 
  - `ProjectROOT`/app/Http/Controllers/TaskController.php 파일 수정
    - index() 메소드 수정
```php
    public function index(Request $request) {
        $task = null;

        return view('tasks.index', [
            'tasks' => $this->tasks->forUser($request->user()),
            'task' => $task,
            'now' => time() // 현재시간
        ]);
    }
```

### 날짜 표시
- bootstrap 라벨 컴포넌트 사용하여 dday 표시 + 툴팀 컴포넌트 사용하여 만료시간 표시
  - `ProjectROOT`/resources/views/tasks/index.blade.php
```html
<!-- 등록시간과 제목 사이에 추가 -->

  <!-- D-Day 라벨 표시 -->
  <td class="table-text">
    <div>
      <span>{{ $task->getFormattedDate($task) }}</span>
      <span class="label label-default" data-toggle="tooltip" data-placement="top" title="{{ $task->due_date }}">{{ $task->getDdays($now) }}</span>
      {{ $task->name }}
    </div>
  </td>

```

- 툴팁 동작하도록 스크립트 추가
  - `ProjectROOT`/resources/views/tasks/index.blade.php
```html
@section('append_scripts')
  <script type="text/javascript">
  $( document ).ready(function() { // console.log('document-ready!');
    $('[data-toggle="tooltip"]').tooltip(); // 툴팁 작동 (bootstrap)
    $('#due-date').datetimepicker({format: 'YYYY-MM-DD HH:mm:ss'}); // 데이터 피커 작동
  });
  </script>
@endsection
```

