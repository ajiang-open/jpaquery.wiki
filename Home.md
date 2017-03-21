# 新建Query对象
JpaQuery jpaQuery = Querys.newJpaQuery();

# 指定要查询的实体类
User modelUser =  jpaQuery.from(User.class);//从一个实体类中查询，返回对象是一个代理的实例，用于监听后续的用户操作

# And查询
```java
jpaQuery.where(user.getUserName()).equal("张三");
jpaQuery.where(user.getAge()).greatEqual(30);
```
翻译之后的JPQL是：
```sql
…… where user.userName = '张三' and user.age >= 30 ……
```
# Where子句
