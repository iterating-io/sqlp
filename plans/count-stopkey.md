# COUNT STOPKEY

상위가 5행을 받은 뒤 하위 호출을 멈출 수 있습니다. 사전 정렬이 필요한 경우에는 자식에서 이미 많은 행을 읽을 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ id
FROM (SELECT /*+ index_asc(e plan_emp_pk) */ id
FROM plan_emp e
ORDER BY id)
WHERE ROWNUM <= 5;
```

## 행 수와 블록 접근

ordered PK 경로는 첫 잎에서 5행, 2 gets 모델입니다. 정렬이 먼저 10,000행을 소비하면 5행 반환과 heap 250 gets가 동시에 나타날 수 있습니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
COUNT STOPKEY                 A-Rows 5  Buffers 2
  [VIEW]
    INDEX FULL SCAN PLAN_EMP_PK  A-Rows 5  Buffers 2
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

상위 제한 줄의 A-Rows뿐 아니라 하위 접근 줄의 A-Rows, Starts, Buffers도 기록합니다. 입력 전체 정렬과 정렬된 입력에서의 조기 종료를 구별합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[SELECT의 분석·행 제한 구문](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 인덱스 순서로 멈추는 경우와 끝까지 읽는 경우

상위에서 5행만 요구하고 리프가 ID 오름차순을 공급하면 모델의 루트와 첫 리프에서 충분합니다. 반대로 `ORDER BY sal DESC`를 만족할 인덱스를 쓰지 않고 full scan을 하면 뒤에 더 큰 SAL이 남아 있을 수 있으므로 top-N 정렬은 입력을 끝까지 확인합니다. 두 경우의 최상위 A-Rows는 5이지만 하위 scan의 A-Rows는 5와 10,000, 가정한 Buffers는 2와 250입니다. [SORT ORDER BY STOPKEY](sort-order-by-stopkey.md)
