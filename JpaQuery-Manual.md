# 集成方法

## Maven集成

```xml
<dependency>
    <groupId>com.jpaquery</groupId>
    <artifactId>jpaquery</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Gradle集成

```groovy
dependencies {
    compile "com.jpaquery:jpaquery:1.0.0"
}
```

# 从Lambda表达式开始
```java
Querys.query(query -> {
    Student modelStudent = query.from(Student.class);
    query.select(modelStudent.getClazz());
    query.join(modelStudent.getTeachers().get(0).getClazzs()).left(modelClazz -> {
        query.where(modelClazz.getName()).equal("aaa");
    });
    query.where(modelStudent.getName()).likeAllIfExist("张三");
    query.where(modelStudent.getName()).likeAll(modelStudent.getClazz().getName());
    logger.info(query.toQueryContent().toString());
    return null;
});
```
# 指定要查询的实体类
```java
User modelUser =  query.from(User.class);//从一个实体类中查询，返回对象是一个代理的实体实例，用于监听后续的用户操作。
```
翻译之后的JPQL是：
```sql
from User 
```
# And查询
```java
query.where(modelUser.getUserName()).equal("张三");
query.where(modelUser.getAge()).greatEqual(30);
```
翻译之后的JPQL是：
```sql
 where user.userName = '张三' and user.age >= 30 
```
# Or查询
```java
Or or = query.where().or();
or.get(XXXX).equal(XXXX);
or.get(XXXX).like(XXXX);
```
翻译之后的JPQL是：
```sql
 (xxxx = xxxx or xxxx like xxxx) 
```
# And和Or嵌套
类似于Or，And也可以单独抽出来，如下：
```java
And and = query.where().and();
and.get(XXXX).equal(XXXX);
and.get(XXXX).like(XXXX);
```
翻译之后的JPQL是：
```sql
 (xxxx = xxxx and xxxx like xxxx) 
```
同时，Or里面也可以And，如：
```java
Or or = query.where().or();
or.get(XXXX).equal(XXXX);
…,
or.get(XXXX).like(XXXX);

And and = or.and();
and.get(XXXX).equal(XXXX);
and.get(XXXX).like(XXXX);
```
翻译之后的JPQL是：
```sql
 (xxxx = xxxx or xxxx like xxxx and (xxxx = xxxx and xxxx like xxxx)) 
```
反之And里面也可以继续Or，从而实现无限嵌套的操作。
# 参数非空才匹配模式（省略if判断）
```java
query.where(modelUser.getUserName()).equalIfExists(a);//当a有值时才加入此条件
query.where(modelUser.getNickName()).likeIfExists(b);//当b有值时才加入此条件
```
# 关联实体字段查询
```java
query.where(modelUser.getCompany().getComcode()).equal("000000");//相当于 user.company.comcode = '000000'
```
翻译之后的JPQL是：
```sql
 user.company.comcode = '000000' 
```

# 多实体类查询
```java
Company modelCompany = query.from(Company.class);
```
翻译之后的JPQL是：
```sql
 from User,Company 
```
# 实体字段间相互匹配
```java
query.where(modelUser.getCompany().getName()).equal(modelCompany.getName());
```
翻译之后的JPQL是：
```sql
 user.company.name = company.name 
```
# 左右Like查询
```java
String code = "00";
query.where(modelUser.getCompany().getName()).likeLeft(modelCompany.getName());
query.where(modelUser.getCompany().getName()).likeRightIfExists(code);
```
翻译之后的JPQL是：
```sql
user.company.name like concat(company.name,'%') and user.company.name like '%00'
```
# 执行查询及结果
在Spring管理的任意Bean中，如果JPA环境有效，则可以通过如下方式获取EntityManager实例：
```java
@PersistenceContext
EntityManager em;
```
然后，可直接通过EntityManager对象来执行查询操作，如下（这里是假设还没有执行from(Company.class)的单实体查询情况）：
```java
List<User> users = (List<User>)query.list(em);
```
对于多实体查询，则结果如下：
```java

// 指定要查询的实体类型
User modelUser =  query.from(User.class);
Company modelCompany = query.from(Company.class);
// 执行查询操作，返回一个List
List<Object[]> objs = (List<Object[]>)query.list(em);
// List中的每一条记录是一个数组
Object[] rowObject = objs.get(0);
// 这个数组的第一个元素是第一张表的实体，第二个元素是第二张表的实体
User user = (User)rowObject[0];
Company company = (Company)rowObject[1];
```
# 限定结果集
查询唯一记录：
```java

// 指定要查询的实体类型
User modelUser =  query.from(User.class);
// 具体查询条件......
User user = query.one(em);// 如果有多行记录符合条件，则会抛出不满足唯一性异常
```
查询前5行记录：
```java

