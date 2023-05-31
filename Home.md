## Requirement
- Required database postgres or mongodb and you must create database before running app
- This program running with docker image

## Environment
| Key  | ExampleValue | Description |
| ------------- | ------------- | ------------- |
| APP_PORT  | 3000  | กำหนดว่า port ที่จะใช้รัน web service |
| API_AUTH_ADAPTER  | [`basicauth`,`apikey`]  | กำหนดว่าจะใช้ basicauth หรือ apikey ในการ verify |
| API_AUTH_BASIC_AUTH_USERNAME  |  admin | username ที่ใช้สำหรับ basicauth |
| API_AUTH_BASIC_AUTH_PASSWORD  |  admin@1234 | password ที่ใช้สำหรับ basicauth |
| API_AUTH_API_KEY_NAME  |  apikey | ชื่อของ KEY ที่ใช้บน `request.header` |
| API_AUTH_API_KEY_VALUE  |  dbbb9d9923e4 | ค่าของ APIKEY ที่ใช้ verify จาก `request.header` |
| API_AUTH_API_KEY_VALUE  |  dbbb9d9923e4 | ค่าของ APIKEY ที่ใช้ verify จาก `request.header` |
| MIGRATE_TABLE | [false,true] | กำหนด เมื่อรัน application จะให้ migrate table หรือไม่ |
| DATABASE_ADAPTER | [postgres, mongodb] | กำหนดให้ใช้ฐานข้อมูล ประเภทใด `mongodb not support` |
| DATABASE_URL | connectionstring | เชื่อมต่อ​ฐานข้อมูลผ่าน connection string |
| ENABLED_DAG_EXAMPLE | [false,true] | กำหนดว่า ไฟล์ example จะให้ใช้งานหรือไม่ |

### Example ENV
```
APP_PORT=3000

API_AUTH_ADAPTER=apikey
API_AUTH_BASIC_AUTH_USERNAME=admin
API_AUTH_BASIC_AUTH_PASSWORD=admin@1234
API_AUTH_API_KEY_NAME=apikey
API_AUTH_API_KEY_VALUE=dbbb9d9923e4

MIGRATE_TABLE=false
DATABASE_ADAPTER=postgres
DATABASE_URL=postgres://postgres:admin@scheduler-pg-db:5432/scheduler?sslmode=disable&idle_in_transaction_session_timeout=10000&idle_session_timeout=5000

ENABLED_DAG_EXAMPLE=true
```
### Example DatabaseURL
```postgres
postgres://postgres:admin@scheduler-pg-db:5432/scheduler?sslmode=disable&idle_in_transaction_session_timeout=10000&idle_session_timeout=5000
```
```mongodb
mongodb://user:pass@scheduler-mongo-db:27017/scheduler?ssl=false
```