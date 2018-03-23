## 前言
这段时间一直听说微服务，一直想探究一下，今天终于算数有点时间和下定决心来学习下。
但当我试着去了解下，就真心感觉好用了。之前我们想要去写一个简单的数据存储、查询的简单服务，我们就要有很多配置：
> * web配置
> * 数据源配置
> * spring配置
> * 日志配置
> * ..........

然而，我按照教程创建一个最基础的服务（返回一个字符的简单接口），简单的我简直觉得，就是没啥说了，直接走起，看效果先。

## 项目创建
> * 地址：http://start.spring.io/
> * 说明：按照图示，直接选择要建的基本选择（maven、java、2.0.0、......）
> * 下载项目
> * 使用IDEA打开
![](http://wx4.sinaimg.cn/mw690/5ec9be34gy1fpn6b2gl8fj21kw0r9teh.jpg)

## 项目目录
> * 这里我将导出的项目改成多模块了，只是在包引用上的改变，便于我后续真个项目测试学习的方便。
> * 这里注意，DemoApplication必须要放到一个包里面，不然会出现一个报错（你会遇到的，哈哈哈哈）。
![](http://wx2.sinaimg.cn/mw690/5ec9be34gy1fpn6thw6cxj20iw0e80u0.jpg)

## 项目执行
> * 直接运行DemoApplication即可
![](http://wx3.sinaimg.cn/mw690/5ec9be34gy1fpn6xp002ij20ye0f040j.jpg)

## 运行
> * 浏览器中直接：localhost:8080/hello
> * 这时，你就可以看到页面内容了，就是这么简单。

父级模块Pom配置
```pom
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.myylm</groupId>
	<artifactId>hmmzhtx_multi</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	
	<!-- 模块说明：这里声明多个子模块 -->
	<modules>
		<module>springframework-web</module>
		<module>thymeleaf-web</module>
		<module>HelloWord</module>
	</modules>
	<packaging>pom</packaging>

	<name>hmmzhtx_multi</name>
	<description>Demo project for Spring Boot</description>


	<!-- 继承说明：这里继承SpringBoot提供的父工程 -->
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.0.0.RELEASE</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<!--核心模块，包括自动配置支持、日志和YAML-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter</artifactId>
		</dependency>

		<!--测试模块，包括JUnit、Hamcrest、Mockito-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>

		<!--热启动模块-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<optional>true</optional>
		</dependency>

		<!--web模块-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<!--前端模版引擎-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-freemarker</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-thymeleaf</artifactId>
		</dependency>

		<!--内存存储  缓存-->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-redis</artifactId>
		</dependency>
	</dependencies>


	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<version>1.3.0.RELEASE</version>

				<configuration><!-- 指定该Main Class为全局的唯一入口 -->
					<mainClass>com.myylm.DemoApplication</mainClass>
					<layout>ZIP</layout>
				</configuration>
				<executions>
					<execution>
						<goals>
							<goal>repackage</goal><!--可以把依赖的包都打包到生成的Jar包中-->
						</goals>
						<!--可以生成不含依赖包的不可执行Jar包-->
						<!-- configuration>
                          <classifier>exec</classifier>
                        </configuration> -->
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
</project>
```
项目地址
github：https://github.com/hmmzhtx/hmmzhtx_multi_spring_boot