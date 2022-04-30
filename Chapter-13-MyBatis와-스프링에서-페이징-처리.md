MyBatis는 SQL을 그대로 사용할 수 있기 때문에 인라인뷰를 이용하는 SQL을 작성하고,   
필요한 파라미터를 지정하는 방식으로 페이징 처리를 하게됨   

이때 신경써야하는 점은 페이징 처리를 위해선 SQL을 실행할 때 몇 가지 파라미터가 필요하다는점임   

페이징 처리를 위해서 필요한 파라미터는 다음과 같음
1) 페이지번호(pageNum)
2) 한 페이지당 몇 개의 데이터(amount)를 보여줄 것인지

페이지 번호와 몇 개의 데이터가 필요한지를 별도의 파라미터로 전달하는 방식보단   
**아예 이 데이터들을 하나의 객체로 묶어서 전달하는 방식이 확장성이 더 좋음**   

`com.crow.domain` 패키지에 Criteria 이름의 클래스를 작성함   
Criteria는 기준을 의미하지만 여기선 검색의 기준으로 사용함   
#### Criteria.class
``` java
package com.crow.domain;

import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

@Getter
@Setter
@ToString
public class Criteria {
    private int pageNum;
    private int amount;

    public Criteria() {
        this(1, 10);
    }

    public Criteria(int pageNum, int amount) {
        this.pageNum = pageNum;
        this.amount = amount;
    }
}

```

Criteria 클래스의 용도는 pageNum과 amount 값을 같이 전달하는 용도지만 생성자를 통해서   
기본값을 1페이지, 10개로 지정해서 처리   
(내가 페이징 처리하는 경우 따라서 변경하면됨)   
lombok을 이용해서 getter/setter를 생성함   
<br><br>

## 13.1 MyBatis 처리와 테스트
BoardMapper는 인터페이스와 어노테이션을 이용하기 때문에 페이징 처리와 같이 경우에 따라   
SQL문 구문 처리가 필요한 상황에선 복잡하게 작성됨   
(SQL문이 길어지고 복잡해지면 개인적으론 XML로 처리하는것이 더 알아보기 쉽고 관리하기
쉽다는대 책 발행 년도가 19년도임 22년인 지금은 어떨지 모름)   

com.crow.mapper 패키지의 BoardMapper 인터페이스에 
위에 Criteria 타입을 파라미터로 사용하는 getListWithPaging() 메서드를 작성    
<br>
#### BoardMapper 인터페이스
```java
package com.crow.mapper;

import java.util.List;

import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Select;

import com.crow.domain.BoardVO;
import com.crow.domain.Criteria;

public interface BoardMapper {

// mapper.xml사용으로 인해 주석처리    @Select("select * from tbl_board where bno > 0")
    public List<BoardVO> getList();

    public List<BoardVO> getListWithPaging(Criteria cri);

    public void insert(BoardVO board);

    public void insertSelectKey(BoardVO board);

    public BoardVO read(Long bno);

    public int delete(Long bno);

    public int update(BoardVO board);

}

```

그리고 src/main/resources의 BoardMapper.xml에 getListWithPaging에 해당하는 태그를 추가   
#### BoardMapper.xml의 일부
```xml
<select id="getListWithPaging" resultType="com.crow.domain.BoardVO">
        <![CDATA[
        select
            bno, title, content, writer, regdate, updatedate
        from
            (
            select /*+INDEX_DESC(tbl_board pk_board) */
                rownum rn, bno, title, content, writer, regdate, updatedate
            from
                tbl_board
            where 
                rownum <= #{pageNum} * #{amount}
/* mybatis 사용전 = rownum <= 20 */
          
            )
        where 
            rn > (#{pageNum} -1) * #{amount}
/* MyBatis 사용전 = rn > 10 */
        ]]>
    </select>
```

작성된 BoardMapper.xml에서는 XML의 CDATA처리가 들어감   
CDATD섹션은 XML에서 사용할 수 없는 부등호를 사용하기 위함임   
XML을 사용할 경우에는 `<,>`는 태그로 인식하는데, 이로 인해서 생기는 문제를 막기 위함임   
(&lt; 나 &gt;와 같은 특수문자를 시용할 수도 있긴함)   

또한 인라인 뷰에선 BoardVO를 구성하는데 필요한 모든 칼럼과 ROWNUM을 RN이라는 가명을    
이용해서 만들어 주고 바깥쪽에 SQL에서는 RN 칼럼을 조건으로 처리함   

### 13.1.1 페이징 테스트와 수정
MyBatis의 `#{}`을 적용하기 전에 XML 설정이 제대로 동작하는지 테스트 코드를 먼저   
진행하는 것이 좋음   
src/test/java 내에 BoardMapperTests 클래스에 testPaging() 메서드를 추가함
#### BoardMapperTests.class에 메서드 추가
```
package com.crow.mapper;

import java.util.List;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import com.crow.domain.BoardVO;
import com.crow.domain.Criteria;

import lombok.Setter;
import lombok.extern.log4j.Log4j;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
@Log4j
public class BoardMapperTests {

    @Setter(onMethod_ = { @Autowired })
    private BoardMapper mapper;

    @Test
    public void testGetList() {
        mapper.getList().forEach(board -> log.info(board));
    }

    @Test
    public void testInsert() {
        BoardVO board = new BoardVO();
        board.setTitle("testInsert문 제목이라구");
        board.setContent("testInsert문 내용이라구");
        board.setWriter("testInsert문 작성자라구");

        mapper.insert(board);

        log.info(board);
    }

    @Test
    public void testInsertSelectKey() {
        BoardVO board = new BoardVO();
        board.setTitle("새로 작성하는 글 select key");
        board.setContent("새로 작성하는 내용 select key");
        board.setWriter("새로작성하는 이용자");

        mapper.insertSelectKey(board);

        log.info(board);

    }

    @Test
    public void testRead() {
        // 존재하는 게시물 번호로 테스트
        BoardVO board = mapper.read(4L);

        log.info(board);
    }

    @Test
    public void testDelete() {

        log.info("DELETE COUNT: " + mapper.delete(3L));
    }

    @Test
    public void testUpdate() {
        BoardVO board = new BoardVO();
        board.setBno(5L);
        board.setTitle("update제목");
        board.setContent("update내용");
        board.setWriter("update작성자");

        int count = mapper.update(board);
        log.info("UPDATE COUNT: " + count);
    }
    
    @Test
    public void testPaging() {
        
        Criteria cri = new Criteria();
        cri.setPageNum(3);
        cri.setAmount(10);
        
        List<BoardVO> list = mapper.getListWithPaging(cri);
        
        list.forEach(board -> log.info(board.getBno()));
    }

}

```