# 單擊隱藏元素的示例
```
cy.get('.hidden').click({ force: true })
```

當我們.type()在 Cypress 中執行時，我們像用戶一樣單擊元素。任何元素display: none都不能被用戶點擊，所以這個輸入應該會失敗。

但是，輸入能夠以其他方式聚焦（又名 - 對元素進行製表符）。

我們在版本 3.3.2 中修復了該行為，以便您現在可以調用.focus()以前不可點擊的元素以便在其中輸入，並且正確地不允許點擊輸入。

你可以試試測試代碼：

cy.get('.mapping-name-editor > input').focus().type('{selectall}ItemName{enter}');
話雖如此，{force: true}我相信該選項應該有效。


# 檢查隱藏元素的示例
```
cy.get('.checkbox').check({ force: true })
```