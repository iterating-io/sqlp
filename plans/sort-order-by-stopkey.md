# SORT ORDER BY STOPKEY

정렬 노드가 필요한 상위 N개 후보를 유지합니다. 자식이 입력을 정렬 없이 공급하면 나머지 행이 더 큰지 판단하기 위해 입력을 계속 읽습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ id, sal
FROM (SELECT /*+ full(e) */ id, sal
FROM plan_emp e
ORDER BY sal DESC, id)
WHERE ROWNUM <= 5;
```

## 행 수와 블록 접근

full scan 10,000행, 250 gets. 노드 출력 5행은 ID 10000–9996입니다. 후보 레코드 24 B × 5 = 120 B는 단순 후보 모델이며 작업 영역 실측값과 다릅니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
COUNT STOPKEY                 A-Rows     5  Buffers 250
  VIEW                        A-Rows     5  Buffers 250
    SORT ORDER BY STOPKEY     A-Rows     5  Buffers 250
      TABLE ACCESS FULL       A-Rows 10000  Buffers 250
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
