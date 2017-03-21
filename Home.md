# 新建Query对象
JpaQuery jpaQuery = Querys.newJpaQuery();

# 指定要查询的实体类
User modelUser =  jpaQuery.from(User.class);//从一个实体类中查询，返回对象是一个代理的实例，用于监听后续的用户操作

# 获取Where子句，用于限制结果集
Where where = jpaQuery.where();

# 
