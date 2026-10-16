## <u>Ftp</u>

## <u>FTP</u>

### <u>Overview</u>

### <u>概要</u>

The Ftp plug-in operates an FTP server : the file list, the directories, the transfer of the files and the text of a remote file.

Ftp プラグインは FTP サーバを操作します。 ファイル一覧、 ディレクトリ、 ファイルの転送、 リモートのファイルのテキストです。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | Ftp.jar |
| JS name<br>JS 名 | ftp |
| Repository<br>リポジトリ | [WebPlugins/Ftp](https://github.com/mizoguch-ken/WebPlugins/tree/main/Ftp) |

### <u>Description</u>

### <u>説明</u>

- open() asks the control connection with the host, the user name and the password ; close of the failed connection is made before the exception is thrown, so a failure never leaves the plug-in connected

- open() はホスト、 ユーザー名、 パスワードで制御接続を依頼します。 失敗時は例外を投げる前に接続を閉じるため、 失敗後に接続状態が残りません  

- binary() and ascii() choose the transfer mode, passive() chooses the passive mode, charset() chooses the charset of the names and of the text

- binary() と ascii() が転送モードを選び、 passive() がパッシブモードを選び、 charset() が名前とテキストの文字セットを選びます  

- get() and put() transfer a file, readAsText() and writeAsText() carry the text of a remote file

- get() と put() はファイルを転送します。 readAsText() と writeAsText() はリモートのファイルのテキストを運みます  

### <u>Usage</u>

### <u>使い方</u>

Put Ftp.jar in the web/plugins folder and restart the application.

Ftp.jar を web/plugins フォルダへ入れてアプリケーションを再起動します。  

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| ftp.open(String host, String username, String password) | open the control connection : true when it is opened<br>制御接続を開きます。 開けたなら true |
| ftp.binary() | choose the binary transfer mode<br>バイナリ転送モードを選びます |
| ftp.ascii() | choose the text transfer mode<br>テキスト転送モードを選びます |
| ftp.passive() | choose the passive mode<br>パッシブモードを選びます |
| ftp.charset(String charset) | choose the charset of the names and of the text<br>名前とテキストの文字セットを選びます |
| ftp.ls() | the list of the current directory of the server<br>サーバの現在のディレクトリの一覧 |
| ftp.pwd() | the current directory of the server<br>サーバの現在のディレクトリ |
| ftp.cd(String path) | change the current directory of the server<br>サーバの現在のディレクトリを変えます |
| ftp.mkdir(String path) | make a directory on the server<br>サーバにディレクトリを作ります |
| ftp.delete(String path) | delete a file on the server<br>サーバのファイルを消します |
| ftp.rename(String from, String to) | rename a file of the server<br>サーバのファイルの名前を変えます |
| ftp.get(String from, String to) | download a file : the remote path and the local path<br>ファイルをダウンロードします。 リモートのパスとローカルのパス |
| ftp.put(String from, String to) | upload a file : the local path and the remote path<br>ファイルをアップロードします。 ローカルのパスとリモートのパス |
| ftp.readAsText(String path, String charset) | read a remote file as a text<br>リモートのファイルをテキストとして読みます |
| ftp.writeAsText(String path, String text, String charset) | write a text into a remote file<br>リモートのファイルへテキストを書きます |
| ftp.getNewLineCharacter()<br>ftp.setNewLineCharacter(String c) | answer / set the character written at the end of a line<br>行の終わりへ書く文字を答え / 設定します |
| ftp.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

### <u>Example</u>

### <u>使用例</u>

```html
<div>
  <button id="btnOpen" type="button" onclick="open_click();">Open</button>
  <button id="btnList" type="button" onclick="list_click();" disabled>List</button>
  <button id="btnGet" type="button" onclick="get_click();" disabled>Get</button>
  <label>Message: <br><select id="selMessage" size="8" style="width:100%;"></select></label>
</div>

<script type="text/javascript">
  function open_click() {
    try {
      if (ftp.open('ftp.example.com', 'user', 'pass')) {
        // the passive mode is the mode which passes the firewalls

        ftp.passive();
        ftp.binary();
        ftp.charset('UTF-8');
        addMessage('opened[' + ftp.pwd() + ']');
        document.getElementById('btnList').disabled = false;
        document.getElementById('btnGet').disabled = false;
      }
    } catch (ex) {
      addMessage(ex);
    }
  }
  function list_click() {
    addMessage(ftp.ls());
  }
  function get_click() {
    // the remote file is put in the local directory ./data

    if (ftp.get('log/serial.txt', './data/serial.txt')) {
      addMessage('got[' + ftp.pwd() + ']');
    } else {
      addMessage('get failed');
    }
  }
  function setup() {
    file.mkdir('./data');
  }
</script>
```

The text of a remote file is read without transferring it :

リモートのファイルのテキストは、 転送せずに読めます。  

```javascript
  function read_click() {
    var text = ftp.readAsText('conf/machine.cfg', 'UTF-8');

    if (text) {
      document.getElementById('txtConfig').value = text;
    }
  }
  function write_click() {
    ftp.ascii();
    ftp.writeAsText('conf/machine.cfg', document.getElementById('txtConfig').value, 'UTF-8');
  }
```

### <u>Notes</u>

### <u>注記</u>

- open() refuses a null or empty host and writes "Incorrect FTP argument"

- open() は host が null または空のとき拒否し、 "Incorrect FTP argument" を書きます  

- a failed connection is closed before the exception is thrown, so a failed open() never leaves the plug-in connected

- 接続に失敗した場合は例外を投げる前に接続を閉じるため、 失敗後に接続状態が残りません  

- the transfer mode must be chosen before the transfer : ascii() changes the line endings, binary() does not

- 転送の前に転送モードを選ぶ必要があります。 ascii() は行の終わりを変えますが、 binary() は変えません  

- the Ftp plug-in and the File plug-in can work together : get() writes a local path which File.jar can read afterwards

- Ftp プラグインと File プラグインは一緒に使えます。 get() が書いたローカルのパスは File.jar が後から読めます  

- the password is kept in the page script : an operator page should ask it at startup instead of writing it

- パスワードはページのスクリプトに保持されます。 操作者が使うページでは書き込まずに起動時に尋ねるべきです  
