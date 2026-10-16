## <u>Db</u>

## <u>データベース</u>

### <u>Overview</u>

### <u>概要</u>

The Db plug-in connects a database and executes SQL : the answer of a query is a JSON text.

Db プラグインはデータベースへ接続し、 SQL を実行します。 クエリの答えは JSON のテキストです。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | Db.jar |
| JS name<br>JS 名 | db |
| Extra jar<br>追加の jar | the JDBC driver in web/plugins/lib<br>JDBC ドライバを web/plugins/lib へ |
| Repository<br>リポジトリ | [WebPlugins/Db](https://github.com/mizoguch-ken/WebPlugins/tree/main/Db) |

### <u>Description</u>

### <u>説明</u>

- connect() loads the JDBC driver jar which is given by its path, then it opens the connection with the url, the user and the password

- connect() はパスで渡した JDBC ドライバの jar を読み込み、 url、 ユーザー、 パスワードで接続を開きます  

- query() answers the rows as a JSON text, so the page reads them with JSON.parse()

- query() は行を JSON のテキストとして答えます。 ページは JSON.parse() で読みます  

- update() answers the count of the changed rows : it is the function for INSERT, UPDATE and DELETE

- update() は変更された行の数を答えます。 INSERT、 UPDATE、 DELETE 用の関数です  

- close() gives the connection back : the connection is not kept between two pages

- close() は接続を返します。 接続はページをまたいで保持されません  

### <u>Usage</u>

### <u>使い方</u>

1. Put Db.jar in the web/plugins folder

1. Db.jar を web/plugins フォルダへ入れます  

2. Put the JDBC driver jar in the web/plugins/lib folder : postgresql.jar, ojdbc10.jar ...

2. JDBC ドライバの jar を web/plugins/lib フォルダへ入れます。 postgresql.jar、 ojdbc10.jar などです  

3. Call db.connect(libraryPath, url, user, pass) , then query() or update() , then close()

3. db.connect(libraryPath, url, user, pass) を呼び、 query() か update() を呼び、 close() を呼びます  

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| db.connect(String libraryPath, String url, String user, String pass) | load the driver and open the connection : true when it is connected<br>ドライバを読み込み接続を開きます。 接続できたなら true |
| db.query(String sql) | execute a select : the rows as a JSON text, null when it failed<br>select を実行します。 行は JSON のテキスト。 失敗なら null |
| db.update(String sql) | execute insert / update / delete : the count of the changed rows<br>insert / update / delete を実行します。 変更された行の数 |
| db.close() | close the connection<br>接続を閉じます |

### <u>Example</u>

### <u>使用例</u>

#### <u>PostgreSQL</u>

```javascript
  db.connect('./web/plugins/lib/postgresql.jar', 'jdbc:postgresql://localhost:5432/dbname', 'user', 'pass');
  var result = db.query('select id from tbl');

  db.close();
  if (result) {
    var data = JSON.parse(result);
    for (var i = 0; i < data.length; i++) {
      addMessage('id : ' + data[i].id);
    }
  }
```

#### <u>Oracle</u>

```javascript
  db.connect('./web/plugins/lib/ojdbc10.jar', 'jdbc:oracle:thin:@localhost:1521:sidname', 'user', 'pass');
  var result = db.query('select id from tbl');

  db.close();
  if (result) {
    var data = JSON.parse(result);
  }
```

#### <u>Write a row</u>

#### <u>行を書く</u>

The SQL text is written by the page, so the values must be escaped by the page before they are put inside the quotes.

SQL のテキストはページが書きます。 値を引用符の中へ入れる前に、 ページでエスケープしてください。  

```javascript
  function save_click() {
    var name = document.getElementById('txtName').value.replace(/'/g, "''");

    db.connect('./web/plugins/lib/postgresql.jar', 'jdbc:postgresql://localhost:5432/dbname', 'user', 'pass');
    addMessage('updated : ' + db.update("insert into tbl (name) values ('" + name + "')"));
    db.close();
  }
```

### <u>Notes</u>

### <u>注記</u>

- addMessage() written in the examples is the page function which shows a line in the message box of the page : it is not a function of the plug-in

- 例に書いた addMessage() はページのメッセージ欄へ行を表示するページの関数で、 プラグインの関数ではありません  

- if the error "Non supported character set (add orai18n.jar in your classpath)" comes with Oracle, put orai18n.jar in the web/plugins/lib folder

- Oracle で 「Non supported character set (add orai18n.jar in your classpath)」のエラーが出るなら、 orai18n.jar を web/plugins/lib フォルダへ入れてください  

- query() answers a JSON text : a null answer means a failure, so test it before JSON.parse()

- query() は JSON のテキストを答えます。 null の答えは失敗の意味なので、 JSON.parse() の前でテストしてください  

- the connection is opened and closed by the page : an open connection is not readable by an other page

- 接続はページが開いて閉じます。 開いた接続は他のページから読めません  

- the SQL is not filtered by the plug-in : the page is responsible for the escaping of the values

- SQL はプラグインがフィルタしません。 値のエスケープはページの責任です  
