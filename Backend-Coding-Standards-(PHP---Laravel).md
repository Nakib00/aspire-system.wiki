# Backend Coding Standards (PHP / Laravel)

This page defines the coding standards for the ASPIRE backend. Every team member should follow these rules so that the codebase stays consistent, secure, and easy to review.

---

## 1. Project Structure

Laravel already provides a default layout. Keep the team's additions inside it and group role-specific code by module.

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── SuperAdmin/        Nakib
│   │   ├── CenterAdmin/       Joy
│   │   ├── Teacher/           Ataur
│   │   ├── Parent/            Farhana
│   │   └── Student/           Azmann
│   ├── Middleware/            Role checks, custom guards
│   ├── Requests/              Form Request validation classes
│   └── Resources/             API response transformers
├── Models/                    Eloquent models
├── Services/                  Business logic
├── Policies/                  Authorization rules
└── Providers/
config/
database/
├── migrations/
├── seeders/
└── factories/
routes/
├── web.php
└── api.php
resources/views/               Blade templates (grouped by role)
tests/
├── Unit/
└── Feature/
```

---

## 2. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Controller | PascalCase, ends with `Controller` | `AttendanceController` |
| Model | Singular, PascalCase | `Student`, `FeeInvoice` |
| Migration table | Plural, snake_case | `fee_invoices` |
| Database column | snake_case | `due_date`, `center_id` |
| Route name | dot notation, lowercase | `teacher.attendance.store` |
| Method and variable | camelCase | `getStudents`, `$totalFee` |
| Constant | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| Service class | PascalCase, ends with `Service` | `FeeCalculationService` |
| Form Request | PascalCase, starts with the action | `StoreAttendanceRequest` |
| Policy | PascalCase, ends with `Policy` | `AssignmentPolicy` |

Names must describe the purpose, not the implementation. Use `markAttendance()`, not `doStuff()`.

---

## 3. Controllers

Controllers receive a request, call a service, and return a response. They must stay thin.

```php
<?php

namespace App\Http\Controllers\Teacher;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreAttendanceRequest;
use App\Services\AttendanceService;

class AttendanceController extends Controller
{
    public function __construct(private AttendanceService $attendanceService)
    {
    }

    public function store(StoreAttendanceRequest $request)
    {
        $this->attendanceService->markAttendance($request->validated());

        return redirect()
            ->route('teacher.attendance.index')
            ->with('success', 'Attendance saved successfully.');
    }
}
```

Rules:

- One controller per resource. Do not create controllers with more than about 7 public methods.
- Use resource methods (`index`, `show`, `store`, `update`, `destroy`) where possible.
- Do not write database queries or business logic directly in controllers. Move them into services.
- Use dependency injection through the constructor.

---

## 4. Models

- Use Eloquent models for all database access. Avoid raw SQL unless it is necessary for performance, and document it when used.
- Define `$fillable` for every model. Never use `$guarded = []`.
- Define relationships clearly, such as `hasMany`, `belongsTo`, and `belongsToMany`.
- Hide sensitive fields such as passwords using `$hidden`.
- Use casts for dates, booleans, and JSON fields.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class FeeInvoice extends Model
{
    protected $fillable = [
        'student_id',
        'amount',
        'due_date',
        'status',
    ];

    protected $casts = [
        'due_date' => 'date',
        'amount' => 'decimal:2',
    ];

    public function student()
    {
        return $this->belongsTo(Student::class);
    }
}
```

---

## 5. Services

- Put business logic in `app/Services`. One service per domain, such as `AttendanceService` or `FeeService`.
- Services must not return HTML or depend on the request object. Pass plain data instead.
- Wrap multi-step database changes in a transaction.

```php
<?php

namespace App\Services;

use App\Models\Attendance;
use Illuminate\Support\Facades\DB;

class AttendanceService
{
    public function markAttendance(array $data): void
    {
        DB::transaction(function () use ($data) {
            foreach ($data['students'] as $studentId => $status) {
                Attendance::updateOrCreate(
                    [
                        'student_id' => $studentId,
                        'date' => $data['date'],
                    ],
                    [
                        'status' => $status,
                        'marked_by' => $data['teacher_id'],
                    ]
                );
            }
        });
    }
}
```

