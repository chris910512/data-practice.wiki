# Transaction 에 대한 이해

### Transaction?
    일이 처리되기 위한 가장 작은 단위

### DBMS 별 격리 수준 전략
*  Oracle : read commit (커밋 된 것만 read 한다.) -- commit 전 데이터를 undo 에 두고 select 시 undo 영역을 읽는다. 
*  MySQL : phantom read (데이터가 보였다 안보였다 한다.) 
   1. 해결하기 위해서 repeatable read 이상 방식을 사용 해야 한다. 
   2. 데이터가 update 되어도, select 시작 할 때의 값이 보여지게 됨 (자기 트랜잭션 번호보다 낮은 undo 로그를 보고 select 한다.)
   3. 한 트랙잭션에서는 동일한 데이터가 보이는 것을 보장함