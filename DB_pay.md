포인트 충전 // 여기서 1000 대신 금액이나 포인트 입력

INSERT INTO pay(pay_cash, pay_type, user_id) VALUES (1000, 1, 'lsh');
UPDATE user set user_point = user_point + 1000 WHERE user_id = 'lsh';


포인트 차감 
// 프린트 로그에 기록되면 포인트 차감