---

## 6. Validation

- Never validate input inside a controller. Use Form Request classes.
- Validate every field that comes from the user, including route parameters and file uploads.
- Write custom error messages when the default message would confuse a user.

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreAttendanceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->role === 'teacher';
    }

    public function rules(): array
    {
        return [
            'date' => ['required', 'date', 'before_or_equal:today'],
            'students' => ['required', 'array'],
            'students.*' => ['required', 'in:present,absent,late'],
        ];
    }

    public function messages(): array
    {
        return [
            'students.required' => 'Please mark attendance for at least one student.',
        ];
    }
}
```

---

## 7. Routing

- Put web routes in `routes/web.php` and API routes in `routes/api.php`.
- Group routes by role using middleware and route prefixes.
- Name every route. Use the pattern `role.resource.action`.

```php
Route::middleware(['auth', 'role:teacher'])
    ->prefix('teacher')
    ->name('teacher.')
    ->group(function () {
        Route::get('attendance', [AttendanceController::class, 'index'])
            ->name('attendance.index');
        Route::post('attendance', [AttendanceController::class, 'store'])
            ->name('attendance.store');
    });
```

---

## 8. Authorization and Security

- Check the user's role with middleware, and check ownership with Policies. Example: a parent may view only their own child's records.
- Never trust hidden fields or client-side checks alone. Always verify on the server.
- Use Laravel's built-in protections. Do not disable CSRF protection.
- Never store plain-text passwords. Use `Hash::make()`.
- Keep secrets in the `.env` file. Never commit `.env` to Git.
- Escape output in Blade with `{{ }}`. Use `{!! !!}` only for trusted content.

```php
<?php

namespace App\Policies;

use App\Models\Student;
use App\Models\User;

class StudentPolicy
{
    public function view(User $user, Student $student): bool
    {
        return $user->role === 'parent' && $student->parent_id === $user->id;
    }
}
```

---

## 9. Error Handling and Responses

- Do not expose stack traces or database errors to users. Show a friendly message.
- Log unexpected errors with `Log::error()`, including useful context.
- Return consistent JSON responses for API routes:

```json
{
  "success": true,
  "message": "Attendance saved successfully.",
  "data": {}
}
```

- Use correct HTTP status codes: `200` success, `201` created, `401` unauthenticated, `403` forbidden, `404` not found, `422` validation error.

---

## 10. Database and Migrations

- Every schema change must be a migration. Never edit the database manually.
- Never edit a migration that has already been merged. Create a new migration instead.
- Add foreign keys and indexes for columns used in lookups, such as `student_id` and `center_id`.
- Use seeders and factories for test and demo data.

```php
Schema::create('fee_invoices', function (Blueprint $table) {
    $table->id();
    $table->foreignId('student_id')->constrained()->cascadeOnDelete();
    $table->decimal('amount', 10, 2);
    $table->date('due_date');
    $table->enum('status', ['unpaid', 'paid', 'overdue'])->default('unpaid');
    $table->timestamps();
});
```

---

## 11. Formatting

- Follow PSR-12 coding style.
- Indentation: 4 spaces.
- Opening braces for classes and methods go on the next line. Control structure braces stay on the same line.
- Use single quotes for plain strings and double quotes only when interpolating variables.
- Every PHP file starts with `<?php` and must not contain a closing `?>` tag.
- Run Laravel Pint before every commit: `./vendor/bin/pint`.
- Remove unused imports and dead code.

---

## 12. Imports and Namespaces

- Import classes with `use` statements at the top of the file. Do not use fully qualified names inline.
- Sort imports alphabetically.
- Group imports in this order: Laravel framework classes, then `App` classes.

```php
<?php

namespace App\Http\Controllers\Parent;

use App\Http\Controllers\Controller;
use App\Models\Student;
use App\Services\ProgressService;
use Illuminate\Http\Request;
```

---

## 13. Testing

- Every service must have unit tests in `tests/Unit`.
- Every route must have at least one feature test in `tests/Feature`.
- Test names describe the behaviour, for example `test_parent_cannot_view_another_childs_attendance`.
- Run tests before every pull request: `php artisan test`.

