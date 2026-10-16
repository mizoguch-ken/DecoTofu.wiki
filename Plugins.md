## <u>Plug-ins</u>

## <u>プラグイン</u>

### <u>Overview</u>

### <u>概要</u>

A plug-in adds functions to the page of the WebViewer : the public methods of the plug-in become javascript functions of the page.

プラグインは WebViewer のページへ関数を追加します。 プラグインの public メソッドはページの javascript 関数になります。  

### <u>Description</u>

### <u>説明</u>

- a plug-in is the jar in the web/plugins directory whose Main-Class implements WebViewerPlugin

- プラグインは web/plugins ディレクトリに置く、 Main-Class が WebViewerPlugin を実装する jar です  

- the value of functionName() is set as a member of the window object, so it is the name of the JS functions

- functionName() の値が window オブジェクトのメンバーとして設定され、 JS 関数の名前になります  

- the web/plugins directory is optional, the plug-ins are loaded when it exists

- web/plugins ディレクトリは任意で、 存在するときプラグインが読み込まれます  

- the plug-in jar keeps its module name without a version : Serial.jar, Db.jar, File.jar ...

- プラグインの jar ファイルはバージョンを含まないモジュール名です。 Serial.jar、 Db.jar、 File.jar などです  

- a plug-in is loaded at startup and closed when the application ends : the close() method of the plug-in is then called

- プラグインは起動時に読み込まれ、 アプリケーションの終了時に close() が呼ばれます  

- the page can ask the licenses of a plug-in : plug-in.licenses()

- ページはプラグインのライセンスを要求できます。 plug-in.licenses() です  

### <u>Plug-in list</u>

### <u>プラグインの一覧</u>

The plug-ins are built in the WebPlugins repository : https://github.com/mizoguch-ken/WebPlugins

プラグインは WebPlugins リポジトリで作成されます : https://github.com/mizoguch-ken/WebPlugins

| Jar<br>jar | JS name<br>JS 名 | Function<br>機能 | Page<br>ページ |
| :--------- | :--------------- | :--------------------------------------------------------- | :------------- |
| Serial.jar | serial | serial port control<br>シリアルポートの制御 | [Serial](Serial) |
| OnlineArt.jar | onlineArt | serial protocol for data exchange<br>データ交換のためのシリアルプロトコル | [OnlineArt](OnlineArt) |
| EtherCAT (built in) | soem | EtherCAT master (SOEM)<br>EtherCAT マスタ (SOEM) | [EtherCAT](EtherCAT) |
| Ladders (built in) | ladders | ladder logic<br>ラダーロジック | [Ladders](Ladders) |
| Db.jar | db | database connection and SQL<br>データベースへの接続と SQL の実行 | [Db](Db) |
| File.jar | file | file operation<br>ファイル操作 | [File](File) |
| Ftp.jar | ftp | FTP operation<br>FTP 操作 | [Ftp](Ftp) |
| Jasper.jar | jasper | print, PDF, HTML and XML output by JasperReports<br>JasperReports による印刷・PDF・HTML・XML 出力 | [Jasper](Jasper) |
| WebCam.jar | webcam | camera control<br>カメラ制御 | [WebCam](WebCam) |
| Dbg.jar | dbg | debugging : console and inspector<br>デバッグ : コンソールとインスペクタ | [Dbg](Dbg) |
| CapAiClient.jar<br>CapAiClient2.jar<br>CapAiClient3.jar<br>CapAiServer.jar | capaiclient<br>capaiclient2<br>capaiclient3<br>capaiserver | communication with the CAP-AI System<br>CAP-AI System との通信 | [CapAi](CapAi) |

soem and ladders are parts of DecoTofu : they are not plug-in jars, they are always available.

soem と ladders は DecoTofu の一部です。 プラグインの jar ではなく、 常に使えます。  

### <u>Usage</u>

### <u>使い方</u>

1. Build the plug-in in the WebPlugins repository : `mvn -B package` , the deliverable is the shaded jar `target/Name.jar` whose name keeps no version

1. WebPlugins リポジトリでプラグインをビルドします。 `mvn -B package` 、 成果物は名前にバージョンを含まない shaded jar の `target/Name.jar` です  

2. Create a plugins folder inside the web folder and put the jar in it : web/plugins/Serial.jar

2. web フォルダ内の plugins フォルダを作成し、 jar を入れます。 web/plugins/Serial.jar です  

3. Restart the application : the plug-in is loaded and its functions are added to the window object

3. アプリケーションを再起動します。 プラグインが読み込まれ、 その関数が window オブジェクトへ追加されます  

4. Call the functions from the page script with the name given by functionName() : `serial.open(...)`

4. ページのスクリプトから functionName() の名前で関数を呼び出します。 `serial.open(...)` です  

The web/plugins/lib folder is read by the plug-ins which need an extra jar : a JDBC driver for Db, orai18n.jar for the Oracle character set, jasperfonts.jar for the Jasper fonts.

