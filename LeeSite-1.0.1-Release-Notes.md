# LeeSite 1.0.1 Release Notes

## 支持 Maven overlayers

在 leesite-module/pom.xml 增加了 maven-war-plugin 的配置：

* attachClasses
* archiveClasses

该配置可将本项目打包成：

* leesite-module.war
* leesite-module-classes.jar

war 包用于 overlayers，jar 包用于依赖调用