页面布局, 最早的时候我们使用的是`<jsp:include>`标签, 后来又使用自定义的`<layout:block>`和`<layout:override>`标签, 但对于复杂的页面来说, 总感觉存在这样的问题:

1. 很难一目了然的知道页面的整体布局

2. 代码耦合在一起, 对于不熟悉业务情况下代码的阅读和理解很难

3. 由于上述原因, 对于代码的修改的重构也不轻松. 

基于上述的问题, 我们想找到一款页面布局框架,能满足下面的要求:

1. 页面布局中心控制

2. 页面解耦, 对任何一个页面的修改不影响其他页面

3. 页面复用

Apache Tiles正满足我们的要求. 最初的时候, 其作为Struts的一个子模块, 后来渐渐独立出来发展, 现已可以和主流的Web框架完美结合,实现页面布局的控制. 

## 组合视图模型
对于页面布局, 业界目前有两种方式:
一种是类似于Apache Tiles的组合视图模型: Template-->Page

![composite-view-pattern](attachment/img/composite-view-pattern.png)

另一种是类似于Sitemesh的装饰视图模型: 对于一个已存在的页面,不停的外层给其进行装饰并渲染

![decorator-view-pattern](attachment/img/decorator-view-pattern.png)

## 在Web应用中配置Tiles
- maven依赖:
	```xml
	<groupId>org.apache.tiles</groupId>
	<artifactId>tiles-extras</artifactId>
	```

- 启动Tiles Engine(这个不建议使用)
 
如果想通过一行配置就启动Tile Engine,实现对配置文件的加载, 可以在web.xml配置
	```xml
	<listener>
	    <listener-class>org.apache.tiles.extras.complete.CompleteAutoloadTilesListener</listener-class>
	</listener>
	```

	此Listener会对`/WEB-INF/tiles*.xml`或对`classpath下/META-INF/tiles*.xml`文件进行匹配

	如果在web项目中使用, 需要配置`TilesDispatchServlet`

	```xml
	<servlet>
	    <servlet-name>Tiles Dispatch Servlet</servlet-name>
	    <servlet-class>org.apache.tiles.web.util.TilesDispatchServlet</servlet-class>
	</servlet>
	<servlet-mapping>
	    <servlet-name>Tiles Dispatch Servlet</servlet-name>
	    <url-pattern>*.tiles</url-pattern>
	</servlet-mapping>
	```

## 基本使用
### Tiles概念
#### 模板(Template)
模板是由各个页面组成的层, 一般是个基础jsp页面

#### 属性(Attribute)
属性是定义在模板中需要填充的内容.属性有三种类型:
- string: 字符串, 直接渲染
- template: 嵌套模板
- definition: 可重用的组合页面, 说明见下

#### 定义(Definition)
定义时渲染给用户的组合页面. 是模板(Template)的组成部分, 包含部分或全部的属性(Attribute)
如果所有的属性都被填充的话, 可以直接渲染给终端用户
如果不是所有的属性都被填充的话, 其被称为抽象定义, 用于继承
```xml
<definition name="myapp.homepage" template="/layouts/classic.jsp">
  <put-attribute name="header" value="/tiles/banner.jsp" />
  <put-attribute name="menu" value="/tiles/common_menu.jsp" />
  <put-attribute name="body" value="/tiles/home_body.jsp" />
  <put-attribute name="footer" value="/tiles/credits.jsp" />
</definition>
``` 

#### 视图准备器(View Preparer)
视图准备器用于定义渲染给用户之前的准备(类似拦截器). 比如菜单渲染之前的菜单数据结构准备

### 使用Tiles
1. 创建模板页面
	```jsp
	<%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles" %>
	<html>
	  <head>
	    <title><tiles:getAsString name="title"/></title>
	  </head>
	  <body>
	        <table>
	      <tr>
	        <td colspan="2">
	          <tiles:insertAttribute name="header" />
	        </td>
	      </tr>
	      <tr>
	        <td>
	          <tiles:insertAttribute name="menu" />
	        </td>
	        <td>
	          <tiles:insertAttribute name="body" />
	        </td>
	      </tr>
	      <tr>
	        <td colspan="2">
	          <tiles:insertAttribute name="footer" />
	        </td>
	      </tr>
	    </table>
	  </body>
	</html>
	```

