## <u>WebViewer</u>

## <u>WebViewer</u>

### <u>Overview</u>

### <u>概要</u>

The WebViewer is the window of the application : it shows the HTML page and it gives the page the functions which control the window and the hardware.

WebViewer はアプリケーションのウィンドウです。 HTML ページを表示し、 ページへウィンドウやハードウェアを制御する関数。  

### <u>Description</u>

### <u>説明</u>

- the page web/index.html is the user interface of the application : every screen of DecoTofu is a page

- ページ web/index.html がアプリケーションのユーザーインターフェースです。 DecoTofu の全ての画面はページです  

- web/index.html is loaded at startup, and it is created from a template only when it does not exist : an edited page is never replaced

- web/index.html は起動時に読み込まれます。 このファイルは存在しない時にだけテンプレートから作成されるため、 編集したページが置き換えられることはありません  

- the window title is the title of the loaded page

- ウィンドウのタイトルは読み込まれたページのタイトルです  

- the plug-ins put in web/plugins add their functions to the window object of the page when the application starts

- web/plugins に置いたプラグインは、 アプリケーションの起動時に自身の関数をページ(window)のオブジェクトへ追加します  

- the functions of the application are added to the window object after the page loading is succeeded : stage , ladders , soem

- アプリケーションの関数はページの読み込み成功後に window オブジェクトへ追加されます : stage , ladders , soem  

- when the page loading is succeeded, setup() of the page is called if it is defined

- ページの読み込みが成功した時、 定義されていればページの setup() が呼び出されます  

- properties.xml keeps the window settings : STAGE_MAXIMIZED, STAGE_WIDTH, STAGE_HEIGHT

- properties.xml にはウィンドウの設定 STAGE_MAXIMIZED, STAGE_WIDTH, STAGE_HEIGHT が保存されます  

- if a log directory exists next to the jar, the console output is written to log/Console_yyyyMMddHHmmss.txt

- jar と同じ場所に log ディレクトリがある場合、 コンソール出力は log/Console_yyyyMMddHHmmss.txt に書き出されます  

### <u>Usage</u>

### <u>使い方</u>

1. Start the application : the page web/index.html is shown

1. アプリケーションを起動します。 ページ web/index.html が表示されます  

```
java -jar target/DecoTofu.jar
```

2. Edit web/index.html : the page is never replaced when it exists, so the page can be written freely

2. web/index.html を編集します。 存在する限りページは置き換えられないため、 自由に書いてください  

3. Write the page script : the functions of the application are called directly, without any import

3. ページのスクリプトを書きます。 アプリケーションの関数は import などなしに直接呼び出せます  

4. Release the page when it is ready : the window settings are kept in properties.xml at closing

4. ページが完成したら公開します。 ウィンドウの設定は終了時に properties.xml に保存されます  

Two rules are common to every function of the application :

アプリケーションの全ての関数に共通する 2 つの規則です。  

- a file path given to a function is used from the current directory, and it is taken from the directory of the application when the file is not in the current directory

- 関数に渡すファイルパスは現在のディレクトリ基準で、 そこにファイルが無い場合はアプリケーションのディレクトリから使われます  

- a name given for a notification is a javascript function name only : a name which carries an other script is refused

- 通知に渡す名前は javascript の関数名だけです。 他のスクリプトを含む名前は拒否されます  

### <u>Stage functions</u>

### <u>stage 関数</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| stage.showLicenses() | show the licenses of the third parties<br>第三者のライセンスを表示します |
| stage.showVersion() | show the version of the application<br>アプリケーションのバージョンを表示します |
| stage.isShowing()<br>stage.show()<br>stage.hide() | answer / show / hide the window<br>ウィンドウの表示の値 / 表示 / 非表示 にします |
| stage.isFocused()<br>stage.requestFocus() | answer / ask the focus of the window<br>ウィンドウのフォーカスの値 / 要求します |
| stage.getTitle()<br>stage.setTitle(String title) | answer / set the window title, which is the page title at loading<br>ウィンドウのタイトルの値 / 設定します。 読み込み時のタイトルはページのタイトルです |
| stage.getWidth()<br>stage.setWidth(double value) | answer / set the window width<br>ウィンドウの幅の値 / 設定します |
| stage.getMinWidth()<br>stage.setMinWidth(double value) | answer / set the minimum width<br>最小の幅の値 / 設定します |
| stage.getMaxWidth()<br>stage.setMaxWidth(double value) | answer / set the maximum width<br>最大の幅の値 / 設定します |
| stage.getHeight()<br>stage.setHeight(double value) | answer / set the window height<br>ウィンドウの高さの値 / 設定します |
| stage.getMinHeight()<br>stage.setMinHeight(double value) | answer / set the minimum height<br>最小の高さの値 / 設定します |
| stage.getMaxHeight()<br>stage.setMaxHeight(double value) | answer / set the maximum height<br>最大の高さの値 / 設定します |
| stage.getOpacity()<br>stage.setOpacity(double value) | answer / set the opacity between 0 and 1<br>不透明度 0 から 1 の値 / 設定します |
| stage.isAlwaysOnTop()<br>stage.setAlwaysOnTop(boolean state) | answer / set the window above the other windows<br>最前面かどうかの値 / 設定します |
| stage.isMaximized()<br>stage.setMaximized(boolean state) | answer / set the window maximized<br>最大化かどうかの値 / 設定します |
| stage.getX()<br>stage.setX(double value) | answer / set the window X position<br>ウィンドウの X 位置 / 設定します |
| stage.getY()<br>stage.setY(double value) | answer / set the window Y position<br>ウィンドウの Y 位置 / 設定します |
| stage.toBack()<br>stage.toFront() | send / bring the window behind or in front<br>ウィンドウを背面 / 前面へ動かします |

