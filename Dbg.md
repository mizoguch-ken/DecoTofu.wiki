## <u>Dbg</u>

## <u>デバッグ</u>

### <u>Overview</u>

### <u>概要</u>

The Dbg plug-in opens the inspector of the page and writes messages to the console.

Dbg プラグインはページのインスペクタを開き、 メッセージをコンソールへ書き込みます。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | Dbg.jar |
| JS name<br>JS 名 | dbg |
| Repository<br>リポジトリ | [WebPlugins/Dbg](https://github.com/mizoguch-ken/WebPlugins/tree/main/Dbg) |

### <u>Description</u>

### <u>説明</u>

- firebug() shows the inspector window of the WebViewer : it is the way to look at the page, its console, its network and its javascript errors

- firebug() は WebViewer のインスペクタのウィンドウを表示します。 ページ、 そのコンソール、 ネットワーク、 javascript のエラーを見る方法です  

- info(), log(), warn() and error() write a value to the console output of the application, which is the log file when it is asked

- info()、 log()、 warn()、 error() はアプリケーションのコンソール出力へ値を書きます。 要求していればそれはログファイルです  

- setConsoleOut() answers whether the console.log() of the page is written to the application console

- setConsoleOut() はページの console.log() をアプリケーションのコンソールへ書くかどうかを設定します  

### <u>Usage</u>

### <u>使い方</u>

Put Dbg.jar in the web/plugins folder and restart the application.

Dbg.jar を web/plugins フォルダへ入れてアプリケーションを再起動します。  

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| dbg.firebug() | show the inspector of the page : it throws IOException when it can not be shown<br>ページのインスペクタを表示します。 表示できないなら IOException を投げます |
| dbg.setConsoleOut(boolean state) | write the console.log() of the page to the application console<br>ページの console.log() をアプリケーションのコンソールへ書きます |
| dbg.info(String value) | write an information<br>情報を 書きます |
| dbg.log(String value) | write a log<br>ログを書きます |
| dbg.warn(String value) | write a warning<br>警告を書きます |
| dbg.error(String value) | write an error<br>エラーを書きます |
| dbg.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

### <u>Example</u>

### <u>使用例</u>

```html
<div>
  <button id="btnInspector" type="button" onclick="inspector_click();">Inspector</button>
  <button id="btnConsole" type="button" onclick="consoleOut_click();">Console Out</button>
</div>

<script type="text/javascript">
  function inspector_click() {
    try {
      dbg.firebug();
    } catch (ex) {
      dbg.error(ex);
    }
  }
  function consoleOut_click() {
    dbg.setConsoleOut(true);
  }
  function setup() {
    dbg.info('page is ready');
    dbg.log('user agent : ' + navigator.userAgent);
  }
  function connect_click() {
    try {
      serial.open('COM1', 9600, 8, 1, 'NONE');
    } catch (ex) {
      // the stack trace of a failure is written to the log file

      dbg.error('connection failed : ' + ex);
      throw ex;
    }
  }
</script>
```

The console output is written to log/Console_yyyyMMddHHmmss.txt when a log directory exists next to the jar : see [Build and Run](BuildAndRun).

jar の同じ場所に log ディレクトリがある場合、 コンソール出力は log/Console_yyyyMMddHHmmss.txt に書き出されます。 [Build and Run](BuildAndRun) を見てください。  

### <u>Notes</u>

### <u>注記</u>

- dbg.firebug() is the shortest way to find a javascript error of the page : an error in the page script stops setup() silently

- dbg.firebug() はページの javascript のエラーを見つける一番早い方法です。 ページのスクリプトのエラーは setup() を黙って止めます  

- the value given to info(), log(), warn() and error() is a text : write JSON.stringify(value) for an object

- info()、 log()、 warn()、 error() へ渡す値はテキストです。 オブジェクトなら JSON.stringify(value) を書いてください  

- dbg is the plug-in to keep in a test page, and to remove from a page used by an operator : the inspector window must not be opened by the operator

- dbg は試験のページに入れておくプラグインで、 操作者が使うページからは外してください。 インスクタのウィンドウは操作者が開かない方が安全です  
