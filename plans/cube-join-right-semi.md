# CUBE JOIN RIGHT SEMI

물리적으로 오른쪽 큐브에 있는 매치 행을 보존하며 왼쪽의 여러 매치로 큐브 행이 복제되지 않습니다. [OLAP 전제](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics use_cube */ c.product, c.units
FROM units_cube_view c
WHERE EXISTS (SELECT 1
FROM product_view p
WHERE p.product=c.product);
```

## 행 수와 블록 접근

큐브 6셀 중 4셀이 차원과 매치하면 4행. 두 원천에서 1+4블록에 각 1회 접근하는 모델은 5 gets입니다.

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
