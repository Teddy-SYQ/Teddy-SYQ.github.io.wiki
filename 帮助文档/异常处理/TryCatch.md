##  **Try Catch**--<font size=4>用于创建和配置 TryCatch 活动。包含要由工作流运行时在异常处理块中执行的活动。</font>
###  **杂项**

- **DisplayName**：活动的显示名称。
###  **图片注解**
<img src="https://raw.githubusercontent.com/wiki/Teddy-SYQ/Teddy-SYQ.github.io/images/异常处理/TryCatch1.png" width="60%" height="30%"><br>

- **Try**：在 TryCatch 执行时首先执行的活动。
- **Catches**：活动引发异常时要检查的捕获元素的集合。<font color=red>需要在 Catches 中至少添加一个活动或在 Finally 块中添加一个活动。</font>
- **Execption**：要引发的异常。
- **Finally**：执行完 Try 以及 Catches 集合中的任何必要活动时要执行的活动。<font color=red>需要在 Catches 中至少添加一个活动或在 Finally 块中添加一个活动。</font>

<table><tr><td bgcolor=#d3d3d3>注意：<font color=red>异常变量仅可用于同一捕获中的活动。</font>TryCatch设计器不支持编辑捕获。 如果要更改异常类型，则必须删除Catch并添加一个新的。 可以通过选择并删除捕获，或使用通过右键单击访问的上下文菜单上的 "删除" 菜单来删除捕获。</td></tr></table>

