## springbucks 作业
### 1题：
     用t_coffer完成CURD及事务测试，用t_order完成mybatis-generator产生代码和分页及redis缓存测试。 
     遇到问题：直接导入例子有时运行失败，joda，usertype依赖pom.xml版本改为LATEST运行成功
     t_order只能产生java文件无法产生OrderMapper.xml, 没有这个文件运行时会报错，后根据OrderCoffee.xml文件复制修改成OrderMappser.xml后运行成功

### 2题：
     貌似MySqlStatementParser方法通过就算校验成功，没动手实验
     public static boolean verifySql(String sql){
	com.alibaba.druid.sql.dialect.mysql.parser.MySqlStatementParser
	parser=new com.alibaba.druid.sql.dialect.mysql.parser.MySqlStatementParser(sql);
	boolean flag=true;
	try{
		List<com.alibaba.druid.sql.ast.SQLStatement> smtList=parser.parseStatementList();
	}catch(Exception e){
		flag=false;
		e.printStackTrace();
	}
	return flag;
   }
### 3题：
      单机创建6节点redis cluster步骤：
          1、创建redis服务的配置文件及数据卷
          # 创建目录
          mkdir -p /usr/local/docker-redis/redis-cluster
          # 切换至指定目录
          cd /usr/local/docker-redis/redis-cluster/
          # 在当前目录下创建6371文件夹，在文件夹下面创建config和data目录
          mkdir -p 6371/data 6371/conf
          //进入配置文件夹目录，并在目录下创建redis.conf文件,将下面的内容保存在redis.conf配置文件中
          cd 6371/conf
          vi redis.conf
          port 6371
          protected-mode no
          daemonize no
          appendonly yes
          cluster-enabled yes
          cluster-config-file nodes.conf
          cluster-node-timeout 15000
          cluster-announce-ip 127.0.0.1
          cluster-announce-port 6371
          cluster-announce-bus-port 16371

          参数解释：
          port：节点端口；
          protected-mode：保护模式，默认值 yes，即开启。开启保护模式以后，需配置 bind ip 或者设置访问密码；关闭保护模式，外部网络可以直接访问；
          daemonize：是否以守护线程的方式启动（后台启动），默认 no；
          appendonly：是否开启 AOF 持久化模式，默认 no；
          cluster-enabled：是否开启集群模式，默认 no；
          cluster-config-file：集群节点信息文件；
          cluster-node-timeout：集群节点连接超时时间；
          cluster-announce-ip：集群节点 IP，填写宿主机的 IP；
          cluster-announce-port：集群节点映射端口；
          cluster-announce-bus-port：集群节点总线端口。

          # 回到项目跟目录
          cd /usr/local/docker-redis/redis-cluster/
          # 复制文件夹，并修改将6371修改为对应的端口，如6372文件夹里面redis.conf文件里面的所有的6371都要修改为6372，包括16731也要修改为16372
          cp -r 6371/ 6372
          cp -r 6371/ 6373
          cp -r 6371/ 6374
          cp -r 6371/ 6375
          cp -r 6371/ 6376
          # 自行修改文件夹里面的内容
          # 此时这个目录下已经存在6371、6372、6373、6374、6375、6376这几个目录，并且这些目录下所有的配置文件都已经修改为和文件名对应的端口

          # 回到项目跟目录
          cd /usr/local/docker-redis/redis-cluster/
          # 创建docker-compose.yml，文件内容如下
          vi docker-compose.yml
          # 描述 Compose 文件的版本信息
          version: "2"

          # 定义服务，可以多个
          services:
            redis-6371: # 服务名称
              image: redis # 创建容器时所需的镜像
              container_name: redis-6371 # 容器名称
              restart: always # 容器总是重新启动
              network_mode: "host" # host 网络模式
              volumes: # 数据卷，目录挂载
                - /usr/local/docker-redis/redis-cluster/6371/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6371/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf # 覆盖容器启动后默认执行的命令

            redis-6372:
              image: redis
              container_name: redis-6372
              network_mode: "host"
              volumes:
                - /usr/local/docker-redis/redis-cluster/6372/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6372/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf

            redis-6373:
              image: redis
              container_name: redis-6373
              network_mode: "host"
              volumes:
                - /usr/local/docker-redis/redis-cluster/6373/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6373/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf
            redis-6374:
              image: redis
              container_name: redis-6374
              network_mode: "host"
              volumes:
                - /usr/local/docker-redis/redis-cluster/6374/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6374/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf
            redis-6375:
              image: redis
              container_name: redis-6375
              network_mode: "host"
              volumes:
                - /usr/local/docker-redis/redis-cluster/6375/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6375/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf
            redis-6376:
              image: redis
              container_name: redis-6376
              network_mode: "host"
              volumes:
                - /usr/local/docker-redis/redis-cluster/6376/conf/redis.conf:/usr/local/etc/redis/redis.conf
                - /usr/local/docker-redis/redis-cluster/6376/data:/data
              command: redis-server /usr/local/etc/redis/redis.conf
          	
          # 启动redis服务
          docker-compose up -d

          # 提示安装docker-compose
          apt-get install docker-compose

          创建redis集群
          # 随便进入一个容器节点，然后进入 /usr/local/bin/
          docker exec -it redis-6371 bash
          cd /use/local/bin
          # 使用redis-cli --cluster help查看集群的使用帮助
          # 通过redis-cli create命令实现 Redis Cluster 集群的创建。注意需要将ip:端口换成你自己的ip:端口,
          #--cluster-replicas 1 表示集群中主从服务器的比例，此处为1表示一个master服务器跟随一个slave服务器，
          # 遇到提示输入yes即可
          redis-cli --cluster create 127.0.0.1:6371 127.0.0.1:6372 127.0.0.1:6373 127.0.0.1:6374 127.0.0.1:6375 127.0.0.1:6376 --cluster-replicas 1

          至此一个高可用的 Redis Cluster 集群搭建完成

### 4题：
    string的有关命令
       set spingbucks  beijing
       get spingbucks
    list的有关命令:
       lpush lkey ll
       lpop lkey
    set的有关命令:
       sadd sss 111 222 3333
       smembers sss
    zset的有关命令:
       zadd kkk 100 shw 80 lzh 50 wer
       zrank key memeber
    hash的有关命令:
       hset key2 uuu 123
       hget key2 uuu
***

