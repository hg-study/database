# Install

### MySQL 설치

> MySQL은 데이터를 표(테이블)로 저장하고 SQL로 다루는 관계형 데이터베이스(RDBMS)다.

<br>

[MySQL Community Downloads](https://downloads.mysql.com/)에서 MySQL Installer for Windows를 받아 실행하고, 대부분 기본 설정으로 설치하며 root 비밀번호를 정한다. 제품을 더 넣을 때는 `Add...`를 누른다.

![](../../.github/images/MySQL/InstallerHome.png)

<br>

연습용 샘플 DB가 필요하면 `Samples and Examples`를 골라 오른쪽으로 옮긴다.

![](../../.github/images/MySQL/InstallerSelectProducts.png)

<br>

`Execute`를 눌러 설치한다.

![](../../.github/images/MySQL/InstallerExecute.png)

<br>

root 계정의 비밀번호를 넣고 `Check`로 접속을 확인한다.

![](../../.github/images/MySQL/InstallerConnect.png)

<br>

Workbench의 Schemas에서 `world`, `sakila`를 확인한다.

![](../../.github/images/MySQL/SampleSchemaList.png)

<br>

`select * from world.city;`로 샘플 데이터를 조회한다.

![](../../.github/images/MySQL/SampleDataQuery.png)

<br>


| **DB** | **설명** |
| --- | --- |
| `world` | 국가(`country`), 도시(`city`), 언어(`countrylanguage`) 테이블. 집계와 JOIN 연습 |
| `employees` | 직원, 급여, 부서 테이블. 대용량 데이터로 INDEX 성능 비교. [test_db](https://github.com/datacharmer/test_db)를 받아 `source employees.sql` 명령으로 설치. 받은 파일은 `18_SampleDb`에 있다 |
| `classicmodels`, `shopdb` | 내장 함수, 쇼핑몰 연습용 DB |

- 예제 코드: [employees 샘플 DB](../18_SampleDb/Employees/employees.sql)

---

### 환경변수 설정

> `Path`에 MySQL의 `bin` 폴더를 등록하면 어느 폴더에서나 `mysql` 명령을 쓸 수 있다.

<br>

| **순서** | **설명** |
| --- | --- |
| 1 | 검색창에 `실행`을 입력해 실행창을 열고 `sysdm.cpl`로 시스템 속성 열기 |
| 2 | 고급, 환경 변수, 시스템 변수의 `Path` 선택 후 편집 |
| 3 | 맨 아래 빈 칸에 MySQL의 bin 경로(예: `C:\Program Files\MySQL\MySQL Server 8.0\bin`) 입력 후 확인 |

---

### 접속과 기본 명령어

> 터미널에서 `mysql -u root -p`로 접속한다. `-u`는 사용자, `-p`는 비밀번호 입력이다.

<br>

```sql
mysql -u root -p
mysql -u root -p<PASSWORD>      -- 비밀번호를 함께 입력 (권장하지 않음)
```

<br>

| **명령** | **설명** |
| --- | --- |
| `show databases;` | DB 목록 |
| `use DB명;` | 사용할 DB 선택 |
| `show tables;` | 현재 DB의 테이블 목록 |
| `desc 테이블명;` | 테이블 구조(컬럼, 자료형, null, 키) |
| `select * from 테이블명;` | 데이터 조회 |

<br>

<span style="color:brown">`use`로 DB를 선택하지 않고 테이블을 조회하면 `ERROR 1146: Table doesn't exist`가 난다. 현재 DB가 맞는지 확인한다.</span>

---

### Workbench 설정

> Workbench는 MySQL을 화면에서 다루는 공식 도구이며, `Ctrl + Enter`로 커서가 있는 줄의 쿼리를 실행한다.

<br>

시작 메뉴에서 `MySQL Workbench 8.0 CE`를 실행한다.

![](../../.github/images/MySQL/WorkbenchLogo.png)

<br>


Safe Update 모드는 `where` 없는 `update`, `delete`를 막는 기능이다.

<br>

Safe Update를 끄려면 `Edit, Preferences...`를 연다.

![](../../.github/images/MySQL/EditPreferencesMenu.png)

<br>

`SQL Editor`에서 `Safe Updates` 체크를 풀고 Workbench를 다시 연결한다.

![](../../.github/images/MySQL/SafeUpdateOption.png)

<br>

---

<br>

**Install 요약**

<aside>

> MySQL: RDBMS, Installer로 설치하고 root 비밀번호 설정 <br>
Path에 bin 폴더 등록 후 mysql -u root -p로 접속 <br>
show databases, use, show tables, desc로 구조 확인 <br>
Workbench: GUI 도구, Safe Update 모드 해제 가능

</aside>

<br>

### Link
[MySQL 공식 사이트](https://www.mysql.com/) <br>
[MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
