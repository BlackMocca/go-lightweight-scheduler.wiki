## Requirement
- Required database postgres or mongodb and you must create database before running app
- This program running with docker
- [`Migrate` Has download binary for migrate table in](https://github.com/BlackMocca/migrate)

## Environment
| Key  | ExampleValue | Description |
| ------------- | ------------- | ------------- |
| API_AUTH_ADAPTER  | [`basicauth`,`apikey`]  | กำหนดว่าจะใช้ basicauth หรือ apikey ในการ verify |
| API_AUTH_BASIC_AUTH_USERNAME  |  admin | username ที่ใช้สำหรับ basicauth |
| API_AUTH_BASIC_AUTH_PASSWORD  |  admin@1234 | password ที่ใช้สำหรับ basicauth |
| API_AUTH_API_KEY_NAME  |  apikey | ชื่อของ KEY ที่ใช้บน `request.header` |
| API_AUTH_API_KEY_VALUE  |  dbbb9d9923e4 | ค่าของ APIKEY ที่ใช้ verify จาก `request.header` |
