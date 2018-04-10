Hadoop实战
目的：学习hadoop，仅用于学习环境中的实践
环境：笔记本PC（win10-chinese）、VMware Workstation10
搭建过程：
一、	Linux环境的搭建
1、	Linux下载：（我使用的是：ubuntu server）下载地址：http：releases.ubuntu.com/precise/
这里下载的是：ubuntu-12.04.5-server-i386.iso（自行选择合适版本）
2、	安装：
新建虚拟机：打开VM,然后文件-新建虚拟机-自定义（高级）-下一步-下一步-稍后安装操作系统-Linux（ubuntu）-下一步-修改名称（master）\修改位置-一直选择默认-网络类型（使用桥接）-之后全选择默认
安装：虚拟机-设置-硬件-CD/DVD-使用ISO映像文件（选择下载的映像iso文件）-启动虚拟机-安装过程参考http://wiki.ubuntu.hk/w/Install_Ubuntu_server（选择English语种、Hostname设置为master、用户名hadoop,密码自行设置、安装SSH）
3、	配置Linux
修改网络参数：启用网卡eth0 (sudo ifconfig eth0 up)、修改网络参数文件（sudo nano /etc/network/interfaces 如图，ip\网关\dns\子网掩码与宿主机网卡一致）-重启网卡或虚拟机（当重启网卡不管用时可重启虚拟机）

可能出现的问题：虚拟机的桥接网卡找不到：关闭虚拟机-编辑-虚拟机网络编辑器-恢复默认设置-选择所需桥接到的网卡-虚拟机-设置-网络适配器-桥接模式
4、	配置远程管理
安装SSH :(sudo apt-get update  sudo apt-get openssh-server  sudo apt-get openssh-client )(需联网使用)
使用SecuerCRT(远程登录)：下载安装-建立连接-输入远程的IP、用户名-保存远程指纹-输入密码、连接成功
使用Winscp（）: 下载安装-建立连接-输入远程的IP、用户名-保存远程指纹-输入密码、连接成功
5、	安装JAVA环境
下载jdk(jdk-8u151-linux-i586.tar.gz)
利用winscp上传jdk到/home/hadoop/
解压(sudo tar zxvf ./ jdk-8u151-linux-i586.tar.gz  -C /usr/lib     )
配置环境变量：
 
使之生效：（source /etc/profile）
检测：（java -version）
6、	克隆其他虚拟机
虚拟机-管理-克隆-从当前状态克隆-创建完整克隆-修改克隆机名字为slave1、slave2
修改IP、修改host文件  、检测是否能pingtong主从虚拟机主机名（ping master  ping slave1   ping slave2  ）
7、	配置SSH公钥：
测试ssh （ssh localhost ）
生成密钥对：（ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa）
将公钥添加到密钥环：（cat id_rsa.pub>>./authorized_keys）
将认证文件复制到从节点：建立.ssh目录 （mkdir .ssh）在/home/Hadoop/下
（scp authorized_keys hadoop@slave1:/home/hadoop/.ssh）
SSH服务器设置(此时可以设置服务器只能使用公钥登陆，因实验需要暂不设置)
此时可以从master无密码登陆到slave1、slave2
二、	Hadoop的安装配置
（hadoop安装有多种方式，这里采用分布式安装方式）
1、	下载hadoop并上传到服务器
下载地址：（https://mirrors.tuna.tsinghua.edu.cn/apache/hadoop/common/hadoop-1.2.1/）版本为：hadoop-1.2.1.tar.gz
上传到/home/hadoop/目录
解压到当前：(tar hadoop-1.2.1.tar.gz)
2、	修改/hadoop/conf/ masters文件		
（hadoop@master:~/hadoop/conf$ sudo nano masters）#localhost  master
3、	修改/hadoop/conf/ slavers文件		
（hadoop@master:~/hadoop/conf$ sudo nano slaves）#localhost  master slave1 slave2
4、	配置环境变量
（sudo nano /etc/profile）
export HADOOP_HOME=/home/hadoop/hadoop
export PATH=$PATH:$HADOOP_HOME/bin
5、	修改hadoop-env.sh文件
export JAVA_HOME=/usr/lib/jdk
6、	修改core-site.xml
<configuration>
<property>  
<name>fs.default.name</name>
<value>hdfs://master:9000</value> 
</property>
<property>  
<name>hadoop.tmp.dir</name>
<value>/home/hadoop/hadoop/tmp</value>
</property>


</configuration>
	7、修改hdfs-site.xml
<configuration>
<property>
<name>dfs.replication</name>
<value>3</value>                 
</property>
</configuration>
7、	修改mapred-site.xml
<configuration>
<property>
<name>mapred.job.tracker</name>
<value>master:9001</value>
</property>
</configuration>
8、	将hadoop的安装目录复制到slave1、slave2
(scp –r hadoop hadoop@slave1:/home/hadoop/hadoop)
(scp –r hadoop hadoop@slave2:/home/hadoop/hadoop)
9、	hadoop启动
（1）	格式化一个新的分布式文件系统
hadoop@master:~/hadoop$ bin/hadoop namenode -format 
（2）	启动所有节点
bin/start-all.sh
（3）	查看进程jps
（4）	关闭bin/stop-all.sh


