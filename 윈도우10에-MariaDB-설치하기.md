## MariaDB 다운로드
> 다운로드 링크: <https://downloads.mariadb.org/>
* stable version 중 선택
* Windows, MSI Package, 64bit 선택
* 다운로드
***
## MariaDB 설치
> [Official Documentation](https://mariadb.com/kb/en/installing-mariadb-msi-packages-on-windows/)
* Modifi password for database user 'root' 체크 및 비밀번호 설정
* Use UTF8 as default server’s character set 체크
* Install as service 체크 → 서비스명 입력
* Enable networking 체크: TCP port 3306
* my.ini 설정
  * Event Schedule On
    <pre>[mysqld]
    event_scheduler = ON</pre>
  * 성능업
    <pre>[mysqld]
    query_cache_type = 1
    query_cache_size = 10M
    query_cache_min_res_unit = 2k</pre>
***
## MariaDB 설치 확인
* 윈도우 > MariaDB 10.4 (x64) > MySQL Client(MariaDB 10.4 (x64)) 실행
* 설치과정에서 입력했던 root 비밀번호 입력 후 Enter
* 'show databases;' 입력 후 Enter
* 현재 설치된 DB 목록이 정상적으로 나타나는 지 확인
***
## HeidiSQL 실행
* MairaDB 설치 시 함께 설치되는 DB 접속 도구
* Preferences 설정
  * General - GUI 폰트: 나눔고딕 9pt
  * SQL - Editor font: Courier New 9pt
***
### 참조자료
* <https://mariadb.com/kb/en/installing-mariadb-msi-packages-on-windows/>
* <https://github.com/yona-projects/yona/wiki/MariaDB-%EC%84%A4%EC%B9%98-(Windows)>
* <https://www.thewordcracker.com/miscellaneous/%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-heidisql-%EC%82%AC%EC%9A%A9%EB%B2%95-db-%EB%82%B4%EB%B3%B4%EB%82%B4%EA%B8%B0-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0/>
* <https://dora-guide.com/mariadb-install/>