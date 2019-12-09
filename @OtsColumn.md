### 说明

```java
import org.springframework.boot.autoconfigure.tablestore.utils.compress.NoCompress;

import java.lang.annotation.*;

@Target({ElementType.METHOD, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
public @interface OtsColumn {
    /**
     * 是否是主键
     *
     * @return
     */
    boolean primaryKey() default false;

    /**
     * 是否是自增（只有主键可自增）
     *
     * @return
     */
    boolean autoIncrease() default false;

    /**
     * 表格存储存储的字段名称
     *
     * @return field name
     */
    String name() default "";

    /**
     * 是否可写
     *
     * @return
     */
    boolean writable() default true;

    /**
     * 是否可读
     *
     * @return
     */
    boolean readable() default true;

    /**
     * 字段类型（默认字段本身类型）
     *
     * @return field class type
     */
    Class<?> clazz() default void.class;

    /**
     * 字段子类型（一般当为List时设置）
     *
     * @return element class type
     */
    Class<?> elementClazz() default void.class;

    /**
     * 字符集（默认utf-8），一般是byte[]转String或String转byte[]时设置
     *
     * @return element charset
     */
    String charset() default "utf-8";

    /**
     * 压缩（默认不压缩），一般存放byte[]时设置
     *
     * @return
     */
    Class<?> compress() default NoCompress.class;
}
```

### 样例