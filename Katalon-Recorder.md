## Switch Windows [#](https://www.w3schools.com/jsref/obj_window.asp)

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


## 上傳檔案設定

* 解決問題的方法：
右鍵單擊 Chrome 瀏覽器中的綠色 Katalon 符號。這將打開一個菜單。選擇底部菜單項->管理擴展。
打開第三個滑塊->允許訪問文件 。

使用
type name=file1 C:\Mypathtothefile


![](https://github.com/daniel-qa/Web-Application-Testing/blob/master/Katalon%20Recorder/pic/Katalon%20Recorder%20%E4%B8%8A%E5%82%B3%E6%AA%94%E6%A1%88%E8%A8%AD%E5%AE%9A.png?raw=true)


