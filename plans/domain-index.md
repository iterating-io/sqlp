# DOMAIN INDEX

인덱스 타입의 구현이 검색을 수행해 ROWID를 제공합니다. Oracle Text에서는 검색 토큰에 대한 상태와 내부 인덱스 작업도 고려합니다. [Oracle Text 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ id
FROM plan_text
WHERE CONTAINS(body, 'alpha', 1) > 0;
```

## 행 수와 블록 접근

예제에서 3행 중 2행. 도메인 구현의 내부 읽기가 6, 결과 테이블이 같은 블록 1개를 얻으면 7 gets입니다. 구현별 통계와 해당 호출을 분리해 봅니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

각 인덱스의 Buffers를 먼저 보고, 상위에서 ROWID를 변환해 heap까지 들어가는지 확인합니다. 비트맵 row source의 A-Rows, 표시된 비트 수, 최종 출력 행 수를 각각 기록합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[비트맵 접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
