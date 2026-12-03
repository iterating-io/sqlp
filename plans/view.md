# VIEW

하위 쿼리 블록의 결과를 상위에 전달합니다. VIEW가 남아 있어도 결과의 디스크 저장을 뜻하지 않습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics no_merge(v) */ v.dept_id, v.n
FROM (SELECT /*+ full(e) */ dept_id, COUNT(*) n
FROM plan_emp e
GROUP BY dept_id) v
WHERE v.n > 900;
```

## 행 수와 블록 접근

직원 10,000행 → 그룹 10개 → 조건 통과 10행. 상위는 메모리로 전달받고 자식 full scan 250 gets를 포함합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Predicate Information과 Query Block Name을 함께 보고 어떤 조건을 어느 가지에 적용했는지 확인합니다. 가지마다 A-Rows·Starts·Buffers를 기록하며, 재사용 행 원천의 원본 재실행 여부를 대조합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
