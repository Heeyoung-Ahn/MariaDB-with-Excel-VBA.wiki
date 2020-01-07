> **TIMESTAMP 검색**
~~~sql
SELECT * FROM financial_db.slips a
	WHERE a.time_stamp >= CONVERT('2019-11-17', DATETIME) AND
	      a.time_stamp < CONVERT('2019-11-18', DATETIME);
~~~