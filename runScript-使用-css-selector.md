### runScript 使用 css selector

* **querySelector**

```
Command: runScript
Target: return document.querySelector('your-css-selector');
Value: element
```


* ex : 使用 css 抓取並 click
```
return document.querySelector(".ivu-icon-plus").click();
```