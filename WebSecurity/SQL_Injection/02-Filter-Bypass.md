# SQL 인젝션 필터링 우회 (SQL Injection Filter Bypass)

# MySQL

## 필터링 우회 (Filter Bypass)

### 1. 특수문자 및 주석 (Special Characters & Comments)

| 문자 | 기능 및 특징 |
|---|---|
| `#` | 한 줄 주석 |
| `-- ` | 한 줄 주석 (`--` 뒤에 공백 또는 제어 문자 필요) |
| `/* */` | 여러 줄 주석 |
| `\` | 문자열 문맥 등에서 이스케이프 문자로 사용될 수 있음 |

### 2. 참고 자료 (References)

- [MySQL 공식 문서 - Comments](https://dev.mysql.com/doc/refman/8.4/en/comments.html)
- [MySQL 공식 문서 - String Literals](https://dev.mysql.com/doc/refman/8.4/en/string-literals.html)
