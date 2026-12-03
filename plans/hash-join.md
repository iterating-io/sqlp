# HASH JOIN

예시에서는 부서 12행으로 해시 테이블을 만들고 직원 10,000행으로 탐색합니다. 해시 키가 같은 후보를 찾은 뒤 실제 비교를 수행합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_hash(e) full(d) full(e) */ d.dept_name, e.pad
FROM plan_dept d
JOIN plan_emp e ON e.dept_id = d.dept_id;
```

## 행 수와 블록 접근

build 12행, probe 10,000행, 각 자식 Starts 1, 결과 10,000행. 두 스캔 1 + 250 = 251 gets. 메모리 내 수행 가정에서는 TEMP 읽기·쓰기 0입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
HASH JOIN                     Starts 1  A-Rows 10000  Buffers 251
  TABLE ACCESS FULL PLAN_DEPT Starts 1  A-Rows    12  Buffers   1
  TABLE ACCESS FULL PLAN_EMP  Starts 1  A-Rows 10000  Buffers 250
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

양쪽 자식과 부모의 Starts, A-Rows, Buffers를 함께 기록합니다. 반복 탐색이면 안쪽 A-Rows/Starts를 E-Rows와 비교합니다. 해시·정렬 작업 영역의 LAST_EXECUTION과 TEMP도 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle 조인](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 해시 조인의 메모리와 TEMP 계산

위의 251 gets는 두 입력을 읽는 비용입니다. build 레코드에서 키와 출력 컬럼의 단순 투영 크기를 24B로 가정하면 12×24 = 288B입니다. 실제로는 버킷, 레코드 관리, 정렬된 메모리 주소 및 할당 단위 등의 공간도 사용합니다. 일반적으로 양쪽 테이블의 총 행 수보다 조인 직전의 행 수와 레코드 폭을 봅니다.

더 큰 입력에서 메모리에 남은 파티션 1개와 TEMP로 내려간 파티션 3개가 있다고 가정합니다. 디스크 파티션을 쓰는 데 build 40블록과 probe 120블록이 필요하고, 각각 한 번 다시 읽으면 물리 쓰기 160블록과 물리 읽기 160블록입니다. TEMP 블록이 8 KiB라면 각각 1.25 MiB입니다. 파티션이 다시 나뉘면 재기록과 재읽기를 별도로 더합니다. 실제 `LAST_EXECUTION`의 OPTIMAL·ONE PASS·MULTI-PASS와 `LAST_TEMPSEG_SIZE`를 확인합니다. [Oracle SQL 작업 영역](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL_WORKAREA.html)
