# POLYMORPHIC TABLE FUNCTION

입력의 메타데이터와 호출 인자에 따라 출력 구조를 정합니다. 실행 콜백이 있는 함수의 생성 DDL은 선택 기능 문서에 있습니다. [PTF 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ *
FROM plan_ptf(plan_dept);
```

## 행 수와 블록 접근

실습의 통과 함수는 부서 12행을 그대로 반환합니다. D의 full scan 1 get, 콜백 내부 SQL 0 gets 가정. 출력 행 수나 예상 E-Rows는 다른 PTF에 일반화할 수 없습니다.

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

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle DBMS_TF](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_TF.html)
