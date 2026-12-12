# SQL Injection (SQLi)
## 개요(Overview)
SQL Injection(SQLi)은 웹 애플리케이션이 사용자 입력값을 SQL 쿼리에<br>
안전하지 않은 방식으로 결합할 때 발생하는 보안 취약점이다.<br>

공격자는 입력값을 통해 SQL 쿼리에 의도된 구조나 동작에 영향을 줄 수 있으며, 이를 통해<br>
데이터베이스에 대한 비인가 접근이나 데이터 조작 등을 시도할 수 있다.<br>

## 발생 원리 (Root Cause)
SQL Injection(SQLi)의 근본적인 원인은 사용자 입력값과 SQL 구문을 안전하게 분리하지 못하는 데 있다.<br>

애플리케이션이 사용자 입력을 SQL 쿼리 문자열에 직접 결합하면, 입력값이 단순한 데이터가 아닌 SQL 구문의 일부로 해석될 가능성이 생긴다.

반대로 Prepared Statement(매개변수화된 쿼리)를 사용하면 SQL 구문과 사용자 입력값을 분리하여 이러한 위험을 줄일 수 있다.<br>

## 주요 유형 (Types)
- Error-Based SQLi: 데이터베이스 오류 정보를 이용하는 공격
- Union-Based SQLi: UNION 연산의 동작을 악용하는 공격
- Boolean-Based Blind SQLi: 참 or 거짓에 따른 응답 차이를 이용하는 공격
- Time-Based Blind SQLi: 응답 시간의 차이를 관찰하는 공격
- Out-of-Band SQLi: 별도의 통신 경로를 통해 결과가 전달되는 공격<br>

## 보안 영향 (Security Impact)
- 비인가 데이터 조회
- 민감한 정보 노출
- 데이터베이스 접근 권한 악용
- 애플리케이션 및 데이터베이스의 보안 침해<br>

실제 영향은 데이터베이스 권한, 애플리케이션 구조 및 취약점의 조건에 따라 달라진다.

## 대응 방법 (Mitigation)
- Prepared Statement 및 Prameterized Query 사용
- 사용자 입력값 검증
- 데이터베이스 계정의 최소 권한 원칙 적용
- 데이터베이스 오류 정보의 외부 노출 제한
- ORM 사용 시에도 안전하지 않은 Raw Query 사용 주의

# 참고 자료 (References)
- [OWASP SQL Injection](https://community.owasp.org/attacks/SQL_Injection)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [PortSwigger Web Security Academy - SQL Injection](https://portswigger.net/web-security/sql-injection)
