> **References**
* 참조1: <https://randa.tistory.com/entry/Part1Chapter-3Language-Fundamentals>
* 참조2: <https://mariadb.com/kb/en/declare-variable/>
* 참조3: <https://mariadb.com/kb/en/set/>
* 참조4(사용자지정변수 @): <https://mariadb.com/kb/en/user-defined-variables/>
***
> **지역변수: DECLARE**
* 문법: `DECLARE variable_name [,variable_name...] datatype [DEFAULT value];`
~~~sql
DECLARE start_dt DATE DEFAULT '2020-01-21';
~~~
***
> **변수조작: SET**
* 문법: `SET variable_name = expression [, variable_name = expression …];`
~~~sql
DECLARE i INTEGER;
SET i=1;
~~~
***
> **사용자 정의 변수**
* 문법: `SET @변수명 = 값;` or `SELECT @변수명 := 값;
~~~sql
SET @a = (SELECT a.currency_id FROM co_account.corporations a WHERE a.corporation_id = query_co_id);
SELECT @a := (SELECT a.currency_id FROM co_account.corporations a WHERE a.corporation_id = query_co_id);
SELECT * FROM co_account.currencies WHERE currency_id = @a;
~~~
***
> **Example**
~~~sql
/*지역변수 사용 시 DECLARE로 변수선언*/
/*출력값이 동일한 함수의 경우 Deterministic옵션 사용*/
DELIMITER //
CREATE FUNCTION FortyTwo() RETURNS TINYINT DETERMINISTIC
BEGIN
  DECLARE x TINYINT;
  SET x = 42;
  RETURN x;
END //
DELIMITER ;
~~~