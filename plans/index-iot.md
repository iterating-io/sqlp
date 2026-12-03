# INDEX ... SCAN (IOT의 기본 접근)

IOT의 기본 키 B-tree 리프에 행 데이터가 저장됩니다. 요청 컬럼이 overflow에 있거나 보조 인덱스가 선택되면 후속 작업이 생길 수 있습니다. [IOT 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp_iot
WHERE id=42;
```

## 행 수와 블록 접근

행이 기본 키 리프에 있으면 루트 1 + 리프 1 = 2 gets 모델과 1행입니다. 같은 payload를 heap에서 읽는 INDEX UNIQUE SCAN + ROWID 모형은 3 gets입니다.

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
