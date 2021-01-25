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
/* 고유 번호(bno) 시퀀스 처리 */
create sequence [seq_board];

/* 테이블 생성*/
create table tbl_board (
    bno number(10, 0),
    title varchar2(200) not null,
    content varchar2(2000) not null,
    writer varchar2(50) not null,
    regdate date default sysdate,
    updatedate date default sysdate
);

/* 테이블에 Primary Key(PK) 지정 */
alter table [tbl_board] add constraint [pk_board]
primary key (bno);
```
- PK 이름(pk_board)은 중요하게 사용되므로 의미를 구분할 수 있게 생성해 주는 것이 좋다.

### 테이블에 더미 데이터 추가
```sql
/* 더미 데이터 추가 */
insert into tbl_board (bno, title, content, writer)
values (seq_board.nextval, '테스트 제목', '테스트 내용', 'user00');

/* 테이블 확인 */
select * from tbl_board;
```
- bno 칼럼은 매번 새로운 값(1, 2, 3..)이 들어가야 하므로 seq.board.nextval 이용
- regdate와 updatedate 칼럼은 기본으로 현재 시간이 들어가므로, 별도의 작업이 필요하지 않음