## **PowerShell** -- <font size=4>使用指定的输入参数执行PowerShell命令</font>
### **Common（公共）**
-  **ContinueOnError**：指定即使活动引发错误，是否继续执行其余的活动。仅支持布尔值（True，False）。默认值为False。<br>
如果该字段为空并引发错误，则项目的执行将停止。如果将该值设置为True，则无论有任何错误，项目都会继续执行。
### **Input（输入）**
-  **CommandText**：要执行的PowerShell命令。

-  **Input**：传递给用于执行命令的管道的编写器的PSObjects的集合。可以是另一个InvokePowerShell活动的输出。

-  **Parameters**：PowerShell命令参数的字典。
### **Misc（杂项）**
-  **IsScript**：指定命令文本是否为脚本。

-  **PowerShellVariables**：命名对象的字典，表示在命令的当前会话中使用的变量。PowerShell命令可以从IN和In/Out变量检索信息，并可以设置Out变量。

### **输出**
-  **Output**：命令执行返回的TypeArgument对象的集合。可用于通过管道传递多个InvokePowerShell活动。
### **杂项**
-  **DisplayName**：活动的显示名称。

-  **TypeArgument**：设置输出变量的类型。

