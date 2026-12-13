# ER-диаграмма базы данных

Диаграмма отражает основные сущности проектируемой информационной системы и связи между ними.

~~~mermaid
erDiagram
    ROLES ||--o{ USERS : assigns
    USERS ||--o{ USER_SESSIONS : opens
    USERS ||--o{ AUDIT_LOGS : generates
    SECTIONS ||--o{ TOPICS : contains
    TOPICS ||--o{ MATERIALS : includes
    USERS ||--o{ MATERIALS : authors
    TOPICS ||--o{ CODE_EXAMPLES : contains
    MATERIALS ||--o{ CODE_EXAMPLES : supplements
    TOPICS ||--o{ TASKS : contains
    TASKS ||--o{ TASK_SUBMISSIONS : receives
    USERS ||--o{ TASK_SUBMISSIONS : submits
    USERS ||--o{ TASK_SUBMISSIONS : checks
    USERS ||--o{ USER_PROGRESS : has
    TOPICS ||--o{ USER_PROGRESS : tracks
    TOPICS ||--o{ TESTS : contains
    TESTS ||--o{ QUESTIONS : includes
    QUESTIONS ||--o{ ANSWER_OPTIONS : offers
    TESTS ||--o{ TEST_ATTEMPTS : has
    USERS ||--o{ TEST_ATTEMPTS : completes
    TEST_ATTEMPTS ||--o{ TEST_ATTEMPT_ANSWERS : stores
    QUESTIONS ||--o{ TEST_ATTEMPT_ANSWERS : answered
    ANSWER_OPTIONS ||--o{ TEST_ATTEMPT_ANSWERS : selected
~~~

## Сущности

В модели предусмотрено 16 таблиц:

1. roles
2. users
3. user_sessions
4. audit_logs
5. sections
6. topics
7. materials
8. code_examples
9. tasks
10. task_submissions
11. user_progress
12. tests
13. questions
14. answer_options
15. test_attempts
16. test_attempt_answers

SQL-описание таблиц и внешних ключей находится в [database/schema.sql](../database/schema.sql).
