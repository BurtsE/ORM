# Приложение ORM

Приложение Spring Boot, предоставляющее REST API для управления пользователями, курсами, уроками, модулями, викторинами, вопросами, тегами, профилями, регистрацией, отправкой материалов, вариантами ответов, отзывами о курсах и викторинах.

## Необходимые условия
- Docker 24+
- (необязательно) Docker Compose 2+

## Архитектурные слои:
- Controllers — REST API endpoints
- DTO - Data Transfer objects (request, response, nested)
-  DAO — Модели данных (JPA сущности + валидация)
-  Exceptions - Кастомные ошибки
-  Repositories — Доступ к данным (Spring Data JPA)
-  Services — Бизнес-логика приложения (транзакции)
-  Resources — Конфигурация и миграции БД (Liquibase)

## Сборка и запуск с помощью Docker

Сборка образа:

```
docker build -t orm-app:latest .
```

Запустите контейнер (профиль по умолчанию: dev):

```
docker run --rm -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev orm-app:latest
```

При необходимости переопределите параметры JVM:

```
запуск docker -rm -p 8080:8080 -e JAVA_OPTS="-Xms256m -Xmx512m" orm-app:latest
```

При использовании docker-compose (пример файла compose существует в репозитории):

```
docker compose up -build
```


## Профили конфигурации

Приложение предоставляет следующие конфигурационные файлы:
- src/main/resources/application.yml
- src/main/resources/application-dev.yml
- src/main/resources/application-test.yml

Выберите профиль через env var:
- SPRING_PROFILES_ACTIVE=dev (по умолчанию в Dockerfile)
- SPRING_PROFILES_ACTIVE=test


## Обзор API

Конечные точки API определяются классами контроллеров, расположенными в папке `src/main/java/org/example/controller`. Фактические пути и методы HTTP могут отличаться в зависимости от аннотаций внутри этих контроллеров.

- TagController: операции CRUD и вывода списка тегов. Примеры путей могут включать:
  - GET /api/tags
  - GET /api/tags/{id}
  - POST /api/tags
  - PUT /api/tags/{id}
  - DELETE /api/tags/{id}

- QuizController: управление викторинами и, возможно, связанными с ними вопросами.
  - GET /api/quizzes
  - GET /api/quizzes/{id}
  - POST /api/quizzes
  - PUT /api/quizzes/{id}
  - DELETE /api/quizzes/{id}

- UserController: управление пользователями и профилями.
  - GET /api/users
  - GET /api/users/{id}
  - POST /api/users
  - PUT /api/users/{id}
  - DELETE /api/users/{id}

- CourseController: управление курсами и связанными с ними модулями/уроками.
  - GET /api/courses
  - GET /api/courses/{id}
  - POST /api/courses
  - PUT /api/courses/{id}
  - DELETE /api/courses/{id}

- LessonController: управление уроками.
  - GET /api/lessons
  - GET /api/lessons/{id}
  - POST /api/lessons
  - PUT /api/lessons/{id}
  - DELETE /api/lessons/{id}

- ModuleController: управление модулями.
  - GET /api/modules
  - GET /api/modules/{id}
  - POST /api/modules
  - PUT /api/modules/{id}
  - DELETE /api/modules/{id}

- ProfileController: управление профилями пользователей.
  - GET /api/profiles
  - GET /api/profiles/{id}
  - POST /api/profiles
  - PUT /api/profiles/{id}
  - DELETE /api/profiles/{id}

- CategoryController: управление категориями.
  - GET /api/categories
  - GET /api/categories/{id}
  - POST /api/categories
  - PUT /api/categories/{id}
  - DELETE /api/categories/{id}

- QuestionController: управление вопросами.
  - GET /api/questions
  - GET /api/questions/{id}
  - POST /api/questions
  - PUT /api/questions/{id}
  - DELETE /api/questions/{id}

- AssignmentController: управление заданиями.
  - GET /api/assignments
  - GET /api/assignments/{id}
  - POST /api/assignments
  - PUT /api/assignments/{id}
  - DELETE /api/assignments/{id}

- EnrollmentController: управление регистрацией.
  - GET /api/enrollments
  - GET /api/enrollments/{id}
  - POST /api/enrollments
  - PUT /api/enrollments/{id}
  - DELETE /api/enrollments/{id}

- SubmissionController: управление заявками.
  - GET /api/submissions
  - GET /api/submissions/{id}
  - POST /api/submissions
  - PUT /api/submissions/{id}
  - DELETE /api/submissions/{id}

- AnswerOptionController: управление вариантами ответов.
  - GET /api/answer-options
  - GET /api/answer-options/{id}
  - POST /api/answer-options
  - PUT /api/answer-options/{id}
  - DELETE /api/answer-options/{id}

- CourseReviewController: управление отзывами о курсах.
  - GET /api/course-reviews
  - GET /api/course-reviews/{id}
  - POST /api/course-reviews
  - PUT /api/course-reviews/{id}
  - DELETE /api/course-reviews/{id}

- QuizSubmissionController: управление отправкой тестов.
  - GET /api/quiz-submissions
  - GET /api/quiz-submissions/{id}
  - POST /api/quiz-submissions
  - PUT /api/quiz-submissions/{id}
  - DELETE /api/quiz-submissions/{id}

## Локальная разработка (без Docker)

Сборка jar-файла:

```
mvn clean package -DskipTests
```

Запуск jar-файл:

```
java -jar target/*.jar --spring.profiles.active=dev
```
