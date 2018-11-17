java.sql.ResultSet 를 활용하면 자동 commit이 되므로 DML 문에 commit 하는 부분은 생략했습니다 
참고 : https://docs.oracle.com/javase/7/docs/api/java/sql/ResultSet.html
https://noritersand.tistory.com/96 


// 모든 유저 조회 
SELECT * FROM xdkyu02.user;


// 로그인 
SELECT * FROM xdkyu02.user where user_id = 'lsh' and user_pw = '0000';


// 회원 가입 values 뒷부분을 바꾸면 됨 
INSERT INTO `xdkyu02`.`user` (`user_id`, `user_pw`, `user_name`, `user_mail`, `user_nickname`, `user_phoneNumber`) VALUES ('lsh', '0000', 'lsh', 'lsh@gmail.com', 'lsh', '1234');


// 회원 탈퇴 아이디와 패스워드 일치 여부로 판단
DELETE FROM `xdkyu02`.`user` WHERE (`user_id` = 'test' and 'user_pw'='0000');


// 비밀번호 변경 
UPDATE `xdkyu02`.`user` SET `user_pw` = '1234' WHERE (`user_id` = 'lsh'); 


// 회원 정보 수정 (사용자 이름은 빼도 될 듯)
UPDATE `xdkyu02`.`user` SET `user_name` = 'lsh1', `user_mail` = 'lsh@naver.com', `user_nickname` = 'lsh1', `user_phoneNumber` = '010-0000-0000' WHERE (`user_id` = 'lsh');




****
- editmemo

앞에 xdkyu02 안붙여도 알아서 매핑됨!, 그리구 예시값을 넣는대신 ?로 바꿔줄 수 있을까