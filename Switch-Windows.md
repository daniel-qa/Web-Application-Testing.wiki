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
