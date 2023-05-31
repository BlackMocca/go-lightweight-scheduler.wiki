## Environment
| Key  | ExampleValue | Description |
| ------------- | ------------- | ------------- |
| API_AUTH_ADAPTER  | [`basicauth`,`apikey`]  | กำหนดว่าจะใช้ basicauth หรือ apikey ในการ verify |
| API_AUTH_BASIC_AUTH_USERNAME  |  admin | username ที่ใช้สำหรับ basicauth |
| API_AUTH_BASIC_AUTH_PASSWORD  |  admin@1234 | password ที่ใช้สำหรับ basicauth |
| API_AUTH_API_KEY_NAME  |  apikey | ชื่อของ KEY ที่ใช้บน `request.header` |
| API_AUTH_API_KEY_VALUE  |  dbbb9d9923e4 | ค่าของ APIKEY ที่ใช้ verify จาก `request.header` |

## Authorization
- Requires one of `basic auth` or `apikey`
 
## Scheduler
### `GET /v1/schedulers`
ดึงข้อมูลที่ schedule ทำงาน

Example Request
```
curl --location --request GET 'http://127.0.0.1:3000/v1/schedulers' \
--header 'apikey: dbbb9d9923e4' \
--header 'Content-Type: application/json' 
```
Response
```json
{
   "schedulers": [     
        {
            "name": "example_work_without_cronjob",
            "cronjob_expression": "*/1 * * * *",
            "is_running": true,
            "arguments": {
               "static": "dynamicconfig"
            },
            "last_run": "2023-05-31T20:06:00+07:00",
            "next_run": "2023-05-31T20:06:00+07:00",
            "previous_run": "2023-05-31T20:06:00+07:00",
            "config": {
                "max_active_concurrent": 32,
                "retry_times": 0,
                "retry_delay": 0,
                "job_timeout": 0,
                "job_mode": 1,
                "is_handle_on_success": false,
                "is_handle_on_error": false
            },
            "tasks": [
                {
                    "execution_name": "GolangExecutor",
                    "name": "test1",
                    "type": "BASE_TASK"
                }
            ]
        }
    ]
}
```

### `GET /v1/scheduler/:name`
ดึงข้อมูลที่ schedule ทำงาน

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| name  | string  | ชื่อของ scheduler |


```
{
    "scheduler": {
        "name": "example_golang_executor",
        "cronjob_expression": "*/5 * * * *",
        "is_running": true,
        "arguments": {
            "hi": "world"
        },
        "last_run": "2023-05-31T20:10:00+07:00",
        "next_run": "2023-05-31T20:15:00+07:00",
        "previous_run": "2023-05-31T20:05:00+07:00",
        "config": {
            "max_active_concurrent": 32,
            "retry_times": 0,
            "retry_delay": 0,
            "job_timeout": 0,
            "job_mode": 1,
            "is_handle_on_success": true,
            "is_handle_on_error": true
        },
        "tasks": [
            {
                "execution_name": "GolangExecutor",
                "name": "testfoo1",
                "type": "BASE_TASK"
            },
            {
                "execution_name": "GolangExecutor",
                "name": "testfoo2",
                "type": "BASE_TASK"
            }
        ]
    }
}
```

### `POST /v1/scheduler/triggers`
trigger scheduler ให้ทำงานทันที หรือสามารถตั้งค่าเวลาได้

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| name  | string  | ชื่อของ scheduler |
| execute_datetime | string | กำหนดเวลาที่จะให้ trigger ถ้าหากน้อยกว่าเวลาปัจจุบัน จะทำการ trigger ทันที |
| config | [null, map] | เป็น dynamic value ใช้สำหรับทำ logic ใน task 

```
{
    "job_id": "eb8f2e38-6c34-4161-b067-c0078fa96b34"
}
```

## Job
### `GET /v1/job/:job_id`
ดึงข้อมูลรายละเอียดของ job 

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| job_id  | string  | รหัสของ job_id |


```
{
    "job": {
        "scheduler_name": "example_work_without_cronjob",
        "job_id": "eb8f2e38-6c34-4161-b067-c0078fa96b34",
        "status": "SUCCESS",
        "start_datetime": "2023-05-31T20:19:00Z",
        "end_datetime": "2023-05-31T20:19:00.072134Z",
        "created_at": "2023-05-31T20:18:46.797703Z",
        "updated_at": "2023-05-31T20:19:00.072134Z",
        "trigger": {
            "scheduler_name": "example_work_without_cronjob",
            "execute_datetime": "2023-05-31T20:19:00+07:00",
            "job_id": "eb8f2e38-6c34-4161-b067-c0078fa96b34",
            "config": {
                "trigger_only1": "hello"
            },
            "type": "EXTERNAL",
            "is_trigger": true,
            "is_active": true,
            "created_at": "2023-05-31T20:18:34.906987Z",
            "updated_at": "2023-05-31T20:18:34.906987Z"
        },
        "job_running_tasks": [
            {
                "id": 530,
                "scheduler_name": "example_work_without_cronjob",
                "job_id": "eb8f2e38-6c34-4161-b067-c0078fa96b34",
                "status": "SUCCESS",
                "name": "test1",
                "type": "BASE_TASK",
                "execution_name": "GolangExecutor",
                "start_datetime": "2023-05-31T20:19:00.06156Z",
                "end_datetime": "2023-05-31T20:19:00.069584Z",
                "created_at": "2023-05-31T20:19:00.069584Z",
                "updated_at": "2023-05-31T20:19:00.069584Z",
                "exception": "",
                "stacktrace": ""
            }
        ]
    }
}
```
