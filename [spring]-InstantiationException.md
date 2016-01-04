### InstantiationException

junit test 후 내가 만난 에러

`````
org.springframework.beans.factory.BeanCreationException: 
Error creating bean with name 'CandidateDear' defined in class path resource [beansInXml.xml]: 
Instantiation of bean failed; 
nested exception is org.springframework.beans.BeanInstantiationException: 
Could not instantiate bean class [org.baeldung.web.BeanA]: 
Is it an abstract class?; 
nested exception is java.lang.InstantiationException
````
CadidateDear Model과 CandidateDAO를 생성 후 만난 에러   

1. applicationContext 에서 문제가 있는지 살펴봤다. -> 문제가 없다.
2. Exception이름을 검색해서 어떤 종류의 에러인지 파악.  
'니가 추상클래스를 생성하라고 하는데 난 못하겠어!' 라는 뜻이라는 검색 결과가 많았다.       
응? 나는 추상클래스는 만든적이없는데? 뭐지?
3. CandidateDAO bean생성 문제라고 생각했는데, 자세히 보니 CandidateDear가 문제였다.
````
Instatiation 
def. Instance can generally refer to any running process, or specifically to an object as in an instance of a class [wiki]
````
````
result = jdbcTemplate.query(sql,new Object[] {placeId}, new BeanPropertyRowMapper<CandidateDear>(CandidateDear.class));
````

문제가 된 line인데 여기에서 
BeanPropertyRoaMapper가 CandidateDear instance를 알아서 생성해서 mapping해주고 있는데
얘는 아마도 default constuctor기준으로 instance를 생성하고 mapping하나보다 하고 추측할 수 있었다. 

----

역시나 찾아보니 그러하다. 
[spring docs의 친절한 BeanPropertyRowMapper설명](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/jdbc/core/BeanPropertyRowMapper.html)

````
public class BeanPropertyRowMapper<T>
extends Object
implements RowMapper<T>
RowMapper implementation that converts a row into a new instance of the specified mapped target class. The mapped target class must be a top-level class and it must have a default or no-arg constructor.

Column values are mapped based on matching the column name as obtained from result set metadata to public setters for the corresponding properties. The names are matched either directly or by transforming a name separating the parts with underscores to the same name using "camel" case.
Mapping is provided for fields in the target class for many common types, e.g.: String, boolean, Boolean, byte, Byte, short, Short, int, Integer, long, Long, float, Float, double, Double, BigDecimal, java.util.Date, etc.
To facilitate mapping between columns and fields that don't have matching names, try using column aliases in the SQL statement like "select fname as first_name from customer".
````

* DB 컬럼명과 객체의 field name 같지 않은 경우, sql query에서 as using_underscores 언더스코어를 이용해 
자동으로 매핑할 수 있는 이름으로 바꿔주면 해결된다!!

````
For 'null' values read from the databasem, we will attempt to call the setter, but in the case of Java primitives, this causes a TypeMismatchException. This class can be configured (using the primitivesDefaultedForNullValue property) to trap this exception and use the primitives default value. Be aware that if you use the values from the generated bean to update the database the primitive value will have been set to the primitive's default value instead of null.
```` 
--------

[문제를 쉽게 해결할 수 있게 InstantiationException 발생 상황을 정리해준 블로그]
(http://craftingjava.blogspot.kr/2012/06/javalanginstantiationexception.html)

**What is meant by Instantiation Exception?**
* There are certain classes exists for which we cannot create objects.Lets see what are those classes.

  1.We all know that an abstract class cannot be instantiated.But there are some other ways available, through which we can try to instantiate a abstract class.If we use the newInstance() method for creating the object then we will not get that error at compile time.But you will get this Instantiation exception thrown.  
  2.An abstract class,an interface,even primitive data types like int,float,double,byte can also be represented as the Class objects.Except ordinary class other classes cannot be instantiated.  
  3.A class that has no default constructor i.e a constructor with no arguments.This default constructor is needed only when an argumented constructor is already defined, otherwise it is not needed.  
Look at the following example to understand how to use newInstance() method
```
class A
{
}
class B
{
......
Class a=Class.forName("A");//representing an ordinary class
a.newInstance();
}
````

As you see this is another way of instantiating a class.The Class.forName() method will return the object of class Class.Using that object we can call the newInstance() method to instantiate the class A.
Similarly  for an interface like Serializable() we can do as follows
Class b=Serializable.class;
b.newInstance();
Here Serializable is an interface but i have represented it as a class using the newInstance() method.

**When will be this exception is thrown?**
 
When we try to instantiate the following classes using the newInstance() method, then this exception will be thrown.  
  1. Trying to instantiate an abstract class.  
  2.statements that involves instantiating an interface.  
  3.An array class  
  4.A legitimate class that has no nullary constructor.   