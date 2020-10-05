1.我们应该设置一套规则用于管理代码的风格，一个小组应该设置唯一一套规则，以便于一些自动化工具可以帮助你应用这些规则
## The purpose of formatting
代码格式很重要，因为它关乎沟通，而沟通是一名专业开发人员的第一要义，而不是可工作的软件，代码的实现可以以后修改，但是格式一旦定了基调，以后就很难改了。
## Vertical Formatting
文件的行数应该不超过200行，最大不能超过500行，小的文件相比于大的文件更容易被人理解
### The Newspaper MetaPhor
我们的源代码应该像报纸一样，文件名称简洁但是具有解释性。越往下读越详细。
### Vertical Openness Between Concepts
在概念与概念之间用空行分开
```java
package fitnesse.wikitext.widgets;

import java.util.regex.*;

public class BoldWidget extends ParentWidget {
  public static final String REGEXP = "'''.+?'''";
  private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
  Pattern.MULTILINE + Pattern.DOTALL
);

public BoldWidget(ParentWidget parent, String text) throws Exception {
  super(parent);
  Matcher match = pattern.matcher(text);
  match.find();
  addChildWidgets(match.group(1));
}

public String render() throws Exception {
  StringBuffer html = new StringBuffer("<b>");
  html.append(childHtml()).append("</b>");
  return html.toString();
 }
}
```
如果把这些空格去掉，看起来就显得一团糟，因此垂直方向上的分割具有深远的影响
```java
package fitnesse.wikitext.widgets;
import java.util.regex.*;
public class BoldWidget extends ParentWidget {
  public static final String REGEXP = "'''.+?'''";
  private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
  Pattern.MULTILINE + Pattern.DOTALL
);
public BoldWidget(ParentWidget parent, String text) throws Exception {
  super(parent);
  Matcher match = pattern.matcher(text);
  match.find();
  addChildWidgets(match.group(1));
}
public String render() throws Exception {
  StringBuffer html = new StringBuffer("<b>");
  html.append(childHtml()).append("</b>");
  return html.toString();
 }
}
```
### Vertical Density
垂直方向上的空行分割了概念，垂直方向的Density表示紧相关，关联性很强的代码应该出现在一起，而不被其他注释或者空行等分开
```java
public class ReporterConfig {

/**
* The class name of the reporter listener
*/
private String m_className;

/**
* The properties of the reporter listener
*/
private List<Property> m_properties = new ArrayList<Property>();

public void addProperty(Property property) {
  m_properties.add(property);
}
```
对比下面的
```java
public class ReporterConfig {
  private String m_className;
  private List<Property> m_properties = new ArrayList<Property>();
  public void addProperty(Property property) {
  m_properties.add(property);
}
```
第二个一下子就能看出代码的意图（eye-full）有两个变量和一个方法，而第一个需要眼睛或者头动好几下才能达到相同的理解程序。    
### Vertical Distance
紧密相关的概念不应该被分割到不同的文件中，这样会导致别人在阅读代码的时候来来回回跳转，这会降低代码的可读性
#### Variable Declarations

