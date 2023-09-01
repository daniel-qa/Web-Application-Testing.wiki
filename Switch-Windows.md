### 切換到瀏覽器的原生分頁

```
Command: selectWindow
Target: win_ser_local
```
```
selectWindow | win_ser_1 (i.e: child Window)
selectWindow | win_ser_2 (i.e: second child Window and also for sub-child)
```
```
selectWindow | title ='title of the page'
```

**win_ser_local** 是一個特殊的目標，**它代表最後打開的瀏覽器窗口或分頁**。
使用 selectWindow 命令和 win_ser_local 目標，你可以**將焦點切換到最後打開的瀏覽器原生分頁**。

### Switch To Frame

要在 Katalon Recorder 中切换到 iframe（内嵌框架），你可以使用 selectFrame 命令。该命令允许你将操作的上下文切换到指定的 iframe 中。

以下是在 Katalon Recorder 中使用 selectFrame 命令的示例：

设置 "Command" 字段为 selectFrame。

设置 "Target" 字段为 iframe 的标识符。可以使用 iframe 的索引、name 属性或 id 属性作为标识符。

* 示例 1：使用索引切换到第一个 iframe

```
Command: selectFrame
Target: index=0
```

* 示例 2：使用 name 属性切换到具有 name 属性为 "my-iframe" 的 iframe

```
Command: selectFrame
Target: name=my-iframe
```

* 示例 3：使用 id 属性切换到具有 id 属性为 "iframe1" 的 iframe

```
Command: selectFrame
Target: id=iframe1
```

### Switch Windows [#](https://www.w3schools.com/jsref/obj_window.asp)
```
在 Katalon Recorder 中，要使用 selectWindow 命令来切换到不同的窗口或标签页。要查看当前窗口的值，你可以通过以下步骤进行操作：

打开 Katalon Recorder 插件，并录制或播放你的测试用例。

在录制或播放过程中，当你需要切换到另一个窗口或标签页时，暂停录制或播放。

在 Katalon Recorder 工具栏上，你会看到一个“Target”文本框，其中显示了当前被选中的窗口或标签页的标识符。这通常是一个窗口或标签的名称或标题。

复制或记下这个标识符，你可以在后续的测试步骤中使用它作为 selectWindow 命令的参数。
```

* 開新視窗
```
runScript | var newWindow = window.open("https://www.example.com");
```
* 在输入框中输入文本：
```
Command: runScript
Target: return document.getElementById("inputField").value = "Hello, World!";
```
* 点击元素：
```
Command: runScript
Target: return document.getElementById("button").click();
```
* 隐藏元素
``` 
Command: runScript
Target: var elements = document.getElementsByClassName("my-class"); for(var i=0; i<elements.length; i++) { elements[i].style.display = "none"; }
```
