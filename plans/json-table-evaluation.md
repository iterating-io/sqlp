# JSONTABLE EVALUATION

JSON의 배열 요소를 행으로 만들고 PATH에 따라 컬럼 값을 투영합니다. 계획 환경에 따라 별칭이나 표시 형태가 달라질 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ j.n
FROM JSON_TABLE('[10,20,30]', '$[*]' COLUMNS (n NUMBER PATH '$')) j;
```

## 행 수와 블록 접근

리터럴 배열 3개 → 10,20,30의 3행. 이 리터럴 SQL의 기본 테이블 블록 0 gets이며 JSON을 저장한 heap·LOB가 있는 경우에는 해당 I/O를 별도로 봅니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

연산의 실제 이름과 대상 객체를 확인하고 A-Rows, Starts 및 Buffers를 비교합니다. 장비·저장 형식 전용 수치는 [실행 통계](실행-통계.md)에서 별도로 조회합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[PLAN_TABLE Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