### <u>Example</u>

### <u>使用例</u>

The page keeps its own window size, and it opens the version and the licenses dialogs.

ページが自身のウィンドウサイズを保ち、 バージョンとライセンスのダイアログを開きます。  

```html
<div>
  <button id="btnVersion" type="button" onclick="showVersion_click();">Version</button>
  <button id="btnLicenses" type="button" onclick="showLicenses_click();">Licenses</button>
  <button id="btnTop" type="button" onclick="alwaysOnTop_click();">Always On Top</button>
</div>

<script type="text/javascript">
  function showVersion_click() {
    stage.showVersion();
  }
  function showLicenses_click() {
    stage.showLicenses();
  }
  function alwaysOnTop_click() {
    stage.setAlwaysOnTop(!stage.isAlwaysOnTop());
    document.getElementById('btnTop').textContent = stage.isAlwaysOnTop() ? 'On Top' : 'Normal';
  }
  function setup() {
    // the page is ready : the functions of the application are already in the window object

    if (stage.getWidth() < 640) {
      stage.setWidth(640);
    }
    stage.setTitle(stage.getTitle() + ' --- ready');
  }
</script>
```

The window can be moved and resized by a tool bar of the page :

ウィンドウはページのツールバーで動かしたり大きさを変えたりできます。  

```html
<div>
  <button id="btnLeft" type="button" onclick="stage.setX(stage.getX() - 40);">&lt;</button>
  <button id="btnRight" type="button" onclick="stage.setX(stage.getX() + 40);">&gt;</button>
  <button id="btnSmall" type="button" onclick="stage.setWidth(stage.getWidth() - 80);">-</button>
  <button id="btnBig" type="button" onclick="stage.setWidth(stage.getWidth() + 80);">+</button>
  <button id="btnMax" type="button" onclick="stage.setMaximized(!stage.isMaximized());">Maximize</button>
  <button id="btnHide" type="button" onclick="stage.hide();">Hide</button>
  <button id="btnShow" type="button" onclick="stage.show(); stage.requestFocus();">Show</button>
</div>
```

A page which hides the window must keep a way to show it again, as another instance of the application : keep the window shown and hide it only when a plug-in or a ladder can bring it back.

ウィンドウを隠すページは、 再度表示する方法を残してください。 表示を保ったまま、 戻せる時だけ隠すのが安全です。  

### <u>Notes</u>

### <u>注記</u>

- setup() is called only when the page loading is succeeded : a page with a javascript error may not be able to call it

- setup() はページの読み込みが成功した時にだけ呼び出されます。 javascript のエラーがあるページでは呼ばれないことがあります  

- the settings written by the window are read back at the next startup, so a page which sets its size every time in setup() loses the size chosen by the user

- ウィンドウが書き込む設定は次回起動時に読み戻されるため、 setup() で毎回サイズを設定するページはここで変更されます  

- stage.hide() hides the window but the application is still running : the page script keeps working

- stage.hide() はウィンドウを隠すだけでアプリケーションは動き続けます。 ページのスクリプトは動き続けます  

- a file path given to a function is read from the current directory first, so './web/index.html' and 'web/index.html' work when the current directory is the directory of the application

- 関数に渡すファイルパスはまず現在のディレクトリから読まれるため、 現在のディレクトリがアプリケーションのディレクトリなら './web/index.html' も 'web/index.html' も動きます  

