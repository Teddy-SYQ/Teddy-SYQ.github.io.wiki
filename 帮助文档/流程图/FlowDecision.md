##  **FlowDecision**--<font size=4>FlowDecision 节点是一个条件节点，它根据指定条件是否成立来将控制流分支到两个备分支之一。</font>
###  **杂项**

- **Condition**：确定流控制所采用的路径的条件。
- **DisplayName**：活动的显示名称。
- **FalseLabel**：Condition 不成立时流控制所采用的路径。
- **TrueLabel**：Condition 成立时流控制所采用的路径。
###  **FlowDecision节点**
当流可以分支到两条路径时可使用 FlowDecision。 一个 FlowDecision 节点具有一个 Condition，并且两个可能结果中的每一个都有一个关联的 FlowNode，这两个可能的结果为：True 和 False。 将对 Condition 进行计算，此计算值决定要在 FlowNode 中处理的下一个 Flowchart。
<table><tr><td bgcolor=#D3D3D3>注意：如果流需要的分支超过两个，请改用 FlowSwitch<\T>。</td></tr></table>

