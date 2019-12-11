### 说明

该注解为类级别注解，相关配置如下：

| Field  | Data Type  | Description             |
| :----- | :--------- | :---------------------- |
| name   | String     | 标注该对象映射的表名	|
| index  | String     | 标准该对象映射的索引名	|

### 使用样例
```java
@Table(name = "news_table", index = "news_index")
public class A {
    // ...
}
```