# IDEA配置
参考该链接：[使用IDEA进行远程调试](https://www.jianshu.com/p/302dc10217c0)

注意，这里需要设置远程服务器IP以及监听端口号，例如5005，这里的5005是在下面启动远程服务时需要用的。

# 服务器端启动需要debug的程序
注意：服务器端需要在新的端口（不与原本的端口号冲突）另外新启动服务

例如正常运行的issue服务是8005，此时可以考虑8775

可以备份一个debug的配置文件，专门用于debug
## 使用特定JVM参数运行服务端代码
```
nohup java -jar -Xdebug -Xrunjdwp:transport=dt_socket,suspend=n,server=y,address=5005 -Dspring.config.location=/home/fdse/codeWisdom/service/issue/debug/application-issue.properties /home/fdse/codeWisdom/service/issue/debug/issue-service-0.0.1-SNAPSHOT.jar > issue-debug.log 2>&1 &
```
# 在本地idea上打断点并启动debug
本地的代码需要和服务器上的代码一致