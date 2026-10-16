## <u>Jasper</u>

## <u>帳票</u>

### <u>Overview</u>

### <u>概要</u>

The Jasper plug-in uses the JasperReports Library to make a print, a PDF, an HTML or an XML output from a report template and the data of the page.

Jasper プラグインは JasperReports Library を使い、 帳票テンプレートとページのデータから印刷、 PDF、 HTML、 XML を作成します。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | Jasper.jar |
| JS name<br>JS 名 | jasper |
| Extra jar<br>追加の jar | jasperfonts.jar in web/plugins/lib, when a font is added<br>フォントを追加する場合 jasperfonts.jar を web/plugins/lib へ |
| Repository<br>リポジトリ | [WebPlugins/Jasper](https://github.com/mizoguch-ken/WebPlugins/tree/main/Jasper) |

### <u>Description</u>

### <u>説明</u>

- jrxml() reads a report design, jasper() reads a compiled report : one of them must be asked before the output

- jrxml() は帳票の設計を読み、 jasper() はコンパイル済みの帳票を読みます。 出力の前にどちらかを読みます  

- setParameters() gives the parameters of the report as a JSON text, setJsonData() and setCsvData() give the rows of the report

- setParameters() は帳票のパラメータを JSON のテキストで与え、 setJsonData() と setCsvData() は帳票の行を与えます  

- print(), pdf(), html() and xml() make the output with the template and the data which are set now

- print()、 pdf()、 html()、 xml() は現在設定されているテンプレートとデータで出力を作ります  

- the data is kept between two outputs : clearJsonData() and clearParameters() remove it

- データは 2 つの出力の間で保持されます。 clearJsonData() と clearParameters() がそれを消します  

### <u>Usage</u>

### <u>使い方</u>

Put Jasper.jar in the web/plugins folder ; when a font must be added, make a font file named jasperfonts.jar and put it in the web/plugins/lib folder.

Jasper.jar を web/plugins フォルダへ入れます。 フォントを追加する場合は jasperfonts.jar の名前でフォントファイルを作成し、 web/plugins/lib フォルダへ入れてください。  

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| jasper.jrxml(String path) | read a report design : .jrxml<br>帳票の設計 (.jrxml) を読みます |
| jasper.jasper(String path) | read a compiled report : .jasper<br>コンパイル済みの帳票 (.jasper) を読みます |
| jasper.clearParameters() | remove every parameter<br>全てのパラメータを消します |
| jasper.setParameters(String jsonElement) | set the parameters as a JSON text<br>パラメータを JSON のテキストで設定します |
| jasper.clearJsonData() | remove every row of the data<br>データの行を全て消します |
| jasper.setJsonData(String jsonElement) | set the rows as a JSON text<br>行を JSON のテキストで設定します |
| jasper.setCsvData(String csvElement) | set the rows as a CSV text<br>行を CSV のテキストで設定します |
| jasper.getPrintServices() | the list of the printers of the computer<br>コンピュータのプリンターの一覧 |
| jasper.print(String printerName) | print on the named printer<br>名前で指定したプリンターに印刷します |
| jasper.pdf(String path) | make a PDF file<br>PDF ファイルを作成します |
| jasper.html(String path) | make an HTML file<br>HTML ファイルを作成します |
| jasper.xml(String path) | make an XML file<br>XML ファイルを作成します |
| jasper.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

### <u>Example</u>

### <u>使用例</u>

The parameters and the rows are JSON texts : an array of objects whose names are the names written in the report design.

パラメータと行は JSON のテキストです。 帳票の設計に書いた名前をキーとするオブジェクトの配列です。  

```javascript
  function print_click() {
    jasper.jrxml('./report/machine.jrxml');

    jasper.clearParameters();
    jasper.setParameters(JSON.stringify([{MACHINE_NAME: 'line 1', REPORT_DATE: '2026-10-15'}]));

    jasper.clearJsonData();
    jasper.setJsonData(JSON.stringify([
      {ID: 1, NAME: 'motor A', STATE: 'run'},
      {ID: 2, NAME: 'motor B', STATE: 'stop'}
    ]));

    jasper.print('Microsoft Print to PDF');
  }
  function pdf_click() {
    jasper.pdf('./report/machine.pdf');
  }
  function printers_click() {
    addMessage(jasper.getPrintServices());
  }
```

The same data written as CSV :

同じデータを CSV で書く場合です。  

```javascript
  function csv_click() {
    jasper.jrxml('./report/machine.jrxml');
    jasper.setCsvData('ID,NAME,STATE\n1,motor A,run\n2,motor B,stop\n');
    jasper.html('./report/machine.html');
  }
```

A report used every day is compiled once : jasper() reads the .jasper file made by the designer, and the page becomes faster.

毎日使う帳票は一度コンパイルします。 ページは jrxml() の代わりに jasper() で .jasper ファイルを読むと速くなります。  

```javascript
  function setup() {
    jasper.jasper('./report/machine.jasper');
  }
  function print_click() {
    jasper.setJsonData(JSON.stringify([{ID: 1, NAME: 'motor A', STATE: 'run'}]));
    jasper.pdf('./report/machine.pdf');
  }
```

### <u>Notes</u>

### <u>注記</u>

- a font which is not in the library must be put in jasperfonts.jar inside the web/plugins/lib folder, else the report shows empty characters

- ライブラリに無いフォントは web/plugins/lib フォルダ内の jasperfonts.jar へ入れてください。 しないと帳票は空の文字を表示します  

- the JSON texts are made by JSON.stringify() : the names of the objects must be the names written in the report design

- JSON のテキストは JSON.stringify() で作ります。 オブジェクトの名前は帳票の設計に書いた名前と同じでなければなりません  

- the data and the parameters are kept until they are cleared : clearJsonData() must be asked when the next report shows other rows

- データとパラメータは消すまで保持されます。 次の帳票が他の行を表示するなら clearJsonData() を依頼してください  

- print() shows the print dialog of the JavaFX printer when the printer name is not one of getPrintServices() : read the list before the name is written in the page

- プリンター名が getPrintServices() の一覧に無い場合、 print() は JavaFX の印刷ダイアログを表示します。 一覧を読んでから名前をページに書いてください  
