## <u>File</u>

## <u>ファイル</u>

### <u>Overview</u>

### <u>概要</u>

The File plug-in reads and writes the files of the computer : a list, a directory, a text, a line by line reader and writer, and the file dialogs of the application.

File プラグインはコンピュータのファイルを読み書きします。 一覧、 ディレクトリ、 テキスト、 行単位のリーダーとライター、 アプリケーションのファイルダイアログです。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | File.jar |
| JS name<br>JS 名 | file |
| Repository<br>リポジトリ | [WebPlugins/File](https://github.com/mizoguch-ken/WebPlugins/tree/main/File) |

### <u>Description</u>

### <u>説明</u>

- the plug-in keeps a current directory : ls() lists it, cd() moves it, and a relative path is read from it

- プラグインは現在のディレクトリを保持します。 ls() はそれを一覧し、 cd() はそれを動かします。 相対パスはそこから読まれます  

- a path given to a function is read from the current directory of the application first, then from the directory of the application

- 関数に渡すパスはまずアプリケーションの現在のディレクトリから読まれ、 そこに無い場合はアプリケーションのディレクトリから使われます  

- readAsText() and writeAsText() carry a whole file, reader() and writer() carry one line at a time : they are for a big file

- readAsText() と writeAsText() はファイル全体を運みます。 reader() と writer() は 1 行ずつ運ぶので、 大きいファイル用です  

- openDialog() and saveDialog() show the file dialog of the application : they answer the chosen path

- openDialog() と saveDialog() はアプリケーションのファイルダイアログを表示します。 選んだパスを答えます  

### <u>Usage</u>

### <u>使い方</u>

Put File.jar in the web/plugins folder and restart the application.

File.jar を web/plugins フォルダへ入れてアプリケーションを再起動します。  

#### <u>Directory</u>

#### <u>ディレクトリ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| file.ls() | the list of the current directory<br>現在のディレクトリの一覧 |
| file.cd(String path) | change the current directory : the new one<br>現在のディレクトリを変えます。 新しいディレクトリ |
| file.mkdir(String path) | make a directory<br>ディレクトリを作ります |
| file.rm(String path) | remove a file or a directory : true when it is removed<br>ファイルやディレクトリを消します。 消せたなら true |
| file.mv(String src, String dst) | move or rename<br>移動・名前変更 |
| file.touch(String path, long time) | set the modified time<br>更新時刻を設定します |
| file.createNewFile(String path) | make an empty file : true when it is made<br>空のファイルを作ります。 作れたなら true |
| file.exists(String path) | answer whether the path exists<br>パスが存在するかを答えます |

#### <u>Information</u>

#### <u>情報</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| file.name(String path) | the name of the file<br>ファイルの名前 |
| file.path(String path) | the full path<br>完全なパス |
| file.type(String path) | the type : file or directory<br>種類 : ファイルかディレクトリ |
| file.size(String path) | the size in bytes<br>バイトでのサイズ |
| file.lastModifiedDate(String path) | the modified time<br>更新時刻 |
| file.getNewLineCharacter()<br>file.setNewLineCharacter(String c) | answer / set the character written at the end of a line by writerWriteLine()<br>writerWriteLine() が行の終わりへ書く文字を答え / 設定します |
| file.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

#### <u>Text</u>

#### <u>テキスト</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| file.readAsText(String path, String charset) | read a whole file as a text<br>ファイル全体をテキストとして読みます |
| file.writeAsText(String path, String text, String charset) | write a text into a file : true when it is written<br>テキストをファイルへ書きます。 書けたなら true |
| file.reader(String path, String charset) | open the file for reading line by line : true when it is opened<br>行単位で読むためにファイルを開きます。 開けたなら true |
| file.readerReadLine() | one line, null at the end of the file<br>1 行。 ファイルの終わりなら null |
| file.writer(String path, String charset) | open the file for writing line by line : true when it is opened<br>行単位で書くためにファイルを開きます。 開けたなら true |
| file.writerWriteLine(String text) | write one line : true when it is written<br>1 行書きます。 書けたなら true |

#### <u>Dialog</u>

#### <u>ダイアログ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| file.openDialog(String title, String description, String extensions) | ask a file to open : the chosen path<br>開くファイルを尋ねます。 選ばれたパス |
| file.saveDialog(String title, String description, String extensions) | ask a file to save : the chosen path<br>保存するファイルを尋ねます。 選ばれたパス |

### <u>Example</u>

### <u>使用例</u>

#### <u>Read and write a text file</u>

#### <u>テキストファイルの読み書き</u>

```javascript
  function load_click() {
    var text = file.readAsText('./data/config.txt', 'UTF-8');

    if (text == null) {
      dbg.error('can not read ./data/config.txt');
    } else {
      document.getElementById('txtConfig').value = text;
    }
  }
  function save_click() {
    file.writeAsText('./data/config.txt', document.getElementById('txtConfig').value, 'UTF-8');
  }
```

#### <u>Choose the file with a dialog</u>

#### <u>ファイルをダイアログで選ぶ</u>

```javascript
  var filePath = '';

  function open_click() {
    var path = file.openDialog('open the ladder', 'ladder file', '*.json');

    if (path) {
      filePath = path;
      ladders.fileOpen(filePath);
      document.getElementById('lblFile').textContent = file.name(filePath);
    }
  }
  function save_click() {
    // the ladder keeps the name it was opened with : fileSave() writes that name

    ladders.fileSave();
  }
  function saveAs_click() {
    var path = file.saveDialog('save the report', 'report file', '*.txt');

    if (path) {
      file.writeAsText(path, document.getElementById('txtReport').value, 'UTF-8');
    }
  }
```

#### <u>Read a big file line by line</u>

#### <u>大きいファイルを行単位で読む</u>

readerReadLine() answers null at the end of the file, so the loop stops there.

readerReadLine() はファイルの終わりなら null を答えるので、 ループはそこで止まります。  

```javascript
  function read_click() {
    var line;
    var count = 0;

    if (file.reader('./log/serial.txt', 'UTF-8')) {
      while ((line = file.readerReadLine()) != null) {
        count++;
      }
    }
    addMessage('lines : ' + count);
  }
```

#### <u>List a directory and make a log directory</u>

#### <u>ディレクトリの一覧とログディレクトリの作成</u>

```javascript
  function setup() {
    if (!file.exists('./log')) {
      file.mkdir('./log');
    }
    file.cd('./log');
    addMessage(file.ls());
    addMessage('last : ' + new Date(file.lastModifiedDate('serial.txt')).toString());
  }
```

### <u>Notes</u>

### <u>注記</u>

- the plug-in keeps its own current directory : cd() must be asked again after the page is loaded again, else a relative path is read from the previous place

- プラグインは自身の現在のディレクトリを保持します。 ページを再度読み込んだ後も cd() を依頼し直さないと、 相対パスは前の場所から読まれます  

- writerWriteLine() ends a line with the new line character of the plug-in : setNewLineCharacter('\r\n') writes a Windows file

- writerWriteLine() は行の終わりにプラグインの改行文字を書きます。 setNewLineCharacter('\r\n') で Windows のファイルになります  

- reader() and writer() hold the file : a file which is not read to its end can stay opened, so a later write on the same file can fail

- reader() と writer() はファイルを保持します。 最後まで読まないファイルは開いたまま残り、 同じファイルへの後日の書き込みが失敗することがあります  

- rm() removes without asking : check the path with exists() and type() before it is given

- rm() は尋ねずに消します。 パスを渡す前に exists() と type() で確認してください  

- the dialogs of openDialog() and saveDialog() belong to the application : they are shown over the window of the page

- openDialog() と saveDialog() のダイアログはアプリケーションのものです。 ページのウィンドウの上に表示されます  

