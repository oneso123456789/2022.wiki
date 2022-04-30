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
            where rownum <= #{pageNum} * #{amount}
            )
        where rn > (#{pageNum} -1) * #{amount}
        ]]>
    </select>
```