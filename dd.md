docker 笔记

docker info      	 					docker当前信息
docker version    						罗列当前 docker客户端版本以及服务端版本的一些信息
docker search     						docker 查找当前景象信息
docker pull java  						拉取相关的镜像信息(需要理解docker拉取的时候的这种层级概念)
docker images     						获取当前的镜像集合信息

docker runt -it [镜像名称]				启动docker镜像，例如:docker run -d java  docker run 里面的命令结束了 container就结束了;it 交互式指令
docker run [镜像名称] evn    				向镜像传递环境变量
docker run -d=true [镜像名称]				镜像后台运行
docker exec 							进入到容器中
docker ps								当前正在运行的
docker ps -a 							列出全部镜像
docker create -it --name=[名称] 镜像名称 docker crete -it --name=mysqjava java 实际理解成创建了一个容器
docker start [名称] 						docker执行
docker rm    [名称] 						删除创建的docker镜像


FROM java:8								提供的基础镜像
VOLUME /tmp
ADD eureka-server.jar app.jar
RUN bash -c 'touch /app.jar'            在这个容器内执行一个标准的命令
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]



