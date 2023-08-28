## runScript 使用 xpath selector

```
document.evaluate(" //a[ contains(@src, 'someURL') ] ", document.body, null, 9, null). singleNodeValue.click();  
```

可以使用 or 和 and 運算符，如下所示：

```
document.evaluate(" //*[ contains(@id, 'someID') or contains(@name, 'someName') ] "
```