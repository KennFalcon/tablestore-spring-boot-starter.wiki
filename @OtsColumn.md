### 说明

该注解为字段级别注解，相关配置如下：

| Field          | Data Type                            | Description                           |
| :------------- | :----------------------------------- | :------------------------------------ |
| primaryKey     | boolean(default false)		| 是否是主键				|
| autoIncrease   | boolean(default false)		| 是否是自增（只有主键可自增）		|
| name           | String				| 表格存储存储的字段名称			|
| writable       | boolean(default true)		| 是否可写				|
| readable       | boolean(default true)		| 是否可读				|
| type           | OtsColumnType			| 存储到OTS中的类型			|
| compress       | Class<?>(default NoCommpress.class)	| 压缩（默认不压缩），一般存放byte[]时设置	|

### OtsColumnType与OTS类型对应表

| OtsColumnType  | PrimaryKeyType    | ColumnType  |
| :------------- | :---------------- | :---------- |
| STRING         | STRING            | STRING      |
| INTEGER        | INTEGER           | INTEGER     |
| BOOLEAN        | _**Not support**_ | BOOLEAN     |
| DOUBLE         | _**Not support**_ | DOUBLE      |
| BINARY         | BINARY            | BINARY      |

### 若OtsColumnType为空时，字段类型对应表

| Java Data Type      | PrimaryKeyType    | ColumnType  |
| :------------------ | :---------------- | :---------- |
| Short(short)        | INTEGER           | INTEGER     |
| Integer(int)        | INTEGER           | INTEGER     |
| Long(long)          | INTEGER           | INTEGER     |
| Float(float)        | _**Not support**_ | DOUBLE      |
| Double(double)      | _**Not support**_ | DOUBLE      |
| Boolean(boolean)    | _**Not support**_ | BOOLEAN     |
| String              | STRING            | STRING      |
| Byte\[\](byte\[\])  | BINARY            | BINARY      |

其他类型写入获取读取时，会先转为JSON，以STRING类型写入或读取OTS

### 样例