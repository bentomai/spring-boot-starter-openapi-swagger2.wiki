<h1 align="center">spring-boot-starter-openapi-swagger2</h1>

本教程旨在指导如何使用 spring-boot-starter-openapi-swagger2 组件在 Spring Boot 3.x 及更高版本的项目中继续使用 Swagger 2 注解。该组件兼容最新的 OpenAPI 规范，使得现有的 Swagger 2 注解能够在新的 OpenAPI 标准下正常工作。

## 特性
* 兼容性：完全兼容 Spring Boot 3.x 及以上版本。
* 无缝迁移：允许开发者在不改变现有 Swagger 2 注解的情况下轻松迁移到 OpenAPI 标准。
* 易于集成：提供简单的配置选项，方便快速集成到现有项目中。
* 安全性：提供生产环境下的安全建议，避免常见的安全风险。

## 快速开始
### 添加依赖
在您的项目的 pom.xml 文件中添加以下依赖：
```java
<dependency>
    <groupId>io.github.bentomai</groupId>
    <artifactId>spring-boot-starter-openapi-swagger2</artifactId>
    <version>1.0.0</version>
</dependency>
```


### 新建 SpringDocAutoConfiguration 类
创建一个新的类 SpringDocAutoConfiguration，并在其中定义 OpenAPI 文档的基本结构：


```java
@Configuration
public class SpringDocAutoConfiguration {

    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
            .info(new Info().title("Your Application Title").description("Your Application Description"))
            .servers(Arrays.asList(
                new Server().url("http://localhost:8080")
            ));
    }
}
```

### 添加 springdoc yml 配置
在 src/main/resources 目录下创建 springdoc.yml 文件，并添加以下配置：

```xml
springdoc:
  api-docs:
    path: /v3/api-docs
    enabled: true
  swagger-ui:
    enabled: true
    path: /swagger-ui.html
    tags-sorter: alpha
  group-configs:
    - group: 'test'
      display-name: '系统测试模块'
      paths-to-match: '/test/**'
      packages-to-scan: io.github.bentomai
```
## 示例项目
您可以参考 [GitHub 示例项目](https://github.com/bentomai/spring-boot-starter-openapi-swagger2-example)，了解更多关于如何使用此组件的实际例子。

## 注意事项
* 适用范围：适用于 Spring Boot 3.x 及以上版本的应用程序。
* 安全性：尽管本组件经过测试，但我们**强烈建议在生产环境中谨慎使用**，并采取适当的安全措施（例如，限制对 API 文档的访问）。
* 技术支持：我们按“原样”提供，没有任何明示或暗示的任何形式的保证。我们不对本组件的可用性、及时性、准确性或完整性作出任何承诺。**对于因使用本组件而产生的任何直接或间接损失，我们不承担责任**。
* 更新与维护：我们将尽力保持本组件的稳定性和兼容性，但保留随时修改、暂停或终止本组件的权利，恕不另行通知。
* 第三方服务：如果本组件中包含第三方软件或服务，这些第三方软件或服务的使用受各自独立的许可协议约束。
## 许可证
本项目遵循 Apache License 2.0 许可证。详情请参阅 LICENSE 文件。