## <u>OnlineArt</u>

## <u>オンラインアート</u>

### <u>Overview</u>

### <u>概要</u>

The OnlineArt plug-in drives a serial link which exchanges relays and registers : it is built on the serial port of the Serial plug-in.

OnlineArt プラグインはリレーとレジスタを交換するシリアルリンクを扱います。 Serial プラグインのシリアルポートの上に作ります。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | OnlineArt.jar |
| JS name<br>JS 名 | onlineArt |
| Other plug-in<br>他のプラグイン | Serial.jar : the port is given by serial.getSerialPort()<br>Serial.jar。 ポートは serial.getSerialPort() で渡します |
| Repository<br>リポジトリ | [WebPlugins/OnlineArt](https://github.com/mizoguch-ken/WebPlugins/tree/main/OnlineArt) |

### <u>Description</u>

### <u>説明</u>

- the plug-in keeps a local image of the relays and of the registers : get... answers the image, set... writes the image

- プラグインはリレーとレジスタのローカルのイメージを保持します。 get... はイメージを答え、 set... はイメージを書きます  

- linkStart() begins the exchange task : the task moves the image to the other units and reads the image of the other units

- linkStart() が交換のタスクを始めます。 タスクはイメージを他のユニットへ運び、 他のユニットのイメージを読みます  

- the exchange is periodic : the times of the cycle are read by the ...Time functions

- 交換は周期的です。 循環の時間は ...Time の関数で読めます  

- the commands cmd... read or write one unit directly, without the periodic image

- cmd... のコマンドは定期的なイメージを使わず、 1 つのユニットを直接読み書きします  

### <u>Usage</u>

### <u>使い方</u>

Put OnlineArt.jar and Serial.jar in the web/plugins folder, then open a port and give it to the plug-in.

OnlineArt.jar と Serial.jar を web/plugins フォルダへ入れ、 ポートを開いてプラグインへ渡します。  

#### <u>Link</u>

#### <u>リンク</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| onlineArt.setSerialPort(SerialPort serial) | give the port read from serial.getSerialPort()<br>serial.getSerialPort() で読んだポートを渡します |
| onlineArt.linkStart(int relayNumber, int registerNumber) | begin the exchange of the given numbers of relays and registers<br>指定した数のリレーとレジスタの交換を始めます |

#### <u>Relay and register</u>

#### <u>リレーとレジスタ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| onlineArt.getRelayAll() / onlineArt.setRelayAll(String data) | answer / write every relay as one text<br>全てのリレーを 1 つのテキストとして答え / 書きます |
| onlineArt.getRelay(position) / onlineArt.setRelay(int data, int position) | answer / write the relay of the position<br>位置のリレーを答え / 書きます |
| onlineArt.getRelayBit(int position, int bit) / onlineArt.setRelayBit(boolean data, int position, int bit) | answer / write one bit of the relay of the position<br>位置のリレーの 1 ビットを答え / 書きます |
| onlineArt.getRegisterAll() / onlineArt.setRegisterAll(String data) | answer / write every register as one text<br>全てのレジスタを 1 つのテキストとして答え / 書きます |
| onlineArt.getRegister(position) / onlineArt.setRegister(int data, int position) | answer / write the register of the position<br>位置のレジスタを答え / 書きます |
| onlineArt.getRegisterBit(int position, int bit) / onlineArt.setRegisterBit(boolean data, int position, int bit) | answer / write one bit of the register of the position<br>位置のレジスタの 1 ビットを答え / 書きます |

#### <u>Commands</u>

#### <u>コマンド</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| onlineArt.cmdReadRelay(int destination, int startAddress, int receiveAddressOffset, int sendAddressOffset, int registerNumber) | read the relays of one unit<br>1 つのユニットのリレーを読みます |
| onlineArt.cmdReadRegister(...) | read the registers of one unit<br>1 つのユニットのレジスタを読みます |
| onlineArt.cmdWriteRelay(...) | write the relays of one unit<br>1 つのユニットのリレーを書きます |
| onlineArt.cmdWriteRegister(...) | write the registers of one unit<br>1 つのユニットのレジスタを書きます |

#### <u>Settings</u>

#### <u>設定</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| onlineArt.getUnitNumber() / onlineArt.setUnitNumber(int) | the number of this unit<br>このユニットの番号 |
| onlineArt.getMaxUnitNumber() / onlineArt.setMaxUnitNumber(int) | the maximum unit number<br>最大のユニット番号 |
| onlineArt.getMaxRegisterNumber() / onlineArt.setMaxRegisterNumber(int) | the maximum register number<br>最大のレジスタ番号 |
| onlineArt.getBaseTime() / onlineArt.setBaseTime(int) , onlineArt.getDelayTime() / onlineArt.setDelayTime(int) , onlineArt.getRetryNumber() / onlineArt.setRetryNumber(int) | the times and the retry count of the link<br>リンクの時間と再送の数 |
| onlineArt.getReceiveAddressOffset() / onlineArt.setReceiveAddressOffset(int) , onlineArt.getSendAddressOffset() / onlineArt.setSendAddressOffset(int) | the address offsets of the link<br>リンクのアドレスオフセット |
| onlineArt.getConnectionUnits() , onlineArt.getTriggerUnitNumber() / onlineArt.setTriggerUnitNumber(int) | the connected units and the trigger unit<br>接続されているユニットとトリガーのユニット |
| onlineArt.getSynchronizeTime() , onlineArt.getRequestWaitTime() , onlineArt.getSendWaitTime() , onlineArt.getSendDelayTime() , onlineArt.getOneCycleTime() | the measured times of the link<br>リンクで測られた時間 |
| onlineArt.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

#### <u>Notifications</u>

#### <u>通知</u>

| Function<br>関数 | Called when<br>呼ばれる時 |
| :--------------- | :------------------------------------------------------------- |
| onlineArt.setNotifyReceiveRequest(String func) | a request was received<br>要求を受信した時 |
| onlineArt.setNotifyReceiveResponse(String func) | a response was received<br>応答を受信した時 |
| onlineArt.setNotifySendRequest(String func) | a request was sent<br>要求を送信した時 |
| onlineArt.setNotifySendResponse(String func) | a response was sent<br>応答を送信した時 |
| onlineArt.setNotifySendRetry(String func) | a send was retried<br>送信を再送した時 |

### <u>Example</u>

### <u>使用例</u>

The port is opened by the Serial plug-in first, then it is given to OnlineArt : see [Serial](Serial).

まず Serial プラグインでポートを開き、 それから OnlineArt へ渡します。 [Serial](Serial) を見てください。  

```html
<div>
  <button id="btnLink" type="button" onclick="link_click();">Link Start</button>
  <button id="btnLamp" type="button" onclick="lamp_click();">Lamp On</button>
  <button id="btnRead" type="button" onclick="read_click();">Read</button>
  <label>Message: <br><select id="selMessage" size="8" style="width:100%;"></select></label>
</div>

<script type="text/javascript">
  function link_click() {
    try {
      serial.open('COM1', 115200, 8, 1, 'EVEN');
    } catch (ex) {
      addMessage(ex);
      return;
    }
    onlineArt.setSerialPort(serial.getSerialPort());
    onlineArt.setUnitNumber(1);
    onlineArt.setMaxUnitNumber(8);

    // 1000 relays and 1000 registers are exchanged

    onlineArt.linkStart(1000, 1000);
    addMessage('link started[' + onlineArt.getConnectionUnits() + ']');
  }
  function lamp_click() {
    // the bit 0 of the relay 0 is written into the image of the plug-in

    onlineArt.setRelayBit(true, 0, 0);
  }
  function read_click() {
    addMessage('bit : ' + onlineArt.getRelayBit(0, 0));
    addMessage('relay : ' + onlineArt.getRelay(0));
    addMessage('all : ' + onlineArt.getRelayAll());
    addMessage('register : ' + onlineArt.getRegister(0));
    addMessage('cycle : ' + onlineArt.getOneCycleTime());
  }
  function readUnit2_click() {
    // the register of the unit 2 is read directly, without the periodic exchange

    onlineArt.cmdReadRegister(2, 0, 0, 0, 10);
  }
  function setup() {
    onlineArt.setNotifyReceiveResponse('notifyReceiveResponse');
    onlineArt.setNotifySendRetry('notifySendRetry');
  }
  function notifyReceiveResponse(data) {
    addMessage('response[' + data + ']');
  }
  function notifySendRetry(data) {
    addMessage('retry[' + data + ']');
  }
</script>
```

### <u>Notes</u>

### <u>注記</u>

- linkStart() while the link is already running is refused and writes "OnlineArt is already running"

- 起動中に linkStart() を呼ぶと拒否され、 "OnlineArt is already running" を書きます  

- close() waits for the running task : a task which cannot end makes close() write "OnlineArt is still running : the resources are not freed" and keep every resource

- close() は稼働中のタスクの終了を待ちます。 タスクが終了できない場合は "OnlineArt is still running : the resources are not freed" を書き、 資源を解放しません  

- every JavaFX Service state is only readable on the JavaFX application thread

- JavaFX の Service の状態は JavaFX のアプリケーションスレッド上でのみ読み取りできます  

- the values read by get... are the values of the local image : they are not the values of the other unit until the exchange made them agree

- get... が読む値はローカルのイメージの値です。 交換が一致させるまでは他のユニットの値ではありません  

- the plug-in has to be given the same relay and register numbers as the other units, else the exchanged image is refused

- 他のユニットと同じリレー数とレジスタ数を渡さないと、 交換されるイメージは受け付けられません  

