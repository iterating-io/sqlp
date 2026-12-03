# CUBE JOIN ANTI SNA

한쪽 NULL 인식이 필요한 안티 조인입니다. PLAN_TABLE이 설명하는 이 옵션에서는 오른쪽 큐브의 조인 열이 NOT NULL입니다. [OLAP 전제](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics use_cube */ p.product
FROM product_view p
WHERE p.product NOT IN (SELECT c.product
FROM units_cube_view c);
```

## 행 수와 블록 접근

차원 키 (1,2,NULL), 큐브 키 (1,3)이면 차원 키 2만 남습니다. 두 행 원천을 각각 1블록씩 읽는 예는 2 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

큐브 매핑과 조인 방향, 차원별 outer 의미를 확인합니다. A-Rows, Starts 및 Buffers를 읽고 큐브 내부에서 발생한 I/O는 해당 환경에서 측정합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle OLAP 뷰](https://docs.oracle.com/en/database/oracle/oracle-database/19/olaug/olap-users-guide.pdf#page=77) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
