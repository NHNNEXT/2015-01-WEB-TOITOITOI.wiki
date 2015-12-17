중국어가있긴하지만 example이 아주 상세히 영어로 나와있음!!!
[JDBC Template Example](http://davyjones2010.iteye.com/blog/1991927)

-----
####JdbcTamplate 관련 삽질 기록
```{.java}
jdbcTemplate.queryForObject(sql,new BeanPropertyRowMapper<Reply>(Reply.class),id);
```
* error log를 찾을 수 없어서 junit으로 테스트했더니 정확한 오류내용을 알려주었다. 
* Reply의 field와 mapping하는 중 int likes = null(from DB)를 실패하는 것이 문제였음.
* !!!!객체의 모든 field를 Integer로 바꾸고 문제가 해결됨!!!!

```{.java}
public List<Reply> getReplys(Integer pid)
```
List<내가만든Object>로 return하고 싶을 때는 queryForList를 못 쓴다!!!

  1. If we want to return a list of primary element, we can use queryForList.
    But **if we need return a list of customized element, we can use query(sql, rowMapper) instead.**
  2. The first segment of methods are appropriate when you don't have a domain model.
    They can be seen as an enhancement for queryForMap().