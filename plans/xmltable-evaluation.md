# XPATH EVALUATION (XMLTABLE)

XML 경로 결과를 행과 컬럼으로 변환합니다. XML 저장소, 재작성, 인덱스 여부에 따라 XMLTABLE EVALUATION 또는 다른 연산으로 보일 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ x.n
FROM XMLTABLE('/r/n' PASSING XMLTYPE('<r><n>10</n><n>20</n></r>') COLUMNS n NUMBER PATH '.') x;
```

## 행 수와 블록 접근

XML 노드 2개 → 10,20의 2행. 리터럴 모형에는 원본 테이블 get이 없고 XML 파싱 CPU는 따로 발생합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

연산의 실제 이름과 대상 객체를 확인하고 A-Rows, Starts 및 Buffers를 비교합니다. 장비·저장 형식 전용 수치는 [실행 통계](실행-통계.md)에서 별도로 조회합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[PLAN_TABLE Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
