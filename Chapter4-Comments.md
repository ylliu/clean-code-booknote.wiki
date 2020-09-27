Don't comment bad code-rewrite it.    
能不写注释就不写注释，用代码来表达意图。    
使用注释就是表明自己用代码表达自己意图的失败。    
对注释如此不看好的原因是因为他撒谎，代码经常大段大段被拷贝来拷贝去，中间又修改，有时注释都没跟着一起拷贝过去，因此注释要准确很难      
```java
MockRequest request;
private final String HTTP_DATE_REGEXP =
"[SMTWF][a-z]{2}\\,\\s[0-9]{2}\\s[JFMASOND][a-z]{2}\\s"+
"[0-9]{4}\\s[0-9]{2}\\:[0-9]{2}\\:[0-9]{2}\\sGMT";
private Response response;
private FitNesseContext context;
private FileResponder responder;
private Locale saveLocale;
// Example: "Tue, 02 Apr 2003 22:18:49 GMT"
```
这个示例中，HTTP_DATE_REGEXP和Example之间被插入了很多别的变量。   
只有代码能告诉你真相，注释可能在欺骗你，因此我们应该尽最大的努力将注释降低到最少，即使有时候难以避免    
### Comments Do Not Make Up for Bad Code
写注释的一个动机就是为了给坏代码提供解释，不要这么干，你应该花时间将烂代码里面的复杂性去除掉。    
### Explain Yourself in Code
```java
// Check to see if the employee is eligible for full benefits
if ((employee.flags & HOURLY_FLAG) &&
(employee.age > 65))
```
Or
```java
if (employee.isEligibleForFullBenefits())
```
只需要将注释变成函数名称即可
### Good Comments
最好是你找不到地方写注释，下面会介绍一些可以使用注释的地方
#### Legal Comments
有的时候公司要求填写版权和作者信息，所以就在每个文件的开始处加上声明   
```java
// Copyright (C) 2003,2004,2005 by Object Mentor, Inc. All rights reserved.
// Released under the terms of the GNU General Public License version 2 or later.
```
合理的做法是使用标准的许可
#### Informative Comments
有的时候提供一些基础的信息是很有用的，比如
```java
// Returns an instance of the Responder being tested.
protected abstract Responder responderInstance();
```
但是改成这样会更好
```java
responderBeingTested
```
还有下面这段代码
```java
// format matched kk:mm:ss EEE, MMM dd, yyyy
Pattern timeMatcher = Pattern.compile(
"\\d*:\\d*:\\d* \\w*, \\w* \\d*, \\d*");
```
看起来是很有必要的注释，但是更好的做法可能是把这个方法封装在一个时间转换的类里面，这样注释就不需要了
#### Explaination of Intent
有的时候通过注释表明函数实现和意图
```java
public int compareTo(Object o)
{
if(o instanceof WikiPagePath)
{
WikiPagePath p = (WikiPagePath) o;
String compressedName = StringUtil.join(names, "");
String compressedArgumentName = StringUtil.join(p.names, "");
return compressedName.compareTo(compressedArgumentName);
}
return 1; // we are greater because we are the right type.
}
```
优先返回自己的对象
#### Clarification
当你遇到一些标准库或者不能修改的代码时，写适当的注释表明参数的意思和返回值的含义，是很有帮助的
比如下面的例子
```java
public void testCompareTo() throws Exception
{
WikiPagePath a = PathParser.parse("PageA");
WikiPagePath ab = PathParser.parse("PageA.PageB");
WikiPagePath b = PathParser.parse("PageB");
WikiPagePath aa = PathParser.parse("PageA.PageA");
WikiPagePath bb = PathParser.parse("PageB.PageB");
WikiPagePath ba = PathParser.parse("PageB.PageA");
assertTrue(a.compareTo(a) == 0); // a == a
assertTrue(a.compareTo(b) != 0); // a != b
assertTrue(ab.compareTo(ab) == 0); // ab == ab
assertTrue(a.compareTo(b) == -1); // a < b
assertTrue(aa.compareTo(ab) == -1); // aa < ab
assertTrue(ba.compareTo(bb) == -1); // ba < bb
assertTrue(b.compareTo(a) == 1); // b > a
assertTrue(ab.compareTo(aa) == 1); // ab > aa
assertTrue(bb.compareTo(ba) == 1); // bb > ba
}
```
但是这有一个大风险，如果这个注释是错的话，所以在写注释之前，一定要认真思考是否有更好的方式
#### Warning of Consequences
有的时候为程序运行的后果添加必要的注释是必要的
```java
// Don't run unless you
// have some time to kill.
public void _testWithReallyBigFile()
{
writeLinesToFile(10000000);
response.setBody(testFile);
response.readyToSend(this);
String responseString = output.toString();
assertSubString("Content-Length: 1000000000", responseString);
assertTrue(bytesSent > 1000000000);
}
```
当然现在可以通过 @Ignore 属性来完成，再比如下面这个例子
```java
public static SimpleDateFormat makeStandardHttpDateFormat()
{
//SimpleDateFormat is not thread safe,
//so we need to create each instance independently.
SimpleDateFormat df = new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss z");
df.setTimeZone(TimeZone.getTimeZone("GMT"));
return df;
}
```
这样可以避免一些过于追求效率的程序员使用静态初始化的方式，这样的注释也是非常合理的。
#### TODO Comments
Todo可能是为了表明以后将要做的时期，但因为某些原因现在还不能做，但是不能把这个当成留着坏代码的理由
#### Amplification
有的时候注释是为了加强某句容易被忽略代码的重要性
```java
String listItemContent = match.group(3).trim();
// the trim is real important. It removes the starting
// spaces that could cause the item to be recognized
// as another list.
new ListItemWidget(this, listItemContent, this.level + 1);
return buildList(text.substring(match.end()));
```
#### Javadocs in Public APIs
如果你写的是公开的API接口，那么一定要注意写好docs,没有API文档说明，开发会很困难，但也同时要保持警惕，文档也和注释一样，可能欺骗你