2. 创建定义, 和模板页面中的attribute对应
	```xml
	<?xml version="1.0" encoding="ISO-8859-1" ?>
	<!DOCTYPE tiles-definitions PUBLIC
	       "-//Apache Software Foundation//DTD Tiles Configuration 3.0//EN"
	       "http://tiles.apache.org/dtds/tiles-config_3_0.dtd">
	<tiles-definitions>
	  <definition name="myapp.homepage" template="/layouts/classic.jsp">
	    <put-attribute name="title" value="Tiles tutorial homepage" />
	    <put-attribute name="header" value="/tiles/banner.jsp" />
	    <put-attribute name="menu" value="/tiles/common_menu.jsp" />
	    <put-attribute name="body" value="/tiles/home_body.jsp" />
	    <put-attribute name="footer" value="/tiles/credits.jsp" />
	  </definition>
	</tiles-definitions>
	```

3. 实际页面进行引入模板定义, 进行渲染
	```jsp
	<%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles" %>
	<tiles:insertDefinition name="myapp.homepage" />
	```

	也可以在response中使用Tiles container, 直接进行渲染
	```java
	TilesContainer container = TilesAccess.getContainer(
	        request.getSession().getServletContext());
	container.render("myapp.homepage", request, response);
	```

## 高级话题
### 嵌套定义(Nesting Definition)
嵌套定义分为两种:
- 有名嵌套定义
	```xml
	<definition name="myapp.homepage.body" template="/layouts/three_rows.jsp">
	  <put-attribute name="one" value="/tiles/headlines.jsp" />
	  <put-attribute name="two" value="/tiles/topics.jsp" />
	  <put-attribute name="one" value="/tiles/comments.jsp" />
	</definition>
	
	<definition name="myapp.homepage" template="/layouts/classic.jsp">
	  <put-attribute name="title" value="Tiles tutorial homepage" />
	  <put-attribute name="header" value="/tiles/banner.jsp" />
	  <put-attribute name="menu" value="/tiles/common_menu.jsp" />
	  <put-attribute name="body" value="myapp.homepage.body" />
	  <put-attribute name="footer" value="/tiles/credits.jsp" />
	</definition>
	```

- 无名嵌套定义
	```xml
	<definition name="myapp.homepage.body" template="/layouts/three_rows.jsp">
	  <put-attribute name="one" value="/tiles/headlines.jsp" />
	  <put-attribute name="two" value="/tiles/topics.jsp" />
	  <put-attribute name="one" value="/tiles/comments.jsp" />
	</definition>
	
	<definition name="myapp.homepage" template="/layouts/classic.jsp">
	  <put-attribute name="title" value="Tiles tutorial homepage" />
	  <put-attribute name="header" value="/tiles/banner.jsp" />
	  <put-attribute name="menu" value="/tiles/common_menu.jsp" />
	  <put-attribute name="body">
	    <definition template="/layouts/three_rows.jsp">
	      <put-attribute name="one" value="/tiles/headlines.jsp" />
	      <put-attribute name="two" value="/tiles/topics.jsp" />
	      <put-attribute name="one" value="/tiles/comments.jsp" />
	    </definition>
	  </put-attribute>
	  <put-attribute name="footer" value="/tiles/credits.jsp" />
	</definition>
	```	

### 层级属性
属性对于的页面如果包含其他属性, 可以将其他属性拿出来, 并设置`cascade=true`
```xml
<definition name="myapp.homepage" template="/layouts/classic.jsp">
  <put-attribute name="title" value="Tiles tutorial homepage" />
  <put-attribute name="header" value="/tiles/banner.jsp" />
  <put-attribute name="menu" value="/tiles/common_menu.jsp" />
  <put-attribute name="body" value="/layouts/three_rows.jsp" />
  <put-attribute name="footer" value="/tiles/credits.jsp" />

  <put-attribute name="one" value="/tiles/headlines.jsp" cascade="true" />
  <put-attribute name="two" value="/tiles/topics.jsp" cascade="true" />
  <put-attribute name="one" value="/tiles/comments.jsp" cascade="true" />
</definition>
```

