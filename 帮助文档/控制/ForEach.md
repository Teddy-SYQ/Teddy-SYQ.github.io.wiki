## **For Each**--<font size=4>对于指定 ForEach<T> 集合中的每一项，Body 活动执行包含在它的 Values 中的活动。</font>

###  **杂项**

- **DisplayName**：活动的显示名称。
- **TypeArgument**：一个下拉列表，使您可以选择要与活动一起使用的变量类型。
- **Values**：要迭代其值的变量。<font color=red>该字段仅支持IEnumerable变量。</font>

###  **图片注解**
<img src="https://raw.githubusercontent.com/wiki/Teddy-SYQ/Teddy-SYQ.github.io/images/控制/ForEach1.png" width="60%" height="30%">

- **item**为集合中元素名称，也可自定义。
- **Body**为循环体，当item满足values中的VB表达式时，执行循环体。若要添加 Body 活动，请将活动从 "工具箱" 拖放到 " ForEach " 活动设计器上的 "正文" 框中，其中包含提示文本 "在此处放置活动"。

