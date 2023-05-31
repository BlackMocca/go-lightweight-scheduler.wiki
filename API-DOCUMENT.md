## Environment
| Key  | ExampleValue | Description |
| ------------- | ------------- | ------------- |
| API_AUTH_ADAPTER  | `basicauth|apikey`  | กำหนดว่าจะใช้ basicauth หรือ apikey ในการ verify |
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

```
