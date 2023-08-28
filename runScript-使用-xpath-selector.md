## runScript 使用 xpath selector

```
document.evaluate(" //a[ contains(@src, 'someURL') ] ", document.body, null, 9, null). singleNodeValue.click();  
```

* 說明

第一個參數：XPath 查詢 "//span[text()='2022年上學期']"，它指定了要查找的元素，這裡是包含特定文字的 <span> 元素。

第二個參數：**document.body**，它是查詢的上下文範圍，表示從整個文檔的 < body > 元素開始進行查詢。

第三個參數：null，這是一個在命名空間解析中使用的物件，這裡沒有使用。

第四個參數：9，這個數字表示使用 **XPathResult.FIRST_ORDERED_NODE_TYPE**，意味著該方法將返回一個包含**符合條件的第一個節點的 XPathResult 對象**。

第五個參數：null，這個參數是一個回呼函數，用於自定義處理查詢結果，這裡沒有使用。

接著，使用 **.singleNodeValue 屬性獲取符合條件的第一個節點**，**並對該節點使用 .click() 方法**，從而觸發點擊操作。



* 可以使用 or 和 and 運算符，如下所示：

```
document.evaluate(" //*[ contains(@id, 'someID') or contains(@name, 'someName') ] "
```