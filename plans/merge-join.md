# MERGE JOIN

조인 키 순서로 준비한 행 원천을 맞춥니다. 사전에 순서가 없으면 SORT JOIN이 들어갈 수 있고 같은 키의 매치 행을 반복해서 내보냅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_merge(e) full(d) full(e) */ d.dept_name, e.pad
FROM plan_dept d
JOIN plan_emp e ON e.dept_id = d.dept_id;
```

## 행 수와 블록 접근

12행과 10,000행을 스캔하고 10,000행 출력. 251 gets. 단순 투영 버퍼를 직원 128B/행, 부서 24B/행으로 놓으면 정렬 입력 1,280,288B이며 실제 작업 영역은 실측합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
MERGE JOIN                    A-Rows 10000  Buffers 251
  SORT JOIN                   A-Rows    12  Buffers   1
    TABLE ACCESS FULL PLAN_DEPT
  SORT JOIN                   A-Rows may reflect repeated consumption
    TABLE ACCESS FULL PLAN_EMP A-Rows 10000  Buffers 250
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

양쪽 자식과 부모의 Starts, A-Rows, Buffers를 함께 기록합니다. 반복 탐색이면 안쪽 A-Rows/Starts를 E-Rows와 비교합니다. 해시·정렬 작업 영역의 LAST_EXECUTION과 TEMP도 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle 조인](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
