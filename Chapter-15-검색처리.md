# feedback

# 15 검색처리
게시물 관리에서 마지막은 다양한 검색 처리임   
검색 기능은 다시 검색 조건과 키워드로 나누어 생각해 볼 수 있음   
검색조건은 일반적으로 `<select> or <checkbox>`를 이용하는 경우가 많음   

과거엔 `<checkbox>`를 이용하는 경우가 많았지만 요즘엔 일반 사용자들은 `<select>`를   
관리자용 이나 검색 기능이 강한 경우에만 `<checkbox>`를 이용하는 형태가 대부분임   

예제는 가장 흔한 `<select>` 태그를 이용해서 검색 기능과 화면을 처리함   
<br>

## 15.1 검색 기능과 SQL
게시물의 검색 기능은 두가지로 분류 가능
 * 제목/내용/작성자와 같은 단일 항목 검색
 * 제목 or 내용, 제목 or 작성자, 내용 or 작성자, 제목 or 작성자와 같은 다중 항목 검색    

게시물의 검색이 붙으면 가장 신경 쓰이는 부분은 역시 SQL 쪽임   
**오라클은 페이징 처리에 인라인뷰를 이용하기 때문에 실제로 검색 조건에**   
**대한 처리는 인라인뷰의 내부에서 이루어져야 함**   

단일 항목의 검색은 검색 조건에 따라서 칼럼이 달라지고,   
LIKE 처리를 통해서 키워드를 사용하게 됨     

만일 2페이지에 해당하는 데이터를 `제목`으로 검색하고,   
키워드는 `test`라고 한다면 다음과 같은 SQL문이 작성됨
```sql
select 
* 
from
    (
        select  /*+Index_desc(tbl_board pk_board)  */
            rownum rn , bno, title, content, writer, regdate, updatedate
        from 
            tbl_board
        where
        title like '%test%'
    
        and rownum <= 20
    )
where rn > 10;
```
단일 항목은 인라인뷰 안쪽에서 필요한 데이터를 가져올 때 검색 조건이   
적용되어야 하기 때문에 WHERE문 뒤에 검색 조건이 추가되고,   
ROWNUM 조건이 뒤따르게 하면 문제가 없음   

### 15.1.1 다중 항목 검색
문제는 2개 이상의 조건이 붙는 다중 항목 검색임   
예를 들어 title에 `test`나 content에 `새로`라는 문자열이 있는 게시물을   
검색하고 싶다면 다음과 같이 작성될 것이라고 예상됨
```sql
select 
* 
from
    (
        select  /*+Index_desc(tbl_board pk_board)  */
            rownum rn , bno, title, content, writer, regdate, updatedate
        from 
            tbl_board
        where
         title like '%test%' or content like '%새로%'
    
        and rownum <= 20
    )
where rn > 10;
```

해당 SQL문은 구문 자체는 이상이 없지만, 실제 동작시 10개의 데이터가 아니라   
많은 양의 데이터가 나오는 것을 볼 수 있음   

**이렇게 많은 양의 데이터가 나온 이유는 위 SQL문의 AND연산자가 OR연산자보다**   
**우선 순위가 높기 때문에 `ROWNUM`이 20보다 작거나 같으면서(AND)**   
**제목에 `test`라는 문자열이 있거나(OR) 내용에 `새로`라는 문자열이 있는경우는**   
**많기 때문에 결과에 많은 양의 데이터를 가져옴**    

AND와 OR이 섞여있는 SQL문을 작성할 때에는 우선 순위 연산자인 `()`를 이용해서 OR 조건들을 처리해야함   
<br>

아래와 같은 sql문 실행시 10개의 결과만 보여줌
``` sql
select 
* 
from
    (
        select  /*+Index_desc(tbl_board pk_board)  */
            rownum rn , bno, title, content, writer, regdate, updatedate
        from 
            tbl_board
        where
         (title like '%test%' or content like '%새로%')
        and rownum <= 20
    )
where rn > 10;
```
2022-05-18 오후 6시548분 15.2 myBatis의 동적 SQL전까지함
<br><br>

## 15.2 MyBatis의 동적 SQL
