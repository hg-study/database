# Json

### JSON

> JSON은 객체 `{}`와 배열 `[]`로 데이터를 표현하는 텍스트 형식이다.

MySQL의 JSON 경로는 `$`로 시작한다(`$.userinfo[2].age`).

<br>

| **함수** | **설명** |
| --- | --- |
| `json_object(키, 값, ...)` | JSON 객체 생성 |
| `json_valid(값)` | 올바른 JSON이면 1, 아니면 0 |
| `json_search(json, 'one' 또는 'all', 문자열)` | 문자열이 있는 경로 검색. `one`은 첫 번째만 |
| `json_extract(json, 경로)` | 경로의 값 추출. `$.userinfo[*].name`은 모든 name |
| `json_insert(json, 경로, 값)` | 값 추가(이미 있으면 유지) |
| `json_replace(json, 경로, 값)` | 기존 경로의 값 변경 |
| `json_remove(json, 경로)` | 경로의 값 삭제 |

<br>

```sql
create table tbl_json(id int primary key, json_data json not null);
insert into tbl_json values(1, json_object('name','홍길동','height',182));
select json_extract(json_data, '$.name') from tbl_json;
```

<br>

`json` 컬럼에도 같은 함수를 쓴다. 연습에서는 공공데이터(중구 맛집 179건)를 변수에 담아 `json_search`로 검색한다.

<br>

- 예제 코드: [JSON](../10_Json/01Json.sql)

<br>

---

<br>

**Json 요약**

<aside>

> JSON: {} 객체, [] 배열, 경로는 $로 시작 <br>
json_object, json_valid, json_search, json_extract <br>
json_insert, json_replace, json_remove, json 컬럼

</aside>

<br>

### Link
[MySQL JSON 함수](https://dev.mysql.com/doc/refman/8.0/en/json-function-reference.html)
