# Spring Security
인증 / 인가를 하는 프레임 워크.
인증 : 이 사람이 누구인지를 판단
인가: 이 사람이 무언가를 할 수 있는지 없는지 판단. 권한(Authority) Role

## User 권한을 가지도록 만들어야한다.

id username password role
1  coffee 1234 
1  coffee 1234 ROLE_ADMIN


사용자 정보는 1번 저장하면되는데 
역할은 역할의 개수만큼 insert를 해야된다.

권한과 역할
무엇을

테이블 역할 ROLE
TABLE ROLE
user_id ROLE
1 ROLE_USER
1 ROLE_USER

JOIN 두 테이블을 합치는 SQL 명령어

id username password role
1  coffee 1234 ROLE_USER
1  coffee 1234 ROLE_ADMIN


select 
u.id, 
u.pass,
u.role
from user u JOIN U.ID ON ROLE.USER_ID ==
where u.id = #{userId}








[waflix](https://github.com/includesorrow/WAFLIX)


