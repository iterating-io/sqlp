# REMOTE

기존 실습용 DB 링크가 필요합니다. 조건이 원격으로 전달됐는지는 DBMS_XPLAN의 Remote SQL Information을 봅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp@plan_lab_link
WHERE id BETWEEN 1 AND 5;
```

## 행 수와 블록 접근

원격에 같은 데이터와 배치를 가정하면 5행과 원격 PK 2 + heap 1 = 3 gets. 원격 커서와 DB 링크 바이트·왕복을 따로 조회합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

같은 권한으로 원격 DB에서 해당 커서를 찾아 실행 통계를 읽습니다. 로컬 세션에서 SQL*Net 관련 통계를 볼 때는 dblink 송수신 및 왕복 항목을 선택합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[실행 계획 출력](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
