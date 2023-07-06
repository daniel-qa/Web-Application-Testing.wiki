### runScript 使用 css selector

* **querySelector**
```
Command: runScript
Target: return document.querySelector("<CSS 选择器>");
```

* ex : 使用 css 抓取並 click
```
return document.querySelector(".ivu-icon-plus").click();
```