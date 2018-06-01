### Thymeleaf是什么?
Thymeleaf是⾯向Web和独⽴环境的现代服务器端Java模板引擎（模板引擎是为了使用户界面与业务数据（内容）分离而产生的，它可以生成特定格式的文档，用于网站的模板引擎就会生成一个标准的HTML文档）， 能够处理HTML， XML， JavaScript， CSS甚⾄纯⽂本。
它可以完全替代 JSP。**````**
Thymeleaf从设计之初就遵循Web标准——特别是HTML5标准 ， 如果需要， Thymeleaf允许您创建完全符合HTML5验证标准的模板。
***

### 特点：
1.Thymeleaf 在有网络和无网络的环境下皆可运行，即它可以让美工在浏览器查看页面的静态效果，也可以让程序员在服务器查看带数据的动态页面效果。这是由于它**支持 html 原型**，然后**在 html 标签里增加额外的属性来达到模板+数据的展示方式**。浏览器解释 html 时会忽略未定义的标签属性，所以 thymeleaf 的模板可以静态地运行；当有数据返回到页面时，Thymeleaf 标签会动态地替换掉静态内容，使页面动态显示。

2.Thymeleaf 开箱即用的特性。它提供标准和spring标准两种方言，可以直接套用模板实现JSTL、 OGNL表达式效果，避免每天套模板、该jstl、改标签的困扰。同时开发人员也可以扩展和创建自定义的方言。

3.Thymeleaf 提供spring标准方言和一个与 SpringMVC 完美集成的可选模块，可以快速的实现表单绑定、属性编辑器、国际化等功能。
## 标准表达式语法

### 1.变量表达式（$）
变量表达式即OGNL表达式或Spring EL表达式(在Spring术语中也叫model attributes)。如下所示： 
${session.user.name}

它们将以HTML标签的一个属性来表示：

<span th:text="${book.author.name}">  
<li th:each="book : ${books}">  

### 2.选择(星号)表达式（*）
选择表达式很像变量表达式，不过它们用一个预先选择的对象来代替上下文变量容器(map)来执行，如下： 
*{customer.name}

被指定的object由th:object属性定义：

    <div th:object="${book}">  
      ...  
      <span th:text="*{title}">...</span>  
      ...  
    </div>  
### 3.文字国际化表达式
文字国际化表达式允许我们从一个外部文件获取区域文字信息(.properties)，用Key索引Value，还可以提供一组参数(可选).

    #{main.title}  
    #{message.entrycreated(${entryId})}  

可以在模板文件中找到这样的表达式代码：

    <table>  
      ...  
      <th th:text="#{header.address.city}">...</th>  
      <th th:text="#{header.address.country}">...</th>  
      ...  
    </table>  
### 4.URL表达式
URL表达式指的是把一个有用的上下文或回话信息添加到URL，这个过程经常被叫做URL重写。 
@{/order/list} 
URL还可以设置参数： 
@{/order/details(id=${orderId})} 
相对路径： 
@{../documents/report}

让我们看这些表达式：

    <form th:action="@{/createOrder}">  
    <a href="main.html" th:href="@{/main}">
##表达式支持的语法
* 字面（Literals）
1. 文本文字（Text literals）: 'one text', 'Another one!',…
2. 数字文本（Number literals）: 0, 34, 3.0, 12.3,…
3. 布尔文本（Boolean literals）: true, false
4. 空（Null literal）: null
5. 文字标记（Literal tokens）: one, sometext, main,…
* 文本操作（Text operations）
1. 字符串连接(String concatenation): +
2. 文本替换（Literal substitutions）: |The name is ${name}|
* 算术运算（Arithmetic operations）
1. 二元运算符（Binary operators）: +, -, *, /, %
1. 减号（单目运算符）Minus sign (unary operator): -
* 布尔操作（Boolean operations）
1. 二元运算符（Binary operators）:and, or
1. 布尔否定（一元运算符）Boolean negation (unary operator):!, not
* 比较和等价(Comparisons and equality)
1. 比较（Comparators）: >, <, >=, <= (gt, lt, ge, le)
1. 等值运算符（Equality operators）:==, != (eq, ne)
* 条件运算符（Conditional operators）
1. If-then: (if) ? (then)
1. If-then-else: (if) ? (then) : (else)
1. Default: (value) ?: (defaultvalue)

## 常用th标签
> 关键字	功能介绍	案例
> th:id	替换id	<input th:id="'xxx' + ${collect.id}"/>
> th:text	文本替换	<p th:text="${collect.description}">description</p>
> th:utext	支持html的文本替换	<p th:utext="${htmlcontent}">conten</p>
> th:object	替换对象	<div th:object="${session.user}">
> th:value	属性赋值	<input th:value="${user.name}" />
> th:with	变量赋值运算	<div th:with="isEven=${prodStat.count}%2==0"></div>
> th:style	设置样式	th:style="'display:' + @{(${sitrue} ? 'none' : 'inline-block')} + ''"
> th:onclick	点击事件	th:onclick="'getCollect()'"
> th:each	属性赋值	tr th:each="user,userStat:${users}">
> th:if	判断条件	<a th:if="${userId == collect.userId}" >
> th:unless	和th:if判断相反	<a th:href="@{/login}" th:unless=${session.user != null}>Login</a>
> th:href	链接地址	<a th:href="@{/login}" th:unless=${session.user != null}>Login</a> />
> th:switch	多路选择 配合th:case 使用	<div th:switch="${user.role}">
> th:case	th:switch的一个分支	<p th:case="'admin'">User is an administrator</p>
> th:fragment	布局标签，定义一个代码片段，方便其它地方引用	<div th:fragment="alert">
> th:include	布局标签，替换内容到引入的文件	<head th:include="layout :: htmlhead" th:with="title='xx'"></head> />
> th:replace	布局标签，替换整个标签到引入的文件	<div th:replace="fragments/header :: title"></div>
> th:selected	selected选择框 选中	th:selected="(${xxx.id} == ${configObj.dd})"
> th:src	图片类地址引入	<img class="img-responsive" alt="App Logo" th:src="@{/img/logo.png}" />
> th:inline	定义js脚本可以使用变量	<script type="text/javascript" th:inline="javascript">
> th:action	表单提交的地址	<form action="subscribe.html" th:action="@{/subscribe}">
> th:remove	删除某个属性	<tr th:remove="all"> 1.all:删除包含标签和所有的孩子。
> th:attr	设置标签属性，多个属性可以用逗号分隔	比如 th:attr="src=@{/image/aa.jpg},title=#{logo}"，此标签不太优雅，一般用的比较少。