### 定义继承(Extending Definition)
定义可以被继承和覆盖.类似于Java中的继承和覆盖的含义
```xml
<definition name="myapp.page.common" template="/layouts/classic.jsp">
  <put-attribute name="header" value="/tiles/banner.jsp" />
  <put-attribute name="menu" value="/tiles/common_menu.jsp" />
  <put-attribute name="footer" value="/tiles/credits.jsp" />
</definition>

<!-- 继承 -->
<definition name="myapp.homepage" extends="myapp.page.common">
  <put-attribute name="title" value="Tiles tutorial homepage" />
  <put-attribute name="body" value="myapp.homepage.body" />
</definition>

<!-- 覆盖 -->
<definition name="myapp.homepage.customer" extends="myapp.homepage">
  <put-attribute name="menu" value="/tiles/common_menu_for_customers.jsp" />
</definition>
```

### 属性列表
属性在定义中可以被放在集合中
```xml
<definition name="myapp.homepage.body" template="/layouts/variable_rows.jsp">
  <put-list-attribute name="items">
    <add-attribute value="/tiles/banner.jsp" />
    <add-attribute value="/tiles/common_menu.jsp" />
    <add-attribute value="/tiles/credits.jsp" />
  </put-list-attribute>
</definition>
```

这样在jsp页面中可以通过`<c:forEach>`标签迭代
```jsp
<%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles" %>
<%@ taglib uri="http://tiles.apache.org/tags-tiles-extras" prefix="tilesx" %>
<%@ taglib uri="http://java.sun.com/jstl/core_rt" prefix="c" %>
<tilesx:useAttribute id="list" name="items" classname="java.util.List" />
<c:forEach var="item" items="${list}">
  <tiles:insertAttribute value="${item}" flush="true" />
  <br/>
</c:forEach>
```

另外, 属性集合也可以继承(设置`inherit="true"`)
```xml
<definition name="myapp.homepage.body" template="/layouts/variable_rows.jsp">
  <put-list-attribute name="items">
    <add-attribute value="/tiles/banner.jsp" />
    <add-attribute value="/tiles/common_menu.jsp" />
    <add-attribute value="/tiles/credits.jsp" />
  </put-list-attribute>
</definition>

<definition name="myapp.homepage.body.extended" extends="myapp.homepage.body">
  <put-list-attribute name="items" inherit="true">
    <add-attribute value="/tiles/greetings.jsp" />
  </put-list-attribute>
</definition>
```

### View Praparer的使用
1. 创建一个View Preparer
	```java
	package my.package;
	
	import org.apache.tiles.preparer.PreparerException;
	import org.apache.tiles.preparer.ViewPreparer;
	import org.apache.tiles.request.Request;
	import org.apache.tiles.AttributeContext;
	import org.apache.tiles.Attribute;
	
	public class TestViewPreparer implements ViewPreparer {
	
	    public void execute(Request tilesRequest, AttributeContext attributeContext)
	    throws PreparerException {
	        attributeContext.putAttribute(
	            "body",
	            new Attribute("This is the value added by the ViewPreparer"));
	    }
	}
	```

2. 将View Preparer和Definition关联
	```xml
	<definition name="preparer.definition" preparer="org.apache.tiles.test.preparer.TestViewPreparer">
	  <put-attribute name="foo" value="/bar/foo.jsp" />
	</definition>
	```

### 渲染工具类
#### TilesDispatchServlet
TilesDispatchServlet会拦截匹配`url-pattern`的Request, 并进行Tiles方式的渲染
```xml
<servlet>
    <servlet-name>Tiles Dispatch Servlet</servlet-name>
    <servlet-class>org.apache.tiles.web.util.TilesDispatchServlet</servlet-class>
</servlet>
...
<servlet-mapping>
    <servlet-name>Tiles Dispatch Servlet</servlet-name>
    <url-pattern>*.tiles</url-pattern>
</servlet-mapping>
```

#### TilesDecorationFilter
TilesDecorationFilter会对所有Request进行拦截,使用匹配的Definition或Attribute进行渲染
```xml
<filter>
    <filter-name>Tiles Decoration Filter</filter-name>
    <filter-class>org.apache.tiles.web.util.TilesDecorationFilter</filter-class>
    <init-param>
        <param-name>definition</param-name>
        <param-value>test.definition</param-value>
    </init-param>
    <init-param>
        <param-name>attribute-name</param-name>
        <param-value>body</param-value>
    </init-param>
</filter>
```


