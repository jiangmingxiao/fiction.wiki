* ### css引入的3种方式
```js
内联式：<div style="color:red">  
嵌入式：<style>样式<style>
外部引入：<link href="xxx.css" rel="stylesheet" type="text/css"/>
```
优先级：内联式>嵌入式>外部式

* ### css注释
```js
/*注释*/
```
* ### css的四大特性
1. 继承性：css的某些样式具有继承性，父元素的样式作用于子元素
2. 特殊性：浏览器是根据权值来判断使用哪种css样式的，权值越高优先级越高<br/>
(标签的权值为1，类选择符的权值为10，ID选择符的权值最高为100)<br/>
(还有一个权值比较特殊--继承也有权值但很低，有的文献提出它只有0.1，所以可以理解为继承的权值最低。)
3. 层叠性：当拥有相同权重的时候，后面的样式会覆盖前面的样式应用。
4. 重要性：为默写样式设置最高权值，使用!imporant<br/>
p{color:red!important}<br/>
p{color:green;}<br/>
结果为red<br/>
当样式设置了最高权值的时候，层叠性将不再在该样式上起作用

* ### 选择器
1. **通用选择器** *{样式}
2. **标签选择器** E{样式}
3. **class选择器** .class名{样式}
4. **ID选择器** #ID名{样式}
5. **多元素的组合选择器**
    1. **多元素选择器** E,F{样式} 匹配所有的E,F元素<br/>
p,a{background:red;}p,a元素背景都为红色
    2. **后代元素选择器** E F{样式} 匹配所有属于E元素的后代F元素<br/>
p a{color:red;}p元素的后代a元素颜色为红色
    3. **子元素选择器** E>F{样式} 匹配所有的E元素的子一代F元素（第一层后代）<br/>
p>a{color:red;} a只能属于p的子一代，不能是其他
    4. **毗邻元素选择器** E+F{样式} 匹配紧随E元素之后的一个同级F元素
    5. **同级通用元素选择器** E~F{样式} 匹配E元素之后的所有同级F元素（中间允许有其他元素间隔）
6. **伪类及伪对象选择器**
    1. **:link** 设置未被访问前的状态
    2. **:hover** 设置鼠标悬停时的状态
    3. **:visited** 设置访问后的状态
    4. **:active** 设置点击时的状态
    5. **:after** 来和 content 属性一起使用，设置在对象后(依据对象树的逻辑结构)发生的内容。
```js
body:after {  
  content: "The End"; 
  display: block;  
  margin-top: 2em;  
  text-align: center;
 }  
body结束后页面会出现 The End的内容
```

    6. **:before** 用来和 content 属性一起使用，设置在对象前(依据对象树的逻辑结构)发生的内容。
    7. **:first** 设置页面容器第一页使用的样式。仅用于 @page 规则<br/>
@page :first { margin: 4cm }
    8. **:first-letter** 设置对象的第一个字符的样式
    9. ** :first-child** 设置E的第一个子对象元素<br/>
p:first-child{background-color:red;}第一个P标签背景为red.
   10. **:first-line** 设置第一行的样式
   11. **E:not(s)** 匹配所以不匹配选择符s的元素E
   12. **E:target** 对页面中的某个target元素指定样式，在用户单击了页面中的链接并且跳转到了target元素才会生效 匹配相关url指定的E元素
```js
<head>
  <style>
    :target{background-color:red};
  </style>
</head>
<body>
  <a href="#one">one</a>
  <a href="#two">two</a>
  <a id="one">A部分</a>
  <a id="two">B部分</a>
</body>
当单击one时A部分显示红色，当单击two时B部分显红色
```
7. **结构性伪类选择器** 
    1. **E:root** 匹配文档的根元素。在HTML中，根元素永远是HTML
    2. **E:empty** 匹配没有任何子元素（包括text节点）的元素E
    3. **E:last-child** 匹配父元素中最后一个E元素
    4. **E:nth-child(n)** 匹配父元素中的第n个子元素E
    5. **E:nth-last-child(n)** 匹配父元素中的倒数第n个结构子元素E
    6. **E:first-of-type** 匹配同级兄弟元素中的第一个E元素
    7. **E:only-child** 匹配属于父元素中唯一子元素的E
    8. **E:only-of-type** 匹配父元素下使用同种标签的唯一一个子元素(同种元素只存在一个)
    9. **E:nth-of-type(n)** 匹配同类型中第n个同级兄弟元素E
   10. **E:nth-last-of-type(n)** 匹配同类型中的倒数第n个同级兄弟元素E
8. **UI元素状态伪类**
    1. **E：enable** 匹配所有用户界面（form表单）中处于可用状态的元素E
    2. **E：disable** 匹配所有用户界面（form表单）中处于不可用状态的E元素
    3. **E：checked** 匹配所有用户界面（form表单）中处于选中状态的元素E
    4. **E::selection** 匹配E元素中被用户选中或处于高亮状态的部分
9. **子串匹配的属性选择器**
   1. **E[att^="val"]** 匹配具有att属性、且值以val开头的E元素
   2. **E[attr$="val"]** 匹配具有att属性、且值以val结尾的E元素
   3. **E[attr\*="val"]** 匹配具有att属性、且值中含有val的E元素
   4. **E[attr]** 匹配具有attr属性的所以E元素







