### 錯誤提示
* `compile2GetErrorMsg(String fileName_)`

```
回傳List<Diagnostic>型態，存放編譯錯誤資訊。
```

* `setErrorTip(CodeArea ca, int lineNumber, String errorMsg)`

```
設定提示，無回傳值，

ca - 滑鼠動作所執行區域
lineNumber - 錯誤訊息行號
errorMsg -錯誤訊息
```

* `setErrorTip(CodeArea ca, List<Diagnostic> errors)`

```
設定提示，無回傳值，

ca - 滑鼠動作所執行區域
errors - 利用JavaCompiler、DiagnosticsCollector所取得的錯誤訊息，
         亦為compile2GetErrorMsg(String fileName_)所取得的值
```