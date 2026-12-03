# Backup

### 백업과 복원

> 백업은 DB의 구조와 데이터를 `.sql` 파일로 내보내는 것이고, 복원은 그 파일을 실행하는 것이다.

<br>

**명령어**

| **작업** | **명령** |
| --- | --- |
| 한 DB 백업 | `mysqldump -u root -p world > world_backup.sql` |
| 전체 DB 백업 | `mysqldump -u root -p --all-databases > all_backup.sql` |
| 한 테이블 백업 | `mysqldump -u root -p world city > world_city_backup.sql` |
| 복원 | `mysql -u root -p < all_backup.sql` |
| 복원(mysql 안에서) | `source all_backup.sql` |

<br>

<span style="color:brown">비밀번호를 `-p<PASSWORD>`처럼 명령에 붙이면 노출 경고가 나온다. `-p`만 쓰고 입력 창에서 입력한다.</span>

<br>

**Workbench**

<br>

Navigator의 Management에서 `Data Export`를 선택한다.

![](../../.github/images/MySQL/ManagementMenu.png)

<br>

스키마를 고르고 `Export to Dump Project Folder`를 선택하면 폴더로 내보낸다.

![](../../.github/images/MySQL/DataExportScreen.png)

<br>

`Export to Self-Contained File`을 선택하면 파일 하나로 내보낸다.

![](../../.github/images/MySQL/DataExportOptions.png)

<br>

폴더 방식은 테이블마다 `.sql` 파일이 생긴다.

![](../../.github/images/MySQL/DumpFiles.png)

<br>

폴더 방식과 파일 방식의 결과다.

![](../../.github/images/MySQL/DumpFolder.png)

<br>

복원은 `Data Import/Restore`에서 한다. 폴더는 `Import from Dump Project Folder`를 고르고 `Start Import`를 누른다.

![](../../.github/images/MySQL/DataImportFolder.png)

<br>

파일 하나는 `Import from Self-Contained File`과 대상 스키마를 고른다.

![](../../.github/images/MySQL/DataImportFile.png)

<br>


- 예제 코드: [전체 DB 백업](../17_Backup/AllBackup.sql)
- 예제 코드: [world DB 백업](../17_Backup/WorldBackup.sql)
- 예제 코드: [world city 테이블 백업](../17_Backup/WorldCityBackup.sql)

<br>

---

<br>

**Backup 요약**

<aside>

> 백업: mysqldump -u 사용자 -p DB > 파일.sql <br>
복원: mysql -u 사용자 -p < 파일.sql 또는 source <br>
Workbench의 Data Export, Data Import 사용

</aside>

<br>

### Link
[mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
