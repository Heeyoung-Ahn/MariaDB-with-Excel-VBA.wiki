> **TIMESTAMP 검색**
~~~sql
SELECT * FROM financial_db.slips a
	WHERE a.time_stamp >= CONVERT('2019-11-17', DATETIME) AND
	      a.time_stamp < CONVERT('2019-11-18', DATETIME);
~~~
> **Update Join**
~~~sql
UPDATE currencies_monthly a 
	INNER JOIN co_account.currencies b 
		ON a.currency_id = b.currency_id AND a.refer_dt = b.refer_dt
	SET a.fx_rate_krw = b.fx_rate_krw, a.fx_rate_usd=b.fx_rate_usd
	WHERE a.refer_dt = '2019-01-31'
~~~