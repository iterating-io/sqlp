# CUBE SCAN PARTIAL OUTER

큐브 내부에서 일부 차원은 outer로, 다른 차원은 inner로 접근하는 공식 옵션입니다. SQL은 외부 차원 결합을 보여 주는 형태이며 정확한 내부 옵션은 큐브 매핑과 변환에 따릅니다. [OLAP 전제](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics use_cube */ p.product, c.units
FROM product_view p
LEFT
JOIN units_cube_view c ON c.product=p.product
WHERE c.time IS NULL OR c.time='2024';
```

## 행 수와 블록 접근

시간 조건을 만족하는 매치 2개와 NULL 확장 1개를 가정하면 3행입니다. 차원 1과 큐브 4블록 방문 모델은 5 gets입니다.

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
