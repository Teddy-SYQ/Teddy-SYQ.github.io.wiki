##  **Pick Branch**--<font size=4>Pick 活动内的可能执行路径。</font>
###  **杂项**

- **DisplayName**：活动的显示名称。

  ###  **两种添加PickBranch的方法**
1. 将PickBranch设计器从 "工具箱" 拖放到 工作流设计器 图面上的 " Pick " 活动设计器的某个分支中时，将创建一个 PickBranch。 新 PickBranch 对象可放置在 Pick 设计器内已包含在集合中的任何现有 PickBranch 元素的左侧或右侧。 使用鼠标将PickBranch设计器拖到 " pick " 设计器上时， Pick设计器会使用一个垂直的蓝灰条来指示在给定鼠标位置添加 PickBranch 的位置。
2. 右键单击 "选取活动设计器<font color=red>（但不在PickBranch设计器内）</font>" 以获取上下文菜单并选择 "创建分支" 以添加新的 PickBranch。 请注意，新 PickBranch 将添加到 " Pick设计器" 中现有 PickBranch 对象的右侧。
    可以通过单击其标头右侧的双插入符号，展开PickBranch设计器，以显示触发器和操作框或折叠。 通过将活动拖放到设计器的 "触发器" 和 "操作" 框中，编辑每个 PickBranch 的 Trigger 和 Action。
    可以通过将对象拖放到Pick设计器中的新位置来重新排序 Pick 对象 Branches 集合中的 PickBranch 对象。 Pick设计器使用垂直的蓝灰色区段来指示在给定鼠标位置添加 PickBranch 的位置。

  ###  **注解**
- **Trigger**为完成激活此 pick 分支的活动。每个 PickBranch 都包含一个可调用 Trigger 的 Action 操作。
- **Action**为在已触发执行此分支的情况下执行的活动。每个 PickBranch 都包含一个触发时将执行的 Action。

