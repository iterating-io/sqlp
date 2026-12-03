# TABLE ACCESS SAMPLE

행을 표본에 넣을 확률을 10%로 설정합니다. `SAMPLE BLOCK (10)`은 블록 단위 표본으로 요청합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ id
FROM plan_emp SAMPLE (10) SEED (42) e;
```

## 행 수와 블록 접근

행 표본의 기대 출력은 1,000행입니다. 250블록을 훑고 행마다 표본 여부를 고르는 모델은 250 gets입니다. 블록 표본에서 실제로 25개를 선택하고 블록당 40행을 전부 출력하면 1,000행과 데이터 25 gets입니다. 두 표본 모두 정확히 10% 반환을 보장하지 않습니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

해당 access 줄과 자식 인덱스 줄의 Starts, A-Rows, Buffers를 확인합니다. 범위 조건은 access/filter 중 어디에 나타나는지, 필요한 컬럼이 인덱스에서 모두 나오는지는 Projection과 TABLE ACCESS 유무로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
