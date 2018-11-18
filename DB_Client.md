참고 : 보통은 맥주소 이런 식으로 변환하여 저장하고 불러온다 
http://www.onurguzel.com/storing-mac-address-in-a-mysql-database/

mysql 서버에서 쿼리 요청으로는 클라이언트 맥주소 ip주소 받는 방법은 없어보인다 
참고 : select user(); 를 하면 지금 서버 정보가 뜨긴 한다 

프린터 추가 
INSERT INTO client(client_name, client_location, client_ip, client_mac) VALUES ('com1', 'bundang', 'localhost', 'fe80::65cb:76fd:39f8:1cd6%9');

프린터 전체 조회
select * from 'client';

특정 프린터 조회
SELECT * FROM `client` WHERE client_id = 0;

관리자 로그인 + 관리페이지 
// 지금은 권한을 주는 방식이 아니라 유저 테이블에 추가하고 
// 아이디가 admin일 경우 관리자로 분류 
// 유저 테이블에 컬럼 추가나 관리자 테이블 생성이 고려됨 

select * from user where id = 'admin';

select * from user;

========================================

프린터 접속 시간 변경 
UPDATE client set client_last_seen = '2018-03-20 14:51:40' where client_id = 0; 

UPDATE client set client_last_seen = CURRENT_TIMESTAMP where client_id = 0;

프린터 ip 맥 주소 변경 
UPDATE client set client_ip = '128.0.0.1', client_mac = 'fe80::65cb:76fd:39f8:1cd6%9' where client_id = 0; 