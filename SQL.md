# 계정 생성
```sql
CREATE USER [계정 이름] IDENTIFIED BY [비밀번호]   
DEFAULT TABLESPACE [USERS]   
TEMPORARY TABLESPACE [TEMP];   

GRANT CONNECT, DBA TO [계정 이름];   
```
- 계정 이름 대소문자 주의
- 기본 테이블 스페이스 'USERS'로 지정, 임시 테이블 스페이스 'TEMP'로 지정
- GRANT로 사용자에게 접속, DBA 권한 부여 -> '새접속' 하여 생성한 계정으로 연결      

# 테이블 생성
```sql

```