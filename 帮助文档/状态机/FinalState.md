##  **Final State**--<font size=4>用于创建终止状态机实例的 State。</font>
###  **使用FinalState活动设计器**
&#160;&#160;&#160;&#160;<b>FinalState</b>设计器用于创建在状态机中预配置为终止状态的 State。 使用 FinalState 活动设计器创建的 State 的 IsFinal 属性设置为<b>true</b>，没有 Exit 活动并且没有来自它的转换。 若要使用<b>FinalState</b> 活动设计器将预配置为状态机中的终止状态 State 活动，请将 " FinalState " 活动设计器从 "<b>工具箱</b>" 的 "<b>状态机</b>" 部分拖放到工作流设计器。 FinalState 活动设计器可以放置到 StateMachine 上，以后可添加转换；或在删除 FinalState 活动设计器时可创建转换。
###**属性**

- **DisplayName**：活动的显示名称。
- **Entry**：指定在转换到此状态时发生的操作。 可以通过将某个活动从 "工具箱" 拖放到状态的 Entry 部分来设置此值。

