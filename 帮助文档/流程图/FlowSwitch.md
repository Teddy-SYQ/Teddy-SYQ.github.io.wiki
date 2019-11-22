##  **Flow Swith**--<font size=4>一个条件节点，它在需要两个以上备选分支时根据匹配条件分支控制流。</font>
###  **杂项**

- **DisplayName**：活动的显示名称。 
- **Expression**：指定表达式，通过计算该表达式来确定在执行路径中可切换到哪个 Cases。

  ###  **FlowSwitch属性**
- **Case**：指定通过从 Expression 的可能计算结果到一组 FlowNode 对象的唯一映射。
- **Default**：指定当 Expression 的计算值与 Cases 对象中包含的值之一不匹配时的映射。
###  **图解**
Flow Switch活动根据表达式的值选择下一个节点; Flow Switch可以看作是流程图中程序Switch活动的等价物。通过从同一交换节点启动更多连接，它可以匹配超过12种情况。<br>
<img src="https://raw.githubusercontent.com/wiki/Teddy-SYQ/Teddy-SYQ.github.io/images/流程图/FlowSwitch1.png" width="60%" height="30%">

