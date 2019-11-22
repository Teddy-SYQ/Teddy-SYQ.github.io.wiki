##  **Cancellation Scope**--<font size=4>指定要执行的活动以及该活动的取消逻辑。</font>

CancellationScope由Body与CancellationHandler两部分组成，Body为正常执行路径，如果取消执行会调用CancellationHandler。示意图如下：<br>
<img src="https://raw.githubusercontent.com/wiki/Teddy-SYQ/Teddy-SYQ.github.io/images/控制/CancellationScope1.png" width="60%" height="40%">

它的属性有：<br>

 - **DisplayName**：活动名称，默认值为CancellationScope，可自定义。
 - **Body**：指定为其提供取消逻辑的活动。若要添加 Body 活动，请将活动从 "工具箱" 拖放到 "CancellationScope "的 "Body" 框中，其中包含提示文本 "在此处放置活动"。
 - **CancellationHandler**：指定在取消事件中执行的活动。若要添加 CancellationHandler 活动，请将活动从 "工具箱" 拖放到“CancellationScope”上的“CancellationHandler”框中，其中包含提示文本 "在此处放置活动"。
