# 一些说明

## 项目构建和地址

本项目使用持续集成进行自动化构建、打包和发布，最新发布的程序jar包和源码地址：

https://github.com/supercoderhawk/flight-reservation/releases/latest

#### 当前版本：v1.0.0.rc1

* 源码：https://codeload.github.com/supercoderhawk/flight-reservation/zip/v1.0.0.rc1

* jar包：https://github.com/supercoderhawk/flight-reservation/releases/download/v1.0.0.rc1/flight-reservation-1.0.0.jar

## 已知问题
~~1. 修改航班存在异常。~~

~~2. 退订航班有异常。~~

## TodoList
- [x] 主类中命令行交互函数进行拆分。
- [X] 增加单元测试。
- [ ] 增加自定义初始化数据功能。

## 目录结构

```
.
├── main    
│   ├── java
│   │   └── com
│   │       └── airline
│   │           ├── aspectj # 业务类的横切类
│   │           ├── bean    # 数据模型
│   │           ├── dao     # 基本数据操作类
│   │           ├── service # 业务类，实现所要求的业务逻辑
│   │           └── utils   # 工具类
│   └── resources           # 初始化数据和常量数据
└── test    # 测试代码目录
    ├── java
    │   └── com
    │       └── airline
    │           ├── service
    │           └── utils
    └── resources

```

* 主类是`com.airline.Reservation`，里面主要是和命令行交互的代码，通过调用`service`包中的函数完成操作。
* `com.airline.DataSource`是数据类，应用程序所有的数据均通过其存储，在程序生命周期中只有一个实例，在主类中初始化。
* 初始化数据在`resources/init.json`文件中。
* `resources/const.json`中是错误提示的字符串信息，该文件通过工具`jsonschema2pojo`转换为`Const`类和`Reply`，业务逻辑中使用到的`reply`对象就是`Reply`类的实例。
* `FlightAspect`类中有对创建和修改航班数据格式的注释说明。
* `OrderAspect`类中有对更新订单数据的说明。
* **阅读单元测试源码可以帮助了解程序业务逻辑**

## 依赖和启动
* 本项目使用`maven`进行依赖管理和自动化构建，主要使用了四个库：
    1. `Gson`：谷歌推出的json解析库，用于数据的序列化和反序列化。
    2. `Aspectjrt`：`Aspectj`的运行时库，用于支持面向切片的编程（AOP）。
    3. `common-lang`：`Apache`基金会维护的对Java官方标准库的增强库，用于对空字符串的判断和`jsonschema2pojo`插件的代码生成。
    4. `junit`：java单元测试库，只在测试时使用，不打包。

* 运行本程序的jre版本至少是1.8，推荐安装最新的jdk，[网址](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)。

### 运行

进入jar包所在的目录后，通过如下命令运行

```cmd
java -jar flight-reservation-1.0.0.jar
```

## 输入数据

存在两种输入数据的方式：

* 如果当前行存在提示，就直接输入数据，如提示输入用户名，则输入后回车，（登录，发布航班）。
* 当前行没有输入提示，即**输入提示在上一行**，按照如下格式输入，即 `参数名称1:参数值1,参数名称2:参数值2`，逗号和冒号均为英文字符，中文会出错，参数值尽量都用单引号`'`括起，如果参数值中存在冒号和逗号，必须使用单引号。**具体的参数名称和值类型查看bean包下对应pojo类的字段名称和类型。**

如添加航班时输入如下数据：

```cmd
flightID:NJ1009,flightSerial:AAA170529-NJ1009,startTime:'10:00:00',arrivalTime:'11:00:00',startCity:Nanjing,arrivalCity:Beijing,departureDate: 2017-05-29,price: 120,seatCapacity: 120
```

修改航班：

```cmd
flightSerial:1,price:100
```

### 默认账号

* 管理员：账号：root，密码：123456
* 用户：身份证：12345678，密码：123456

### 输入规则

1. 添加航班时，必须指定航班ID`flightID`，航班序列号`flightSerial`，起始时间`startTime`，到达时间`arrivalTime`，起飞城市`startCity`，到达城市`arrivalCity`，起飞日期`departureDate`，价格`price`和座位容量`seatCapacity`，如果没有指定到达日期`arrivalDate`，默认为和起飞日期相同，如果起飞和降落跨越零点，必须设置，否则验证不通过。
2. 时间格式：24小时制，时分秒均为2位数组，用英文冒号隔开，如`14:24:23`，日期格式：`2017-02-12`，年月日之间用间隔号连接。
3. 管理员只能更新密码

## 实现说明

### 账号密码

1. 密码通过加密后存储，加密算法为SHA-256，具体加密方法如下，其中password为明文密码，salt为注册时随机生成的字符串，称为密码盐：
    1. 管理员：`Encrypt(userName+Encrypt(password)+salt)`
    2. 用户：`Encrypt(IdentityID+Encrypt(password)+salt)`

### 航班
1. 创建和更新航班的要求在`FlightAspect`类的函数注释里。
2. 创建航班时，根据座位个数自动创建座位，存储于`freeSeats`字段中，默认格式是`1-N`的数字，通过重写`Util.addSeats`可以产生形如`1-A`、`2-B`格式的座位号。

### 订单
1. 每个乘客可以订购同一航班的多个座位。
2. 退订时先输入航班序列号，如果订购和多个座位，再输入订单号退订。
    
### 数据

正常退出后会在当前目录创建`data.json`的文件。
