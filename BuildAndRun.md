## <u>Build and Run</u>

## <u>ビルドと起動</u>

### <u>Overview</u>

### <u>概要</u>

DecoTofu is "tools for action" : a JavaFX application whose user interface is an HTML page shown by a WebViewer.

DecoTofu は「行動するためのツール」です。 JavaFX のアプリケーションで、 ユーザーインターフェースは WebViewer が表示する HTML ページです。  

| Feature<br>機能 | Description<br>説明 |
| :-------------- | :------------------------------------------------------------------ |
| WebViewer | Display and control by a WebViewer<br>WebViewer による表示とコントロール |
| Plug-in | Plug-in function added to the WebViewer<br>WebViewer へのプラグイン機能 |
| Ladders | Unique ladder logic edited and run in the application<br>アプリケーションで編集・実行する独特なラダーロジック |
| EtherCAT | EtherCAT master (SOEM) by a native shared library<br>ネイティブ共有ライブラリによる EtherCAT マスタ (SOEM) |

The application itself, its requirement, its build and its script API are described in the README of the repository : https://github.com/mizoguch-ken/DecoTofu

アプリケーション自体、要件、ビルド、スクリプト API はリポジトリの README にあります : https://github.com/mizoguch-ken/DecoTofu

### <u>Requirement</u>

### <u>要件</u>

| Item<br>項目 | Requirement<br>要件 |
| :----------- | :------------------------------------------------------------------ |
| JDK | Java 17 or later JDK which includes JavaFX (javafx.web, javafx.fxml, javafx.swing, javafx.controls)<br>JavaFX(javafx.web, javafx.fxml, javafx.swing, javafx.controls) を含む Java 17 以上の JDK |
| Build tool | Maven 3 or later<br>Maven 3 以上 |
| SOEM shared library | CMake 2.8.0 or later, Visual Studio (Windows) and Npcap installed in WinPcap API-compatible Mode<br>CMake 2.8.0 以上、 Visual Studio (Windows)、 WinPcap API 互換モードでの Npcap のインストール |

JavaFX is required by module-info.java, but it is not declared as a dependency, so it must be provided by the JDK.

JavaFX は module-info.java で必要とされますが依存として宣言されていないため、 JDK 側で提供される必要があります。  

### <u>Build</u>

### <u>ビルド</u>

```
mvn package
```

The executable jar with the dependencies is created as target/DecoTofu.jar .

依存ライブラリを含む実行可能 jar が target/DecoTofu.jar として作成されます。  

```
mvn test
```

The unit tests are run on the classpath.

ユニットテストはクラスパス上で実行されます。  

The dependencies declared in pom.xml :

pom.xml に宣言されている依存 :  

```
<dependency>
  <groupId>io.github.java-diff-utils</groupId>
  <artifactId>java-diff-utils</artifactId>
  <version>4.17</version>
</dependency>
<dependency>
  <groupId>com.google.code.gson</groupId>
  <artifactId>gson</artifactId>
  <version>2.14.0</version>
</dependency>
<dependency>
  <groupId>com.github.jnr</groupId>
  <artifactId>jnr-ffi</artifactId>
  <version>2.3.3</version>
</dependency>
<dependency>
  <groupId>org.apache.pdfbox</groupId>
  <artifactId>pdfbox</artifactId>
  <version>3.0.8</version>
</dependency>
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>5.14.4</version>
  <scope>test</scope>
</dependency>
```

### <u>Run</u>

### <u>起動</u>

```
java -jar target/DecoTofu.jar
```

- web/index.html is loaded at startup, and it is created from a template when it does not exist

- 起動時に web/index.html が読み込まれ、 存在しない場合はテンプレートから作成されます  

- the window title is the title of the loaded page

- ウィンドウのタイトルは読み込まれたページのタイトルです  

- properties.xml keeps the window settings : STAGE_MAXIMIZED, STAGE_WIDTH, STAGE_HEIGHT

- properties.xml にはウィンドウの設定 STAGE_MAXIMIZED, STAGE_WIDTH, STAGE_HEIGHT が保存されます  

- a damaged value of properties.xml is reported and its default value is used

- properties.xml の値が壊れている場合は報告され、 既定値が使われます  

- the directory of the application is the current directory when it holds properties.xml or web, else it is the directory of the jar or of its parents

- アプリケーションのディレクトリは properties.xml か web を置く現在のディレクトリで、 それらが無い場合は jar かその親のディレクトリです  

