# TABLE ACCESS BY INDEX ROWID BATCHED

ROWID를 모아 같은 데이터 블록에 대한 작업을 묶을 수 있습니다. 출력 순서가 필요하면 SQL에 ORDER BY를 지정합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index(e plan_emp_pk) */ pad
FROM plan_emp e
WHERE id BETWEEN 1001 AND 1080;
```

## 행 수와 블록 접근

모델의 인덱스 2 gets + heap 2블록 각 1회 = 4 gets와 80행입니다. 매 ROWID마다 get하는 모델이면 인덱스 2 + 테이블 80 = 82 gets입니다. 실제 배치 경계와 재사용은 실행 통계로 확인합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
TABLE ACCESS BY INDEX ROWID BATCHED PLAN_EMP  Starts 1  A-Rows 80  Buffers 4
  INDEX RANGE SCAN PLAN_EMP_PK                 Starts 1  A-Rows 80  Buffers 2
```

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

## 실제 ROWID의 분포 확인

```sql
SELECT DBMS_ROWID.ROWID_RELATIVE_FNO(rowid) AS file_no,
       DBMS_ROWID.ROWID_BLOCK_NUMBER(rowid) AS block_no,
       COUNT(*) AS matched_rows
FROM plan_emp
WHERE id BETWEEN 1001 AND 1080
GROUP BY DBMS_ROWID.ROWID_RELATIVE_FNO(rowid),
         DBMS_ROWID.ROWID_BLOCK_NUMBER(rowid)
ORDER BY file_no, block_no;
```

실제 테이블이 모델 배치와 같다면 두 줄에 각각 40행이 집계됩니다. 블록을 세는 이 SQL은 별도 탐색이므로 앞의 `DISPLAY_CURSOR`를 먼저 캡처합니다. 고유 데이터 블록 수와 대상 쿼리의 heap get 수를 같이 보면, 같은 블록을 몇 차례 요청했는지 분석할 수 있습니다.
