第二章安装<br>
##视频文档下载：https://gitee.com/JeeHuangBingGui/jeeSpringCloud/attach_files<br>

工具地址：

maven:

![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/105903_546150a2_132236.png "1.png")
![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/105918_8c6663e1_132236.png "2.png")  
![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/105926_ce037ac5_132236.png "3.png")

Redis:

 ![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/105944_c34f3009_132236.png "4.png")

ActiveMQ:

 ![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/110011_2e2aaa59_132236.png "5.png")

一、命令运行安装部署
1.	运行JeeSpring/tools/maven目录下的settings.bat文件(如上图)，用来设置maven仓库路径，并按提示操作（设置PATH系统变量、（选用Eclipse才需要）配置Eclipse）。
2.	导入数据表并初始化数据：把JeeSpring/db/ jeespring_schema_V2.0.sql导入到数据库（还有扩展sql文件）。
注意建议复制到SQL编辑器里面执行：![输入图片说明](https://images.gitee.com/uploads/images/2018/1102/173134_557ee038_132236.png "屏幕截图.png")
3.	设置数据源：JeeSpring/JeeSpringCloud /src/main/resources/ application.yml
 ![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/110059_214aeed7_132236.png "6.png")
4.	执行JeeSpring/JeeSpringCloud/bin/ package.bat
5.	执行JeeSpring/JeeSpringCloud/bin/ run.bat
6.	访问工程：http://127.0.0.1:8888  用户名：admin  密码：admin

二、开发工具安装部署
1.	运行JeeSpring/tools/maven目录下的settings.bat文件，用来设置maven仓库路径，并按提示操作（设置PATH系统变量、（选用Eclipse才需要）配置Eclipse）。
2.	执行JeeSpring/JeeSpringCloud/bin/ install.bat
3.      执行JeeSpring/JeeSpringCloud/bin/idea.bat或 JeeSpring/JeeSpringCloud/bin/eclipse.bat生成工程文件。(推荐使用idea)
4.	将 JeeSpringCloud工程导入到eclipse/ idea（推荐）。<br>
##注意：一点要用idea.bat文件生成项目，后用IDEA打开根目录下JeeSpring.ipr项目。##<br>
##注意：如果提示要转换项目，就按转换，转换后关闭项目，在用IDEA打开根目录下JeeSpring.ipr项目。##<br>
##注意：不用使用中文路径。<br>
##注意：eclipse部署方式运行不起来建议先用idea部署运行。 12月提供完整eclipse部署说明。<br>
5.	设置数据源：JeeSpring/JeeSpringCloud /src/main/resources/ application.yml
 ![输入图片说明](https://images.gitee.com/uploads/images/2018/0904/110113_f3497c78_132236.png "6.png")
6.	导入数据表并初始化数据：把JeeSpring/db/ jeespring_schema_V2.0.sql导入到数据库（还有扩展sql文件）。
注意建议复制到SQL编辑器里面执行：![输入图片说明](https://images.gitee.com/uploads/images/2018/1102/173134_557ee038_132236.png "屏幕截图.png")
7.	双击JeeSpring.ipr文件打开idea项目。
8.	在idea或eclipse项目中选择JeeSpringCloud/src/main/java/com/JeeSpringDriver文件右键运行。<br>
![输入图片说明](https://images.gitee.com/uploads/images/2018/1112/170713_09f4594f_132236.png "屏幕截图.png")<br>
9.      多模块版本使用idea要设置Working directory为$MODULE_DIR$重新运行<br>
![输入图片说明](https://images.gitee.com/uploads/images/2018/1112/151807_980e2e9c_132236.png "屏幕截图.png")<br>
10.	访问工程：http://127.0.0.1:8888  用户名：admin  密码：admin
