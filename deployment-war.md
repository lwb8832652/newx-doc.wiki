# Tomcat WAR 部署

> 原文：https://doc.iocoder.cn/deployment-war/

友情提示：

参考 [《Spring Boot 打包为 war 包，部署 tomcat》](https://blog.csdn.net/qq_37559701/article/details/138492755) ，已验证可行。

① 修改 `yudao-server` 目录的 `pom.xml` 文件，添加 `war` 包的打包配置：

```XML
<!-- <packaging>jar</packaging> -->
<packaging>war</packaging>
```

继续修改该 `pom.xml` 文件，添加 `spring-boot-starter-tomcat` 依赖：

```XML
        <!-- 排除内置tomcat，用于war包部署 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-tomcat</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

        <!-- 添加servlet api依赖，用于war包部署 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>
```

② 修改 `YudaoServerApplication` 类，继承 `SpringBootServletInitializer` 类，并重写 `configure` 方法。保留原有注解和 `main` 方法：

```java
public class YudaoServerApplication extends SpringBootServletInitializer {
    /**
     * 用于 WAR 包部署到外部 Tomcat
     */
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(YudaoServerApplication.class);
    }
}
```

③ 根目录执行打包命令：

```bash
mvn clean package -Dmaven.test.skip=true
```

后续，部署到 Tomcat 的时候，使用 `yudao-server/target/yudao-server.war` 文件。

注意，`context-path` 需要为 `/` 噢！