### 本地化(Localization)
Tiles对本地化支持非常的方便, 只需要对Tiles的配置文件进行`<configFile>_<language>_<country>`的方式配置即可
```java
tiles.xml
tiles_fr.xml
tiles_it.xml
```

另外, 本地化配置文件也支持继承

### 通配符支持(Wildcard)
Definition配置文件是支持通配符配置的. 其有两种匹配方式
- 通配符配置(默认): 在不使用CompleteAutoloadTilesContainerFactory情况下工作. 比如:
	```xml
	<definition name="bank/user" template="/layout.jsp">
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/user.jsp"/>
	</definition>
	
	<definition name="bank/account" template="/layout.jsp">
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/account.jsp"/>
	</definition>
	
	<definition name="bank/customer" template="/layout.jsp">
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/customer.jsp"/>
	</definition>
	```

	可配置为:
	```xml
	<definition name="bank/*" template="/layout.jsp">
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/{1}.jsp"/>
	</definition>
	```

	其他的例子比如:
	```xml
	<definition name="bank/*/*" template="/layout.jsp">
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/{1}-{2}.jsp"/>
	</definition>

	<definition name="test.definition*.message*" template="/layout{1}.jsp">
	    <put-attribute name="title"  value="This definition has a message: {2}."/>
	    <put-attribute name="header" value="/header.jsp"/>
	    <put-attribute name="body"   value="/body.jsp"/>
	</definition>
	```

- 使用前缀的方式: 前缀方式既可以支持通配符匹配, 也支持正则匹配.这种情况下要求使用CompleteAutoloadTilesContainerFactory. 比如对应Tiles和Spring结合, 要求设置TilesConfigurer的`completeAutoload=true`
```xml
<bean id="tilesConfigurer" class="org.springframework.web.servlet.view.tiles3.TilesConfigurer">
        <property name="completeAutoload" value="true"/>
</bean>
``` 

前缀方式也可以不配置前缀, 这样默认就是通配符匹配了

以下是一些例子:
```xml
<definition name="REGEXP:test\.definition(.*)\.message(.*)" template="/layout{1}.jsp">
    <put-attribute name="title"  value="This definition has a message: {2}."/>
    <put-attribute name="header" value="/header.jsp"/>
    <put-attribute name="body"   value="/body.jsp"/>
</definition>

<definition name="WILDCARD:test.definition*.message*" template="/layout{1}.jsp">
    <put-attribute name="title"  value="This definition has a message: {2}."/>
    <put-attribute name="header" value="/header.jsp"/>
    <put-attribute name="body"   value="/body.jsp"/>
</definition>

<definition name="WILDCARD:bank/*" template="/layout.jsp">
    <put-attribute name="header" value="/header.jsp"/>
    <put-attribute name="body"   value="/{1}.jsp"/>
</definition>
```

### EL表达式支持
默认情况下, Definition配置文件不支持EL,MVEL,OGNL等表达式语句. 但如果使用CompleteAutoloadTilesContainerFactory, 则可支持上述的表达式语句
```xml
  <!-- EL -->	
  <definition name="test.composite.el.definition" templateExpression="${layout}"
        preparer="org.apache.tiles.test.preparer.RequestSettingViewPreparer">
      <put-attribute name="title"  value="This is a configured composite definition."/>
      <put-attribute name="header" value="/header.jsp"/>
      <put-attribute name="body"   expression="${requestScope.body}"/>
  </definition>

  <!-- MVEL -->	
  <definition name="test.composite.mvel.definition" templateExpression="MVEL:layout"
        preparer="org.apache.tiles.test.preparer.RequestSettingViewPreparer">
      <put-attribute name="title"  value="This is a configured composite definition."/>
      <put-attribute name="header" value="/header.jsp"/>
      <put-attribute name="body"   expression="MVEL:requestScope.body"/>
  </definition>

  <!-- ONGL -->	
  <definition name="test.composite.mvel.definition" templateExpression="OGNL:layout"
        preparer="org.apache.tiles.test.preparer.RequestSettingViewPreparer">
      <put-attribute name="title"  value="This is a configured composite definition."/>
      <put-attribute name="header" value="/header.jsp"/>
      <put-attribute name="body"   expression="OGNL:requestScope.body"/>
  </definition>
```

