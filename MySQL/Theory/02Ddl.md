# Ddl

### DDL

> DDL(Data Definition Language)은 `create`, `alter`, `drop`으로 DB와 테이블의 구조를 다루는 SQL이다.

<br>

---

### DB 생성과 삭제

> DB(스키마)는 명령어나 Workbench 메뉴로 만들고 지운다.

<br>

| **방법** | **명령** |
| --- | --- |
| 생성 | `create database test2db;` |
| 삭제 | `drop database test2db;` |

<br>

**Workbench로 생성**

<br>

Schemas의 빈 곳에서 오른쪽 마우스, `Create Schema...`를 선택하고 이름을 넣은 뒤 `Apply`를 누른다.

![](../../.github/images/MySQL/CreateSchemaMenu.png)

<br>

실행될 SQL을 확인하고 `Apply`, `Finish`를 누른다.

![](../../.github/images/MySQL/CreateSchemaApply.png)

<br>


**Workbench로 삭제**

지울 DB에서 오른쪽 마우스, `Drop Schema...`를 선택한다.

![](../../.github/images/MySQL/DropSchemaMenu.png)

<br>

`Drop Now`를 누른다.

![](../../.github/images/MySQL/DropSchemaConfirm.png)

<br>

목록에서 사라지고 Output에 `DROP DATABASE`가 남는다.

![](../../.github/images/MySQL/DropSchemaResult.png)

<br>


---

### 테이블 생성

> 테이블은 컬럼마다 자료형과 제약조건을 정해 만든다. `primary key`(PK)는 행을 구분하는 값이다.

`use`로 DB를 선택했다면 `DB명.`은 생략한다.

<br>

```sql
use test2db;
create table tbl_user(
    userID varchar(45) primary key,
    username varchar(45) null,
    password varchar(255)
);
show tables;
desc tbl_user;
```

<br>

`Tables`에서 오른쪽 마우스, `Create Table...`을 선택한다.

![](../../.github/images/MySQL/CreateTableMenu.png)

<br>

테이블 이름과 컬럼, 자료형을 넣고 PK를 체크한 뒤 `Apply`를 누른다.

![](../../.github/images/MySQL/CreateTableForm.png)

<br>

만들어진 `CREATE TABLE` 문을 확인하고 `Apply`를 누른다.

![](../../.github/images/MySQL/CreateTableApply.png)

<br>

Schemas에 `tbl_user`가 생긴다.

![](../../.github/images/MySQL/TableCreated.png)

<br>

조회하면 아직 데이터가 없는 빈 테이블이다.

![](../../.github/images/MySQL/SelectTableData.png)

<br>


<span style="color:brown">자료형을 `varcher`처럼 잘못 쓰면 `ERROR 1064: You have an error in your SQL syntax`가 난다. 오류 메시지의 `near` 뒤에 문제 위치가 나온다.</span>

<br>

**문제: tbl_product 생성**

| **컬럼** | **자료형, 제약조건** |
| --- | --- |
| `prod_id` | `int` primary key |
| `prod_name` | `varchar(100)` not null |
| `prod_category` | `varchar(10)` null |
| `prod_details` | `varchar(1024)` null |
| `reg_date` | `datetime` not null |
| `prod_price` | `int` not null |

<br>

```sql
create table tbl_product(
    prod_id int primary key,
    prod_name varchar(100) not null,
    prod_category varchar(10) null,
    prod_details varchar(1024) null,
    reg_date datetime not null,
    prod_price int not null
);
```

---

### 테이블 수정

> `alter table`로 컬럼을 추가, 수정, 삭제한다.

<br>

| **작업** | **문법** |
| --- | --- |
| 컬럼 추가 | `alter table 테이블 add column 컬럼 자료형 제약조건 after 기준컬럼;` |
| 컬럼 수정(이름과 자료형) | `alter table 테이블 change column 기존컬럼 새컬럼 자료형 제약조건;` |
| 컬럼 삭제 | `alter table 테이블 drop column 컬럼;` |

<br>

스패너 아이콘으로 편집창을 열어 컬럼을 추가하고 `Apply`를 누른다.

![](../../.github/images/MySQL/AlterTableForm.png)

<br>

컬럼을 지울 때는 오른쪽 마우스, `Delete Selected`를 선택한다.

![](../../.github/images/MySQL/DeleteColumnMenu.png)

<br>


**문제: tbl_product 수정**

```sql
alter table tbl_product add column amount int not null;                       -- amount 추가
alter table tbl_product change column prod_price price varchar(100) null;     -- prod_price를 price varchar(100) null로 수정
alter table tbl_product drop prod_details;                                    -- prod_details 삭제
```

- 예제 코드: [제약조건과 테이블 구조 변경](../03_Constraint/01Constraint.sql)

<br>

---

<br>

**Ddl 요약**

<aside>

> DDL: create, alter, drop으로 구조 정의 <br>
create database, create table 컬럼 자료형 제약조건 <br>
alter table add column, change column, drop column

</aside>

<br>

### Link
[MySQL CREATE TABLE](https://dev.mysql.com/doc/refman/8.0/en/create-table.html) <br>
[MySQL ALTER TABLE](https://dev.mysql.com/doc/refman/8.0/en/alter-table.html)
