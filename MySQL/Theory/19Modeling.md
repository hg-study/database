# Modeling

### ERD 모델링

> Workbench에서 테이블 관계도(ERD)를 그려 `.mwb` 파일로 저장한다.

<br>

**새 모델 만들기**

<br>

`File, New Model`로 새 모델을 만든다.

![](../../.github/images/MySQL/NewModelMenu.png)

<br>

테이블을 추가해 컬럼과 자료형을 입력한다.

![](../../.github/images/MySQL/ModelColumnEditor.png)

<br>


컬럼 편집창에서 체크하는 속성은 다음과 같다.

| **약어** | **설명** |
| --- | --- |
| PK | 기본키 |
| NN | Not Null |
| UQ | Unique |
| AI | Auto Increment. 값이 자동으로 1씩 증가 |

<br>

번호 컬럼에는 PK, NN, AI를 체크한다.

![](../../.github/images/MySQL/ColumnPkAiSetting.png)

<br>

`Foreign Keys` 탭에서 참조할 테이블과 컬럼을 고르고 `On Update`, `On Delete`를 `CASCADE`로 두면 부모의 변경이 자식에 반영된다.

![](../../.github/images/MySQL/ModelTableEditor.png)

<br>

**Forward Engineer, 모델에서 DB 만들기**

<br>

`Database, Forward Engineer...`를 선택한다.

![](../../.github/images/MySQL/ForwardEngineerMenu.png)

<br>

모델이 DB 생성 SQL로 바뀐 것을 확인하고 `Next`로 실행한다.

![](../../.github/images/MySQL/ForwardEngineerScript.png)

<br>

`File, Save Model`로 저장한다.

![](../../.github/images/MySQL/SaveModelMenu.png)

<br>


**Reverse Engineer, DB에서 모델 만들기**

<br>

`Database, Reverse Engineer...`를 선택한다.

![](../../.github/images/MySQL/ReverseEngineerMenu.png)

<br>

모델로 만들 스키마를 체크하고 `Next`를 누른다.

![](../../.github/images/MySQL/ReverseEngineerSchema.png)

<br>

- 예제 코드: [Book DB 모델](../16_Model/BookDb.mwb)
- 예제 코드: [지문 DB 모델](../16_Model/FingerprintDb.mwb)
- 예제 코드: [쇼핑 DB 모델](../16_Model/Shopping.mwb)
- 예제 코드: [매장 DB 모델](../16_Model/StoreDb.mwb)
- 예제 코드: [웨딩 DB 모델](../16_Model/WeddingDb.mwb)

<br>

---

<br>

**Modeling 요약**

<aside>

> 모델링: Workbench에서 ERD를 그리고 .mwb로 저장 <br>
PK, NN, UQ, AI 속성 지정 <br>
Forward Engineer는 모델에서 DB 생성, Reverse Engineer는 DB에서 모델 생성

</aside>

<br>

### Link
[MySQL Workbench 모델링](https://dev.mysql.com/doc/workbench/en/wb-data-modeling.html)
