## <u>Script API</u>

## <u>スクリプト API</u>

### <u>Overview</u>

### <u>概要</u>

Every function which the page can call is listed here : the functions of the application and the functions given by the plug-ins.

ページが呼び出せる関数を全てここに載せます。 アプリケーションの関数とプラグインが与える関数です。  

| Object<br>オブジェクト | Given by<br>与えるもの | Detail page<br>詳細ページ |
| :--------------------- | :--------------------- | :------------------------ |
| stage | the application window<br>アプリケーションのウィンドウ | [WebViewer](WebViewer) |
| ladders | the ladder window, the io registration and the cycle<br>ラダーのウィンドウ、 io の登録、 実行 | [Ladders](Ladders) |
| soem | the EtherCAT master<br>EtherCAT マスタ | [EtherCAT](EtherCAT) |
| serial | the serial port<br>シリアルポート | [Serial](Serial) |
| onlineArt | the serial protocol link<br>シリアルプロトコルのリンク | [OnlineArt](OnlineArt) |
| db | the database<br>データベース | [Db](Db) |
| file | the files<br>ファイル | [File](File) |
| ftp | the FTP server<br>FTP サーバ | [Ftp](Ftp) |
| jasper | the reports<br>印刷 | [Jasper](Jasper) |
| webcam | the camera<br>カメラ | [WebCam](WebCam) |
| dbg | the debug tools<br>デバッグ | [Dbg](Dbg) |
| capaiclient , capaiclient2 , capaiclient3 , capaiserver | the CAP-AI System<br>CAP-AI System | [CapAi](CapAi) |
| myplugin ... | a plug-in of your own : the name is the value of functionName()<br>自作のプラグイン。 名前は functionName() の値 | [Plug-ins](Plugins) |

### <u>Description</u>

### <u>説明</u>

- the functions are added to the window object after the page loading is succeeded : the page calls them directly, without import and without a prefix

- 関数はページの読み込み成功後に window オブジェクトへ追加されます。 ページは import も前置きもなしに直接呼び出せます  

- setup() of the page is called when the loading is succeeded, when the page defines it : every function is already available there

- ページが setup() を定義していれば、 読み込み成功時に呼び出されます。 その時点で全ての関数が使えます  

- the functions of a plug-in are loaded at startup, before the page script runs : a plug-in which is not in web/plugins leaves its name undefined, and calling it makes a javascript error

- プラグインの関数はページの読み込み前にアプリ起動時に読み込まれます。 web/plugins に無いプラグインの名前は未定義のままなので、 呼ぶと javascript のエラーになります  

### <u>Usage</u>

### <u>使い方</u>

Two rules are common to every function :

全ての関数に共通する 2 つの規則です。  

- a file path given to a function is used from the current directory, and it is taken from the directory of the application when the file is not in the current directory

- 関数に渡すファイルパスは現在のディレクトリ基準で、 そこにファイルが無い場合はアプリケーションのディレクトリから使われます  

- a name given for a notification is a javascript function name only : a name which carries an other script is refused

- 通知に渡す名前は javascript の関数名だけです。 他のスクリプトを含む名前は拒否されます  

```javascript
  // a notification name : the function name only

  serial.setNotifyDataAvailable('notifyDataAvailable');

  // this name would be refused

  serial.setNotifyDataAvailable('notifyDataAvailable()');
```

The functions which answer a value answer a Java value : a Boolean, an Integer, a Long, a Double, a String or an array of bytes.

値を答える関数は Java の値を答えます。 Boolean、 Integer、 Long、 Double、 String、 バイトの配列です。  

```javascript
  var owned = serial.isOwned();          // Boolean
  var count = soem.slavecount();         // Integer
  var value = ladders.getValue('count'); // Double
  var names = serial.getPortNames();     // String
  var bytes = soem.sdoRead(1, 0x8000, 0, 4); // bytes
```

### <u>Example</u>

### <u>使用例</u>

A page which uses the window, the ladder, the EtherCAT io and the log file together :

ウィンドウ、 ラダー、 EtherCAT の io、 ログファイルを一緒に使うページです。  

```html
<div>
  <button id="btnStart" type="button" onclick="start_click();">Start</button>
  <button id="btnStop" type="button" onclick="stop_click();">Stop</button>
  <label>run : <label id="lblRun"></label></label>
</div>

<script type="text/javascript">
  function start_click() {
    if (!soem.load('./decotofusoem.dll')) {
      dbg.error('the shared library can not be loaded');
      return;
    }
    soem.init(4096);
    soem.start('\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}', 1000000);

    ladders.registerSoemIn('IN0', 1, 0, 0x01);
    ladders.registerSoemOut('OUT0', 1, 0, 0x01);
    ladders.registerWeb();

    ladders.fileOpen('ladder/motor.json');
    ladders.connect();
    ladders.run();

    stage.setTitle('DecoTofu --- running');
    file.writer('./log/machine.txt', 'UTF-8');
  }
  function stop_click() {
    ladders.stop();
    ladders.unregisterSoem();
    ladders.unregisterWeb();
    stage.setTitle('DecoTofu --- stopped');
  }
  function setup() {
    dbg.info('page is ready');
    ladders.hide();
  }
</script>
```

### <u>Notes</u>

### <u>注記</u>

- the plug-in names are written exactly as functionName() gives them : onlineArt and capaiclient keep a capital letter inside the name

- プラグインの名前は functionName() が与える通りに書きます。 onlineArt と capaiclient は名前の内に大文字を保ちます  

- a function of a plug-in which is not installed is not defined : test it when a page runs on several installations

- インストールされていないプラグインの関数は未定義です。 ページが複数の導入先で動くならそれを調べてください  

- the notification functions are called on the JavaFX application thread : a long task must be left to an other thread, else the page and the ladder cycle wait for it

- 通知関数はJavaFXアプリケーションスレッド上で呼び出されます。そのため、時間のかかる処理は別のスレッドに任せる必要があります。そうしなければ、ページやラダーサイクルがその処理の完了を待たされてしまうことになります  

- the full list of the functions of the application is in the README of the repository : https://github.com/mizoguch-ken/DecoTofu

- アプリケーションの関数の一覧はリポジトリの README にあります : https://github.com/mizoguch-ken/DecoTofu
