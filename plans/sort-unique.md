# SORT UNIQUE

정렬한 뒤 이웃한 같은 키를 하나로 줄입니다. 옵티마이저가 다른 중복 제거와 정렬 조합을 고를 수도 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ DISTINCT dept_id
FROM plan_emp e
ORDER BY dept_id;
```

## 행 수와 블록 접근

10,000행 → 10개 키, full scan 250 gets. 정렬 노드가 10개만 반환해도 자식은 10,000행을 출력합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
SORT UNIQUE                   Starts 1  A-Rows    10  Buffers 250
  TABLE ACCESS FULL PLAN_EMP  Starts 1  A-Rows 10000  Buffers 250
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

바로 아래 자식의 A-Rows와 현재 줄의 A-Rows를 대조합니다. OMem, 1Mem, Used-Mem, Used-Tmp 및 LAST_EXECUTION을 확인해 메모리 내 수행과 TEMP 사용을 구분합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[SQL 작업 영역 통계](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL_WORKAREA.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 같은 데이터의 집계 연산과 비교

`SELECT DISTINCT dept_id`는 10개 그룹 키만 출력합니다. `SELECT dept_id, COUNT(*) GROUP BY dept_id`는 동일한 10개 키와 부서별 1,000행이라는 집계 상태를 출력합니다. 두 경우 모두 full scan을 강제한 모형에서 입력은 10,000행이고 heap은 250 gets입니다. 중복 제거 또는 집계의 출력 축소는 상위 정렬·조인에 공급하는 행을 줄입니다. SQL을 실행해 해시 방식과 정렬 방식을 구별하고, 필요할 때 명시적으로 ORDER BY를 사용합니다. [HASH UNIQUE](hash-unique.md) · [HASH GROUP BY](hash-group-by.md) · [SORT GROUP BY](sort-group-by.md)