- if a log directory exists next to the jar, the console output is written to log/Console_yyyyMMddHHmmss.txt

- jar と同じ場所に log ディレクトリがある場合、 コンソール出力は log/Console_yyyyMMddHHmmss.txt に書き出されます  

- the released jar is available at https://github.com/mizoguch-ken/DecoTofu/releases

- リリースされた jar は https://github.com/mizoguch-ken/DecoTofu/releases からダウンロードできます  

### <u>Example</u>

### <u>使用例</u>

The smallest page : the window shows the page, and setup() is called when the page is ready.

最小のページです。 ウィンドウはページを表示し、 準備ができた時に setup() が呼び出されます。  

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>DecoTofu --- Hello ---</title>
</head>
<body>
<h1 id="title">Hello DecoTofu</h1>
<button id="btnVersion" type="button" onclick="showVersion_click();">Version</button>

<script type="text/javascript">
  function showVersion_click() {
    stage.showVersion();
  }
  function setup() {
    stage.setTitle('Hello DecoTofu');
    document.getElementById('title').textContent = 'page is ready';
  }
</script>
</body>
</html>
```

### <u>Project</u>

### <u>プロジェクト構成</u>

```
src/main/java/ken/mizoguch/decotofu  : application entry and native library loader
src/main/java/ken/mizoguch/webviewer : WebViewer and the plug-ins of the WebViewer
src/main/java/ken/mizoguch/ladders   : ladder editor and the ladder cycle
src/main/java/ken/mizoguch/soem      : SOEM(EtherCAT) binding by jnr-ffi
src/main/java/ken/mizoguch/console   : console output
src/main/java/module-info.java       : module definition
src/main/resources/fxml              : user interface definitions
src/main/resources/icons             : window icons
src/main/resources/font              : fonts used by the PDF export
src/main/resources/LICENSES          : licenses shown by stage.showLicenses()
src/test/java                        : unit tests
web                                  : the page and the plug-ins used by the WebViewer
web/index.html                       : the page loaded at startup
web/plugins                          : plug-in jar files loaded at startup
properties.xml                       : window settings
ladder/properties.xml                : ladder editor settings
```

### <u>Licenses</u>

### <u>ライセンス</u>

- the license of DecoTofu itself is not declared, so the copyright of the DecoTofu code is reserved by the author

- DecoTofu 自体のライセンスは未宣言で、 DecoTofu のコードの著作権は作者に留保されます  

- only the licenses of the third parties are listed in the README, the full texts are in src/main/resources/LICENSES which stage.showLicenses() displays

- README には第三者のライセンスのみを掲載しており、 全文は stage.showLicenses() が表示する src/main/resources/LICENSES にあります  

- the web directory contains the Ace editor (ace-builds 1.44.0), it is BSD-3-Clause and its text is web/LICENSE

- web ディレクトリには Ace エディタ (ace-builds 1.44.0) が含まれており、 BSD-3-Clause で、 その文は web/LICENSE です  

- JavaFX is not a part of this project, it is provided by the JDK and the terms of JavaFX itself apply (OpenJFX : GPL-2.0 with the Classpath Exception)

- JavaFX はこのプロジェクトの一部ではなく、 JDK が提供するもので、 JavaFX 自身の条件に従います (OpenJFX : Classpath Exception 付き GPL-2.0)  

- the SOEM shared library is not a part of this project either, it is not in the repository and it must be built by the user from the SOEM source

- SOEM 共有ライブラリもこのプロジェクトには含まれておらず、 ユーザーが SOEM のソースから作成する必要があります  

### <u>Notes</u>

### <u>注記</u>

- SOEM (Simple Open EtherCAT Master Library) is GPL-2.0 with a special exception, and the EtherCAT Master License of Beckhoff Automation GmbH is required for an EtherCAT network master

- SOEM (Simple Open EtherCAT Master Library) は special exception 付き GPL-2.0 で、 EtherCAT ネットワークマスタには Beckhoff Automation GmbH の EtherCAT Master License が必要です  

- the application keeps its settings in the properties.xml of its own directory : put properties.xml or web in the directory you want to work in before the first run

- アプリケーションは自ディレクトリの properties.xml に設定を保持します。 最初に起動する前に、 作業したいディレクトリへ properties.xml か web を置いてください  

- the log file is written only when the log directory already exists next to the jar : create it when a console log is needed

- ログファイルは jar の同じ場所に log ディレクトリがある時にだけ書き出されます。 コンソールログが必要ならそのディレクトリを作成してください  