### 属性渲染
属性渲染可以自定义. 属性的类型可以是`string`,`definition`或`template`,以及自定义的类

属性的渲染流程分为指定type和没指定type两种情况:
- 没指定type(put-attribute标签没设置type)
	1. 如果value和definition名称匹配, 渲染definition
	2. 如果value以'/'开头, 渲染模板
	3. 否则, 选择字符串

- 指定type(put-attribute标签设置type): type可以为`string`,`definition`,`template`或是自定义的type, 以指定type进行渲染

可以自定义属性渲染器:
- 覆写`BasicTilesContainerFactory.registerAttributeRenderers()`创建一个自定义的属性渲染器
- 覆写`BasicTilesContainerFactory.createDefaultAttributeRenderer()`创建一个默认的自定义属性渲染器
- 覆写`BasicTilesContainerFactory. createRendererFactory()`创建一个自定义的属性渲染工厂

### 定义多个Tiles Container
Tiles Container 是Tiles框架提供给外部的一个门面(Facade)接口.默认的Tiles Container以`org.apache.tiles.CONTAINER`为key存放于ServletContext中,我们可以定义多个Tiles Container. 步骤如下:

1. 覆写`AbstractTilesInitializer.getContainerKey()`方法
	```java
	public class TestAlternateTilesListener extends AbstractTilesListener {
	
	    /** {@inheritDoc} */
	    @Override
	    protected TilesInitializer createTilesInitializer() {
	        return new TestAlternateTilesInitializer();
	    }
	
	    /**
	     * Test Tiles initializer for Tiles initialization of the alternate container.
	     */
	    private static class TestAlternateTilesInitializer extends AbstractTilesInitializer {
	
	        // Other customizations go here.
	
	        /** {@inheritDoc} */
	        @Override
	        protected String getContainerKey(
	                TilesApplicationContext applicationContext) {
	            return "myContainerKey";
	        }
	    }
	}
	```

2. 如果是Java代码, 可通过
	```java
	TilesAccess.setCurrentContainer(request, applicationContext, "myContainerKey");
	```

	来设置当前使用的Container

3. 如果是JSP, 可通过
	```jsp
	<tiles:setCurrentContainer containerKey="myContainerKey" />
	```

	来设置当前使用的Container

### 安全性
这部分应该不会使用到, 略


## 在Spring中使用Tiles
- 定义`TilesConfigurer`bean, 使其能使用Container
	```xml
	<bean id="tilesConfigurer" class="org.springframework.web.servlet.view.tiles2.TilesConfigurer">
	  <property name="definitions">
	    <list>
	      <value>/WEB-INF/defs/general.xml</value>
	      <value>/WEB-INF/defs/widgets.xml</value>
	      <value>/WEB-INF/defs/administrator.xml</value>
	      <value>/WEB-INF/defs/customer.xml</value>
	      <value>/WEB-INF/defs/templates.xml</value>
	    </list>
	  </property>

		<property name="preparerFactoryClass" value="org.springframework.web.servlet.view.tiles2.SpringBeanPreparerFactory"/>
	</bean>
	```

- 定义Tiles的ViewResolver, 有两种方式:
	1. 使用 UrlBasedViewResolver 
		```xml
		<bean id="viewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
		  <property name="viewClass" value="org.springframework.web.servlet.view.tiles2.TilesView"/>
		</bean>
		```

	2. 使用 ResourceBundleViewResolver (这个不常用, 主要是需要配置很多的view)
		```xml
		<bean id="viewResolver" class="org.springframework.web.servlet.view.ResourceBundleViewResolver">
		  <property name="basename" value="views"/>
		</bean>
		```

		views.properties配置
		```
		...
		welcomeView.(class)=org.springframework.web.servlet.view.tiles2.TilesView
		welcomeView.url=welcome (this is the name of a Tiles definition)
		
		vetsView.(class)=org.springframework.web.servlet.view.tiles2.TilesView
		vetsView.url=vetsView (again, this is the name of a Tiles definition)
		
		findOwnersForm.(class)=org.springframework.web.servlet.view.JstlView
		findOwnersForm.url=/WEB-INF/jsp/findOwners.jsp
		...
		```