web/plugins/lib フォルダは、 追加の jar を必要とするプラグインが読みます。 Db の JDBC ドライバ、 Oracle の文字セットの orai18n.jar、 Jasper のフォントの jasperfonts.jar などです。  

```
web
  index.html
  plugins
    Serial.jar
    Db.jar
    lib
      postgresql.jar
      orai18n.jar
```

### <u>Make your own plug-in</u>

### <u>自作プラグインの作成</u>

The Main-Class of the jar implements WebViewerPlugin : functionName() gives the javascript name, and every public method becomes a javascript function of the page.

jar の Main-Class が WebViewerPlugin を実装します。 functionName() が javascript の名前を与え、 public メソッドが全てページの javascript 関数になります。  

```java
public class MyPlugin implements WebViewerPlugin {

    private WebViewerPlugin webViewer_;

    @Override
    public void initialize(WebViewerPlugin webViewer) {
        webViewer_ = webViewer;
    }

    @Override
    public String functionName() {
        return "myplugin";
    }

    @Override
    public void state(Worker.State state) {
    }

    @Override
    public void close() {
    }

    @Override
    public Stage stage() {
        return webViewer_.stage();
    }

    @Override
    public List<Image> icons() {
        return webViewer_.icons();
    }

    @Override
    public WebEngine webEngine() {
        return webViewer_.webEngine();
    }

    @Override
    public Path webPath() {
        return webViewer_.webPath();
    }

    @Override
    public void writeStackTrace(String name, Throwable throwable) {
        webViewer_.writeStackTrace(name, throwable);
    }

    @Override
    public void write(String name, String msg, boolean err) {
        webViewer_.write(name, msg, err);
    }

    public String hello() {
        return "hello";
    }
}
```

| Member<br>メンバー | Meaning<br>意味 |
| :----------------- | :------------------------------------------------------------- |
| initialize(WebViewerPlugin) | called when the plug-in is loaded, it gives the WebViewer itself<br>プラグインの読み込み時に呼ばれ、 WebViewer 自身を与えます |
| functionName() | the name set as a member of the window object : "myplugin" -> myplugin.hello()<br>window オブジェクトのメンバーとして設定される名前 : "myplugin" -> myplugin.hello() |
| state(Worker.State) | the state of the JavaFX Service which holds the plug-in<br>プラグインを持つ JavaFX Service の状態 |
| close() | called when the application ends : free the resources here<br>アプリケーション終了時に呼ばれます。 資源を解放してください |
| stage() , icons() , webEngine() , webPath() | the window, its icons, the web engine and the web directory given by the WebViewer<br>ウィンドウ、 そのアイコン、 web エンジン、 WebViewer が与える web ディレクトリ |
| write(String , String , boolean)<br>writeStackTrace(String , Throwable) | write a message or a stack trace to the console output<br>メッセージやスタックトレースをコンソール出力へ書きます |

### <u>Example</u>

### <u>使用例</u>

Build the jar whose name is only the module name, put it in web/plugins, then call it from the page :

モジュール名だけの名前の jar を作成し、 web/plugins へ置き、 ページから呼び出します。  

```html
<div>
  <button id="btnHello" type="button" onclick="hello_click();">hello</button>
  <label>Message: <br><select id="selMessage" size="6" style="width:60%;"></select></label>
</div>

<script type="text/javascript">
  function hello_click() {
    var message = document.getElementById('selMessage');
    var opt = document.createElement('option');

    opt.text = myplugin.hello();
    message.add(opt, message.options[0]);
  }
  function setup() {
    // the plug-ins are already loaded when the page is ready
    // myplugin.licenses() shows the licenses when the plug-in provides it
  }
</script>
```

### <u>Notes</u>

### <u>注記</u>

- the jar name must keep only the module name without a version : Serial.jar, not Serial-2024.09.12.jar

- jar の名前はバージョンを含まないモジュール名だけにしてください。 Serial-2024.09.12.jar ではなく Serial.jar です  

- the shaded jar is the deliverable, the thin jar made beside it carries no dependency : copy the shaded one

- 成果物は shaded jar です。 隣にできる thin jar は依存を含まない中間成果物なので、 shaded の方をコピーしてください  

- webviewer-plugin-api, webviewer-plugin-kit and capai-common are libraries : they are not shaded and must not be put in the web/plugins folder

- webviewer-plugin-api、 webviewer-plugin-kit、 capai-common はライブラリです。 shade せず、 web/plugins フォルダへ置かないでください  

- a plug-in which shows a window keeps that window by webviewer-plugin-kit, and its license text is the file licenses.txt of the package of the plug-in

- ウィンドウを表示するプラグインは、 そのウィンドウを webviewer-plugin-kit が保持します。 ライセンス文はプラグインのパッケージのファイル licenses.txt です  

- the plug-in runs on the JavaFX application thread : a long task must be asked to another thread, and the notification functions are called on the JavaFX thread

- プラグインは JavaFX のアプリケーションスレッドで動きます。 時間の掛かる処理は別のスレッドへ依頼し、 通知の関数は JavaFX のスレッドで呼ばれます  

