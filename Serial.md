## <u>Serial</u>

## <u>シリアル</u>

![index](https://github.com/mizoguch-ken/DecoTofu/wiki/images/SerialTest/index.png)

### <u>Overview</u>

### <u>概要</u>

The Serial plug-in gives the page the control of a serial port : the name, the parameters, the signal lines, the notifications and the data.

Serial プラグインはページへシリアルポートの制御を与えます。 ポート名、 パラメータ、 信号線、 通知、 データです。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | Serial.jar |
| JS name<br>JS 名 | serial |
| Repository<br>リポジトリ | [WebPlugins/Serial](https://github.com/mizoguch-ken/WebPlugins/tree/main/Serial) |
| README | [Serial README](https://github.com/mizoguch-ken/WebPlugins/blob/main/Serial/README.md) |
| Test page<br>試験ページ | [Serial Test](SerialTest) |

### <u>Description</u>

### <u>説明</u>

- the plug-in holds one port : the page opens it, reads and writes it, then closes it

- プラグインは 1 つのポートを保持します。 ページがそれを開き、 読み書きし、 閉じます  

- open() takes the port with its parameters, close() gives it back : isOwned() answers whether the port is held

- open() はパラメータ付きでポートを取得し、 close() は返します。 isOwned() は保持しているかどうかを答えます  

- the received data is not read by the plug-in : the page is notified and reads it with available() and read()

- 受信データはプラグインが読みません。 ページが通知され、 available() と read() で読みます  

- a notification is registered by the name of a page function : setNotifyDataAvailable('notifyDataAvailable')

- 通知はページの関数の名前で登録します。 setNotifyDataAvailable('notifyDataAvailable') のようにします  

- write() sends the text as it is : a carriage return or a line feed must be added when the device needs one

- write() はテキストをそのまま送ります。 機器が必要ならテキストに復帰や改行を加えてください  

### <u>Usage</u>

### <u>使い方</u>

Put Serial.jar in the web/plugins folder and restart the application : the serial functions are then available in the page.

Serial.jar を web/plugins フォルダへ入れてアプリケーションを再起動すると、 ページで serial の関数が使えます。  

#### <u>Connection</u>

#### <u>接続</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| serial.getPortNames() | the list of the port names of the computer<br>コンピュータのポート名の一覧 |
| serial.open(String name, int baud, int databits, double stopbits, String parity) | open the port : true when it is opened<br>ポートを開きます。 開けたなら true |
| serial.isOwned() | answer whether the port is held by the plug-in<br>ポートをプラグインが保持しているかを答えます |
| serial.close() | give the port back<br>ポートを返します |
| serial.clear() | clear the buffered data<br>バッファのデータを消します |

| Argument<br>引数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| name | the port name : 'COM1' on Windows, '/dev/ttyS0' on Linux<br>ポート名 : Windows では 'COM1'、 Linux では '/dev/ttyS0' |
| baud | the baud rate : 9600, 19200, 38400, 57600, 115200 ...<br>ボーレート |
| databits | the data bits : 5, 6, 7, 8<br>データビット数 |
| stopbits | the stop bits : 1, 1.5, 2<br>停止ビット数 |
| parity | the parity : 'NONE', 'EVEN', 'ODD', 'MARK', 'SPACE'<br>パリティ |

open() throws TooManyListenersException, IOException, NoSuchPortException, PortInUseException and UnsupportedCommOperationException : write it inside a try / catch.

open() は TooManyListenersException、 IOException、 NoSuchPortException、 PortInUseException、 UnsupportedCommOperationException を投げます。 try / catch で書いてください。  

#### <u>Parameters</u>

#### <u>パラメータ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| serial.getName() | the name of the opened port<br>開いたポートの名前 |
| serial.getBaudRate() | the baud rate of the opened port<br>開いたポートのボーレート |
| serial.getDataBits() | the data bits of the opened port<br>開いたポートのデータビット数 |
| serial.getStopBits() | the stop bits of the opened port<br>開いたポートの停止ビット数 |
| serial.getParity() | the parity of the opened port<br>開いたポートのパリティ |
| serial.getSerialPort() | the port object given to an other plug-in, as OnlineArt<br>他のプラグイン (OnlineArt など) へ渡すポートのオブジェクト |
| serial.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

#### <u>Flow control</u>

#### <u>フロー制御</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| serial.setFlowControlMode(boolean rtscts_in, boolean rtscts_out, boolean xonxoff_in, boolean xonxoff_out) | set the flow control of the opened port<br>開いたポートのフロー制御を設定します |
| serial.getFlowControlMode() | answer the flow control of the opened port<br>開いたポートのフロー制御を答えます |

#### <u>Signal lines</u>

#### <u>信号線</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| serial.isDTR()<br>serial.setDTR(boolean state) | answer / set the DTR line<br>DTR 線を答え / 設定します |
| serial.isRTS()<br>serial.setRTS(boolean state) | answer / set the RTS line<br>RTS 線を答え / 設定します |
| serial.isCTS() | answer the CTS line<br>CTS 線を答えます |
| serial.isDSR() | answer the DSR line<br>DSR 線を答えます |
| serial.isCD() | answer the carrier detect line<br>CD 線を答えます |
| serial.isRI() | answer the ring indicator line<br>RING 線を答えます |
| serial.sendBreak(int duration) | send a break signal during the given duration<br>指定時間ブレーク信号を送ります |

#### <u>Notifications</u>

#### <u>通知</u>

| Function<br>関数 | Called when<br>呼ばれる時 |
| :--------------- | :------------------------------------------------------------- |
| serial.setNotifyDataAvailable(String func) | data is received<br>データを受信した時 |
| serial.setNotifyOutputEmpty(String func) | the output buffer became empty<br>出力バッファが空になった時 |
| serial.setNotifyBreakInterrupt(String func) | a break interrupt came<br>ブレーク信号を受けた時 |
| serial.setNotifyCarrierDetect(String func) | the CD line changed<br>CD 線が変化した時 |
| serial.setNotifyCTS(String func) | the CTS line changed<br>CTS 線が変化した時 |
| serial.setNotifyDSR(String func) | the DSR line changed<br>DSR 線が変化した時 |
| serial.setNotifyFramingError(String func) | a framing error came<br>フレーミングエラーの時 |
| serial.setNotifyOverrunError(String func) | an overrun error came<br>オーバランエラーの時 |
| serial.setNotifyParityError(String func) | a parity error came<br>パリティエラーの時 |
| serial.setNotifyRingIndicator(String func) | the RI line changed<br>RING 線が変化した時 |

The notified function of a line is called with its new state : notifyCTS(true) ; the notified function of an event is called without argument : notifyDataAvailable().

線の通知の関数は新しい状態を引数に受けます。 notifyCTS(true) のように呼ばれます。 イベントの通知は引数なしで呼ばれます。 notifyDataAvailable() のようにです。  

#### <u>Data</u>

#### <u>データ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| serial.available() | the count of the bytes which can be read<br>読めるバイト数 |
| serial.read() | one received byte<br>受信した 1 バイト |
| serial.write(String text) | send the text as it is : true when it is written<br>テキストをそのまま送ります。 書けたなら true |

### <u>Example</u>

### <u>使用例</u>

#### <u>Open, send and receive</u>

#### <u>接続・送信・受信</u>

```html
<div>
  <button id="btnConnect" type="button" onclick="connect_click();">Connect</button>
  <button id="btnDisconnect" type="button" onclick="disconnect_click();" disabled>Disconnect</button>
  <button id="btnFindPortNames" type="button" onclick="findPortNames_click();">Find Port Names</button>
  <label>Text: <input id="txtSendText" type="text" size="40"></label>
  <button id="btnSend" type="button" onclick="send_click();" disabled>Send</button>
  <label>Message: <br><select id="selMessage" size="8" style="width:100%;"></select></label>
</div>

<script type="text/javascript">
  function addMessage(msg) {
    var message = document.getElementById('selMessage');
    var opt = document.createElement('option');

    opt.text = msg;
    message.add(opt, message.options[0]);
  }
  function ctlButtons() {
    document.getElementById('btnConnect').disabled = serial.isOwned();
    document.getElementById('btnDisconnect').disabled = !serial.isOwned();
    document.getElementById('btnSend').disabled = !serial.isOwned();
  }
  function connect_click() {
    try {
      // the notifications must be registered before the port is opened

      serial.setNotifyDataAvailable('notifyDataAvailable');
      serial.setNotifyFramingError('notifyFramingError');

      // 115200 bps , 8 data bits , 2 stop bits , no parity

      if (serial.open('COM1', 115200, 8, 2, 'NONE')) {
        addMessage('connected[' + serial.getName() + ']');
      } else {
        addMessage('connection failed');
      }
    } catch (ex) {
      addMessage(ex);
    }
    ctlButtons();
  }
  function disconnect_click() {
    serial.close();
    addMessage('disconnected');
    ctlButtons();
  }
  function findPortNames_click() {
    addMessage(serial.getPortNames());
  }
  function send_click() {
    var sendText = document.getElementById('txtSendText');

    if (sendText.value) {
      // the device needs a carriage return at the end of a command

      serial.write(sendText.value + '\r');
      addMessage('Send: ' + sendText.value);
    }
  }
  function notifyDataAvailable() {
    var data = '';

    while (serial.available() > 0) {
      data += String.fromCharCode(serial.read());
    }
    addMessage('Recv: ' + data);
  }
  function notifyFramingError() {
    addMessage('Framing Error');
  }
  function setup() {
    // a port which would still be owned is closed when the page is ready

    serial.close();
    ctlButtons();
  }
</script>
```

#### <u>Read a device answer until the terminator</u>

#### <u>端末記号まで機器の応答を読む</u>

The answer of a device usually ends with a carriage return or a line feed : keep the bytes until it comes, because a notification can carry only a part of the answer.

機器の応答は通常 復帰や改行で終わります。 通知は応答の一部だけ運ぶことがあるので、 端末記号が来るまでバイトを保持します。  

```javascript
  var answer = '';

  function notifyDataAvailable() {
    while (serial.available() > 0) {
      var code = serial.read();

      if (code == 13) {
        addMessage('Answer: ' + answer);
        answer = '';
      } else if (code != 10) {
        answer += String.fromCharCode(code);
      }
    }
  }
```

#### <u>Watch the signal lines</u>

#### <u>信号線を監視する</u>

```javascript
  function connect_click() {
    serial.setNotifyCTS('notifyCTS');
    serial.setNotifyDSR('notifyDSR');
    serial.open('COM1', 9600, 8, 1, 'NONE');

    // the lines are read back after the port is opened

    document.getElementById('chkLineInCts').checked = !!serial.isCTS();
    document.getElementById('chkLineInDsr').checked = !!serial.isDSR();
  }
  function notifyCTS(cts) {
    document.getElementById('chkLineInCts').checked = !!cts;
  }
  function notifyDSR(dsr) {
    document.getElementById('chkLineInDsr').checked = !!dsr;
  }
  function lineOutRts_change() {
    var lineOutRts = document.getElementById('chkLineOutRts');

    serial.setRTS(!!lineOutRts.checked);
    lineOutRts.checked = !!serial.isRTS();   // read the state back
  }
```

#### <u>Log the received text into a file</u>

#### <u>受信したテキストをファイルへ記録する</u>

The Serial plug-in and the File plug-in work together in the page : see [File](File).

Serial プラグインと File プラグインはページ内で一緒に働きます。 [File](File) を見てください。  

```javascript
  function setup() {
    file.writer('./log/serial.txt', 'UTF-8');
    serial.setNotifyDataAvailable('notifyDataAvailable');
    serial.open('COM1', 9600, 8, 1, 'NONE');
  }
  function notifyDataAvailable() {
    var data = '';

    while (serial.available() > 0) {
      data += String.fromCharCode(serial.read());
    }
    file.writerWriteLine(data);
  }
```

### <u>Notes</u>

### <u>注記</u>

- the RS-232 default is 8 data bits, no parity, 1 stop bit : the [Serial Test](SerialTest) page keeps 2 stop bits and no parity because those are the parameters of the tested device

- RS-232 の既定は データ 8 ビット・パリティ無し・停止 1 ビット です。 [Serial Test](SerialTest) ページは試験した機器に合わせて 停止 2 ビット・パリティ無しにしています  

- serial.write() sends the text as it is : a carriage return or a line feed must be added to the text when the device needs one

- serial.write() はテキストをそのまま送ります。 機器が必要ならテキストに復帰や改行を加えてください  

- the received codes over 0x7F are not ASCII : they must be read with the codes of the device

- 受信した 0x7F を超えるコードは ASCII ではありません。 機器のコードで読む必要があります  

- the flow control and the line In controls of the [Serial Test](SerialTest) page answer the state of the port : they are not arguments of serial.open()

- [Serial Test](SerialTest) ページの Flow Control と Line In のチェックボックスはポートの状態を答えるもので、 serial.open() の引数ではありません  

- a port which is not closed at the end of the page can still be owned at the next start : close it in setup()

- ページの終了時に閉じられていないポートは 次の起動時にも保持されていることがあります。 setup() で閉じてください  

- the full list of the functions of the plug-in is in the [Serial README](https://github.com/mizoguch-ken/WebPlugins/blob/main/Serial/README.md)

- プラグインの関数の一覧は [Serial README](https://github.com/mizoguch-ken/WebPlugins/blob/main/Serial/README.md) にあります  



