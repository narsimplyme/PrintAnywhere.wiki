파일 추가
INSERT INTO file(file_hash, file_name, file_type, user_id) VALUES (#{fileHash}, #{fileName}, #{fileType}, #{userId});

업로드 된 파일 조회 
SELECT * FROM `file` WHERE user_id = 'lsh';

출력할 파일 선택
SELECT * FROM `file` WHERE user_id = 'lsh' and file_id = '1';

출력하지 않을 파일 삭제 
DELETE FROM file WHERE file_id = '2';

if 파일 수정할 경우 
update 문을 사용하지 않고 delete 문과 insert 문 사용
DELETE FROM file WHERE file_id = '2';
INSERT INTO file(file_hash, file_name, file_type, user_id) VALUES ('1', '1', 1, 'lsh');

출력할 파일 미리보기 
SELECT * FROM `file` WHERE user_id = 'lsh' and file_id = '1';