// 指定要查询的实体类型
User modelUser =  query.from(User.class);
List<User> users = query.top(em,5);
```
分页查询：
```java
// 指定要查询的实体类型
User modelUser =  query.from(User.class);
// 查询第一页数据（页数从0开始），每页10条记录
Page<User> userPage = query.page(em,0,10);
```
# 查询Select子句
以上例子中，都没有提及当我只查询一个字段或者几个字段，以及聚合函数用法等等，这里举几个例子。
## 普通查询
```java
// 指定要查询的实体类型
User modelUser =  query.from(User.class);
// 只查询名字和年龄
query.select(modelUser.getName());
query.select(modelUser.getAge());
// 执行查询操作，返回一个List
List<Object[]> objs = (List<Object[]>)query.list(em);
// List中的每一条记录是一个数组
Object[] rowObject = objs.get(0);
// 这个数组的第一个元素是名字，第二个元素是年龄
String name = (String)rowObject[0];
Integer age = (Integer)rowObject[1];
```
翻译后的JPQL如下：
```sql
select name,age from User......
```
## 聚合函数查询
distinct查询：
```java
query.select(modelUser.getName()).distinct();
```
翻译后的JPQL如下：
```sql
select distinct name from User......
```
sum查询：
```java
query.select(modelUser.getAge()).sum();
```
翻译后的JPQL如下：
```sql
select sum(age) from User......
```
# 子查询
## 构建子查询
```java
Clazz modelClazz = query.from(Clazz.class);
query.subQuery(subQuery->{
    Student modelStudent = subQuery.from(Student.class);
    subQuery.where(modelStudent.getClazz()).equal(modelClazz);
    subQuery.select(modelStudent.getId());
    query.where().exists(subQuery);
});
```

## in查询
```java
School modelSchool = subQuery.from(School.class);
subQuery.where(modelSchool.getName()).like("%市立中学");
subQuery.select(modelSchool.getSchoolCode());
query.where(modelUser.getSchoolCode()).in(subQuery);
```
翻译后的JPQL如下：
```sql
where user.schoolCode in (select school.schoolCode from School school where school.name like '%市立中学' ) 
```
## exists查询
也可以利用子查询做存在查询
```java
query.where().exists(subQuery);//存在查询
```
## any、some、all查询
还可以做HQL中特有的谓词子查询
```java
query.where(modelUser.getSchoolCode()).equal(subQuery.any());
query.where(modelUser.getSchoolCode()).equal(subQuery.some());
query.where(modelUser.getSchoolCode()).equal(subQuery.all());
```
分别相当于：
```sql
where user.schoolCode = any (select school.schoolCode from School school where school.name like '%市立中学' ) 
where user.schoolCode = some (select school.schoolCode from School school where school.name like '%市立中学' ) 
where user.schoolCode = all (select school.schoolCode from School school where school.name like '%市立中学' ) 
```
# 结果排序
```java
query.order(user.getUserName()).desc();
query.order(user.getAge()).asc();
```
翻译后的JPQL如下：
```sql
order by user.userName desc,user.age asc
```
# 内连接、左连接和右连接
```java
Student modelStudent = query.from(Student.class);
{
    query.join(modelStudent.getTeachers().get(0).getClazzs()).left(modelClazz -> {
        query.where(modelClazz.getName()).equal("aaa");
        query.join(modelClazz.getTeachers()).right(modelTeacher -> {
            query.where(modelTeacher.getName()).equal(modelClazz.getName());
        });
    });
}
query.where(modelStudent.getName()).equal("张三");
```
翻译后的JPQL如下：
```sql
from
    com.jpaquery.testcase.schema.Student as student 
left join
    student.teachers.clazzs as clazz 
        on clazz.name = 'aaa' 
right join
    clazz.teachers as teacher 
        on teacher.name = clazz.name 
where
    student.name = '张三'
```
# 分组查询
```java
query.group(modelUser.getUserName());
```
翻译后的JPQL：
```sql
group by user.userName
```
# Having子句
```java
query.having(modelUser.getId()).count().greatThan(20);
```
翻译后的JPQL：
```sql
having count(user.id) > 20
```
# Example查询
```java
public class VUser{
    String name;
    int age;
    //getter/setter...
}
// 新建查询器

User modelUser =  query.from(User.class);
// 新建一个普通值对象
VUser vUser = new VUser();
vUser.setName("小明");
vUser.setAge(11);
// 通过值对象构造查询条件，其中值对象里的同名字段将与model对象里的同名字段进行like条件映射
Examples.create().toQuery(query, vUser, modelUser);
```
翻译后的JPQL：
```sql
from User where name like '小明' and age = 11
```
# JPQL扩展
在where中加入一段纯JPQL，无限扩展JPQL构造能力
```java
query.where().append("and {a} = ? ")//只用大括号和问号来做属性和值占位符
.alias("a",modelCompany.getName())//这里的属性将匹配大括号占位符。
.args("XXX科技股份有限公司");//这里的参数将匹配?号占位符
```
翻译后的JPQL如下：
```sql
... and company.name='XXX科技股份有限公司'
```
**注：select子句也可以类似用法**