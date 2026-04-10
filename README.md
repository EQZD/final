Auth — /auth
Метод Путь Описание
POST /auth/register Регистрация
POST /auth/login Вход
GET/auth/me Текущий пользователь
Admin — /admin
POST /admin/users/{userId}/make-teacher Назначить пользователя учителем

Courses — /api/courses
POST / · GET / · GET /{id} · PUT /{id} · DELETE /{id}
Modules — /api/modules
POST / · GET / · GET /{id} · GET /by-course/{courseId} · PUT /{id} · DELETE /{id}
Lessons — /api/lessons
POST / · GET / · GET /{id} · GET /by-module/{moduleId} · PUT /{id} · DELETE /{id}
Assignments — /api/assignments
POST / · GET / · GET /{id} · GET /by-lesson/{lessonId} · PUT /{id} · DELETE /{id}
Submissions — /api/submissions
POST / · GET / · GET /{id} · GET /by-assignment/{assignmentId} · GET /by-student/{studentId} · PUT /{id} · DELETE /{id}
Grades — /api/grades
POST / · GET / · GET /{id} · GET /by-submission/{submissionId} · PUT /{id} · DELETE /{id}
Groups — /api/groups
POST / · GET / · GET /{id} · PUT /{id} · DELETE /{id}
Enrollments — /api/enrollments
POST / · GET / · GET /{id} · GET /by-course/{courseId} · GET /by-group/{groupId} · GET /by-student/{studentId} · PUT /{id} · DELETE /{id}
Announcements — /api/announcements
POST / · GET / · GET /{id} · GET /by-course/{courseId} · PUT /{id} · DELETE /{id}
Calendar Events — /api/calendar-events
POST / · GET / · GET /{id} · GET /by-course/{courseId} · GET /by-period · PUT /{id} · DELETE /{id}
