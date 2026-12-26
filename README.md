# xbatis-spring-boot-native-image

xbatis-spring-boot-native-image 是 xbatis在 Spring Boot 的 GraalVM Native Image 环境下正常工作所需的一整套
AOT（提前编译）适配方案。

## maven 引入

```xml
<dependency>
    <groupId>cn.xbatis</groupId>
    <artifactId>xbatis-spring-boot-native-image</artifactId>
    <version>1.0.0</version>
</dependency>
```

## 普通VO 需要配合 @XbatisNative 注解 (目前暂时没这个注解)

## 其他不需要

## demo 示例

xbatis-spring-boot-native-image-demo：[xbatis-spring-boot-native-image-demo](https://github.com/xbatis/xbatis-spring-boot-native-image-demo)

## 特别鸣谢

mybatis-plus-spring-boot-native-image: [https://github.com/baomidou/mybatis-plus/tree/3.0/spring-boot-starter/mybatis-plus-spring-boot-native-image)