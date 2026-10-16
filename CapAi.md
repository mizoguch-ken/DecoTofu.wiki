## <u>CapAi</u>

## <u>キャップアイ</u>

### <u>Overview</u>

### <u>概要</u>

The CapAi plug-ins communicate with the CAP-AI System. (CAP-AI System is a product of Sekisui Jushi CAP-AI System Co.,Ltd.)

CapAi プラグインは CAP-AI System と通信します。 (CAP-AI System は積水樹脂キャップアイシステム株式会社の製品です。)  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | CapAiClient.jar, CapAiClient2.jar, CapAiClient3.jar, CapAiServer.jar |
| JS name<br>JS 名 | capaiclient, capaiclient2, capaiclient3, capaiserver |
| Repository<br>リポジトリ | [WebPlugins](https://github.com/mizoguch-ken/WebPlugins) |

### <u>Description</u>

### <u>説明</u>

- capaiclient is the client of the LinkBox : it asks the box to move a cap, to read a code, to lock a unit and to write an error code

- capaiclient は LinkBox のクライアントです。 ボックスへキャップの移動、 コードの読み取り、 ユニットのロック、 エラーコードの書き込みを依頼します  

- capaiserver is the server of the LinkBox : it waits for the requests of the clients and answers them

- capaiserver は LinkBox のサーバです。 クライアントの要求を待って応答します  

- capaiclient2 and capaiclient3 carry the same functions with an other name : they are put together when a page has to speak with several boxes

- capaiclient2 と capaiclient3 は別の名前で同じ関数を持ちます。 1 つのページが複数のボックスとやり取りする時に一緒に置きます  

- every state of the link is notified to a page function : start, stop, request, response, error

- リンクの状態はページの関数へ通知されます。 start、 stop、 request、 response、 error です  

### <u>Usage</u>

### <u>使い方</u>

Put the jar of the plug-in in the web/plugins folder and restart the application.

プラグインの jar を web/plugins フォルダへ入れてアプリケーションを再起動します。  

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| capaiclient.setLinkBoxClientConfig(String address, int timeout) | the address and the timeout of the box<br>ボックスのアドレスとタイムアウト |
| capaiclient.openLinkBoxClient()<br>capaiclient.closeLinkBoxClient() | open / close the client link<br>クライアントのリンクを開く / 閉じる |
| capaiclient.isLinkBoxClientRunning() | answer whether the client link is running<br>クライアントのリンクが稼働中かを答えます |
| capaiclient.getLocalAddress()<br>capaiclient.getConnectionPort() | the local address and the port of the link<br>リンクのローカルのアドレスとポート |
| capaiclient.portClose(int port)<br>capaiclient.getPortInfo(int port) | close a port / ask the information of a port<br>ポートを閉じる / ポートの情報を尋ねる |
| capaiclient.setNotifyClientStart(String func)<br>capaiclient.setNotifyClientStop(String func)<br>capaiclient.setNotifyClientRequest(String func)<br>capaiclient.setNotifyClientResponse(String func)<br>capaiclient.setNotifyClientError(String func) | the notifications of the link<br>リンクの通知 |
| capaiclient.initAK()<br>capaiclient.mnt(int ch)<br>capaiclient.addrAK(int unit) | the initialisation and the maintenance of the box<br>ボックスの初期化とメンテナンス |
| capaiclient.setAutoATT()<br>capaiclient.clearAutoATT() | set / clear the automatic ATT<br>自動 ATT の設定・解除 |
| capaiclient.setL1(int accNumber, String normalDirection, String normalLed, String normalSeg, String normalBuz, String answerDirection, String answerLed, String answerSeg, String answerBuz, String jsonElement) | write the L1 sequence of the box : the direction, the LED, the segment and the buzzer of the normal answer and of the answer<br>ボックスの L1 の手順を書きます。 正常時と応答時の方向、 LED、 セグメント、 ブザーです |
| capaiclient.getAK()<br>capaiclient.startDev(String jsonElement)<br>capaiclient.demoAK(int unit, String view)<br>capaiclient.clearAK(String jsonElement) | read / start / demo / clear of the box<br>ボックスの読み取り・開始・デモ・消去 |
| capaiclient.lock(int unit)<br>capaiclient.unLock(int unit)<br>capaiclient.getLock(int unit)<br>capaiclient.clearLock(int unit) | lock a unit / unlock / read the lock / clear the lock<br>ユニットのロック・解除・読み取り・消去 |
| capaiclient.getErrorCode()<br>capaiclient.clearErrorCode() | read / clear the error code<br>エラーコードの読み取り・消去 |
| capaiclient.setIPAddr(String address, String mask, String gateway)<br>capaiclient.setHostAddr(String jsonElement)<br>capaiclient.reboot() | the network settings and the reboot of the box<br>ボックスのネットワーク設定と再起動 |
| capaiclient.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

#### <u>Server</u>

#### <u>サーバ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| capaiserver.openLinkBoxServer()<br>capaiserver.closeLinkBoxServer() | open / close the server link<br>サーバのリンクを開く / 閉じる |
| capaiserver.isLinkBoxServerRunning() | answer whether the server link is running<br>サーバのリンクが稼働中かを答えます |
| capaiserver.getLocalAddress() | the local address of the server<br>サーバのローカルのアドレス |
| capaiserver.setNotifyServerStart(String func)<br>capaiserver.setNotifyServerStop(String func)<br>capaiserver.setNotifyServerRequest(String func)<br>capaiserver.setNotifyServerResponse(String func)<br>capaiserver.setNotifyServerError(String func) | the notifications of the link<br>リンクの通知 |
| capaiserver.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

### <u>Example</u>

### <u>使用例</u>

```javascript
  function setup() {
    if (!capaiserver.isLinkBoxServerRunning()) {
      capaiserver.openLinkBoxServer();
    }
    if (!capaiclient.isLinkBoxClientRunning()) {
      capaiclient.setLinkBoxClientConfig('192.168.10.51', 30000);
      capaiclient.openLinkBoxClient();
    }
  }
  function l1_click() {
    // the normal answer moves the cap DOWN with the GREEN LED, the answer does nothing

    capaiclient.setL1(1, 'DOWN', 'GREEN', 'LIGHT', 'OFF',
                         'NONE', 'OFF', 'OFF', 'OFF',
                         JSON.stringify([{unit: 2001, view: '3'}]));
  }
  function lock_click() {
    addMessage('lock : ' + capaiclient.getLock(2001));
  }
  function error_click() {
    addMessage('error code : ' + capaiclient.getErrorCode());
    capaiclient.clearErrorCode();
  }
  function notifyClientError(error) {
    addMessage('client error[' + error + ']');
  }
```

The second box of the same page is taken by capaiclient2 :

同じページの 2 番目のボックスは capaiclient2 が持ちます。  

```javascript
  function setup2() {
    if (!capaiclient2.isLinkBoxClientRunning()) {
      capaiclient2.setLinkBoxClientConfig('192.168.10.52', 30000);
      capaiclient2.openLinkBoxClient();
    }
  }
```

### <u>Notes</u>

### <u>注記</u>

- capaiclient, capaiclient2 and capaiclient3 are three names of the same functions : each jar keeps its own link, so one name must be used for one box

- capaiclient、 capaiclient2、 capaiclient3 は同じ関数の 3 つの名前です。 各 jar が自身のリンクを持つため、 1 つの名前を 1 つのボックスに使ってください  

- the arguments of the CAP-AI functions (direction, led, seg, buz, view, unit) follow the protocol of the CAP-AI System : see the README of each plug-in

- CAP-AI の関数の引数 (direction、 led、 seg、 buz、 view、 unit) は CAP-AI System のプロトコルに従います。 各プラグインの README を見てください  

- the CAP-AI System is a product of a third company : the plug-ins only speak its protocol

- CAP-AI System は第三者の企業の製品です。 プラグインはそのプロトコルを話すだけです  

- the link of a box is opened at setup() and read back by the notifications : a page must not open it at every button

- ボックスのリンクは setup() で開き、 通知で読み戻します。 ページはボタンの度に開くべきではありません  

