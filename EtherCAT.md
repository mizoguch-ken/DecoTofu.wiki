## <u>EtherCAT (SOEM)</u>

## <u>EtherCAT (SOEM)</u>

### <u>Overview</u>

### <u>概要</u>

DecoTofu is an EtherCAT master : the SOEM (Simple Open EtherCAT Master Library) is bound by jnr-ffi and its functions are given to the page as soem .

DecoTofu は EtherCAT マスタです。 SOEM (Simple Open EtherCAT Master Library) は jnr-ffi でバインドされ、 その関数は soem としてページに与えられます。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| JS name<br>JS 名 | soem |
| Form<br>形式 | built in DecoTofu, no plug-in jar<br>DecoTofu 内蔵。 プラグインの jar は不要 |
| Native library<br>ネイティブライブラリ | decotofusoem.dll or libdecotofusoem.so, made by the user from the SOEM source<br>ユーザーが SOEM のソースから作成する decotofusoem.dll または libdecotofusoem.so |
| Wrapper project<br>ラッパプロジェクト | [DecoTofu-SOEM](https://github.com/mizoguch-ken/DecoTofu-SOEM) |
| Configuration<br>設定 | [GcodeFX wiki / EtherCAT](https://github.com/mizoguch-ken/GcodeFX/wiki/EtherCAT) |
| Ladder io<br>ラダーの io | [Ladders / Collaboration](Ladders) |

### <u>Description</u>

### <u>説明</u>

- the shared library is not in the repository : it must be built by the user in the DecoTofu-SOEM project and loaded by soem.load()

- 共有ライブラリはリポジトリに含まれていません。 ユーザーが DecoTofu-SOEM プロジェクトで作成し、 soem.load() で読み込みます  

- soem.init() makes the master, soem.start() begins the process data cycle on the chosen network adapter

- soem.init() がマスタを作り、 soem.start() が選んだネットワークアダプタでプロセスデータの循環を始めます  

- soem.in() and soem.out() read and write the process data of a slave by a bit offset and a bit mask

- soem.in() と soem.out() はスレーブのプロセスデータを、 ビットオフセットとビットマスクで読み書きします  

- the errors and the messages of the master are reported to the page functions registered by the setNotify... functions

- マスタのエラーやメッセージは、 setNotify... 関数で登録したページの関数へ報告されます  

- ladders.registerSoemIn() and ladders.registerSoemOut() bind a slave bit to a ladder address, so the ladder drives the io

- ladders.registerSoemIn() と ladders.registerSoemOut() はスレーブのビットをラダーのアドレスへ結びます。 ラダーが io を扱えます  

### <u>Usage</u>

### <u>使い方</u>

#### <u>Make the shared library</u>

#### <u>共有ライブラリ作成</u>

- install CMake 3.28 or later

- CMake 3.28 以上をインストールします  

- on Windows, install Visual Studio

- Windows では Visual Studio をインストールします  

- on Windows, install Npcap and check "Install Npcap in WinPcap API-compatible Mode"

- Windows では Npcap をインストールし、 「Install Npcap in WinPcap API-compatible Mode」にチェックを入れます  

- download and copy the Simple Open EtherCAT Master Library into the SOEM directory of the wrapper project

- Simple Open EtherCAT Master Library をダウンロードし、 ラッパプロジェクトの SOEM ディレクトリへコピーします  

- the wrapper project of DecoTofu is https://github.com/mizoguch-ken/DecoTofu-SOEM : the list decotofu/decotofusoem.exports of the names it exports is the ABI read by jnr-ffi

- DecoTofu のラッパプロジェクトは https://github.com/mizoguch-ken/DecoTofu-SOEM です。 公開する名前の一覧 decotofu/decotofusoem.exports が jnr-ffi の読む ABI です  

- on Windows 64bit, use the "x64 Native Tools Command Prompt" ; on Windows 32bit, the "x86 Native Tools Command Prompt"

- Windows 64bit では 「x64 Native Tools Command Prompt」、 Windows 32bit では 「x86 Native Tools Command Prompt」を使います  

```
cd the SOEM directory of the wrapper project
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -G "NMake Makefiles"
nmake
cd ../../
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -G "NMake Makefiles"
nmake
```

The result is a shared library : decotofusoem.dll on Windows, libdecotofusoem.so on Linux, in the build directory of the wrapper project.

結果は共有ライブラリです。 Windows では decotofusoem.dll、 Linux では libdecotofusoem.so で、 ラッパプロジェクトの build ディレクトリにできます。  

#### <u>Load the shared library and find the adapter</u>

#### <u>共有ライブラリの読み込みとアダプタ名の取得</u>

```javascript
  soem.load('./decotofusoem.dll');
  var adapters = soem.find_adapters();
```

find_adapters() answers the adapters of the machine as a JSON object : the key is the description of the adapter and its value is the name which soem.start() opens, in the order the machine reports them. The answer is "{}" when the machine has no adapter for SOEM, and null when the shared library is not loaded or does not export ec_adapters().

find_adapters() は機械のアダプタを JSON のオブジェクトで答えます。 キーはアダプタの説明、 その値は soem.start() が開く名前です。 機械が報告する順です。 SOEM の使えるアダプタが無いなら "{}"、 共有ライブラリが未読み込みか ec_adapters() を公開していないビルドなら null です。  

```
{...,"Ethernet Device Name":"\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}",...}
```

#### <u>Acquire the slave information</u>

#### <u>スレーブ情報の取得</u>

Connect the EtherCAT module with a LAN cable, then :

LAN ケーブルで EtherCAT モジュールを接続してから、 次を実行します。  

```javascript
  soem.load('./decotofusoem.dll');
  soem.init(4096);
  soem.start('\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}', 1000000);
  // the information of the slaves is answered as JSON
  addMessage(soem.slaveinfo(false, false));
```

#### <u>Test a slave output</u>

#### <u>スレーブ出力の試験</u>

```javascript
  soem.out(2, 0, 1, 1);   // slave 2 , bit offset 0 , bit mask 1 , value 1
```

### <u>soem functions</u>

### <u>soem 関数</u>

#### <u>Master</u>

#### <u>マスタ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| soem.getSoem() | the master object held by the application<br>アプリケーションが保持するマスタのオブジェクト |
| soem.load(String libraryPath) | load the native shared library : true when it is loaded<br>ネイティブ共有ライブラリを読み込みます。 読めたなら true |
| soem.init(int size) | make the master with the given buffer size, as 4096<br>指定したバッファサイズ (4096 など) でマスタを作ります |
| soem.start(String ifname, long cycletime) | start the cycle on the adapter : true when it is started<br>アダプタで循環を始めます。 始められたなら true |
| soem.start_redundant(String ifname, String ifname2, long cycletime) | start the cycle on two adapters, redundantly<br>2 つのアダプタで循環を冗長に始めます |
| soem.find_adapters() | answer the adapters of the machine as a JSON object, in the order the machine reports them : "{}" when there is none, null when the library is not loaded<br>機械のアダプタを JSON のオブジェクトで答えます。 機械が報告する順で、 無いなら "{}"、 ライブラリが未読み込みなら null |
| soem.slaveinfo(boolean printSDO, boolean printMAP) | answer the information of the slaves as a JSON object, with the SDO and the map when asked<br>スレーブ情報を JSON のオブジェクトで答えます。 要求すれば SDO とマップも含めます |
| soem.po2so(int slave, long eep_man, long eep_id, String func) | register the configuration function func of the slave : it is called before the map when the slave read by init() has the identification eep_man and eep_id, the initialization fails when they are different<br>スレーブの設定関数 func を登録します。 init() が読んだスレーブの識別情報が eep_man と eep_id の時にマップの前に呼ばれ、 異なるなら初期化は失敗します |

| Argument<br>引数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| ifname | the adapter name answered by find_adapters() : '\\Device\\NPF_{...}'<br>find_adapters() が答えたアダプタ名 |
| cycletime | the cycle time given to SOEM, 1000000 in the examples : SOEM reads it in nanoseconds<br>SOEM へ渡す循環時間。 例では 1000000 です。 SOEM はナノ秒で受けます |
| slave | the slave number read from slaveinfo()<br>slaveinfo() で読んだスレーブの番号 |
| bitsOffset | the offset in bits from the beginning of the data of the slave<br>スレーブのデータの先頭からのビットオフセット |
| bitsMask | the mask of the bits which are read or written<br>読む・書くビットのマスク |
| value | the value written to the masked bits<br>マスクしたビットへ書く値 |

#### <u>Process data</u>

#### <u>プロセスデータ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| soem.in(int slave, long bitsOffset, long bitsMask) | answer the bits of the input data of the slave<br>スレーブの入力データのビットを答えます |
| soem.outs(int slave, long bitsOffset, long bitsMask) | answer the bits of the output data of the slave<br>スレーブの出力データのビットを答えます |
| soem.out(int slave, long bitsOffset, long bitsMask, long value) | write the value into the masked bits of the output data<br>出力データのマスクしたビットへ値を書きます |

#### <u>State</u>

#### <u>状態</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| soem.slavecount() | the count of the slaves<br>スレーブの数 |
| soem.state(int slave) | the SOEM state of the slave : INIT, PREOP, SAFEOP, OP<br>スレーブの SOEM 状態 : INIT, PREOP, SAFEOP, OP |
| soem.islost(int slave) | answer whether the slave is lost<br>スレーブを失っているかを答えます |
| soem.docheckstate() | ask the master to check the state of the slaves<br>マスタにスレーブの状態チェックを依頼します |

#### <u>SDO</u>

#### <u>SDO</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| soem.sdoRead(int slave, int index, int subIndex, int byteSize) | read an SDO : the bytes of the object<br>SDO を読みます。 オブジェクトのバイト |
| soem.sdoWrite(int slave, int index, int subIndex, int byteSize, Object value) | write an SDO : the count of the written bytes<br>SDO を書きます。 書いたバイト数 |

#### <u>Notifications</u>

#### <u>通知</u>

| Function<br>関数 | Called when<br>呼ばれる時 |
| :--------------- | :------------------------------------------------------------- |
| soem.setNotifyErrorSafeOpError(String func) | a slave did not reach SAFEOP<br>スレーブが SAFEOP にならなかった時 |
| soem.setNotifyErrorLost(String func) | a slave was lost<br>スレーブを失った時 |
| soem.setNotifyWarningSafeOp(String func) | a SAFEOP warning came<br>SAFEOP の警告があった時 |
| soem.setNotifyMessageReconfigured(String func) | the slaves were reconfigured<br>スレーブを再構成した時 |
| soem.setNotifyMessageRecovered(String func) | the master recovered<br>マスタが回復した時 |
| soem.setNotifyMessageFound(String func) | the slaves were found<br>スレーブを見つけた時 |
| soem.setNotifyMessageAllSlavesResumedOperational(String func) | every slave reached OPERATIONAL<br>全てのスレーブが OPERATIONAL になった時 |

### <u>Example</u>

### <u>使用例</u>

#### <u>Start the master from the page</u>

#### <u>ページからマスタを起動する</u>

```javascript
  var adapter = '\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}';

  function setup() {
    soem.setNotifyErrorLost('notifyErrorLost');
    soem.setNotifyMessageAllSlavesResumedOperational('notifyOperational');
  }
  function start_click() {
    if (!soem.load('./decotofusoem.dll')) {
      addMessage('the shared library can not be loaded');
      return;
    }
    soem.init(4096);
    if (soem.start(adapter, 1000000)) {
      addMessage('slaves : ' + soem.slavecount());
      addMessage(soem.slaveinfo(false, false));
    } else {
      addMessage('the master can not be started');
    }
  }
  function notifyErrorLost(slave) {
    addMessage('lost[' + slave + ']');
  }
  function notifyOperational() {
    addMessage('every slave is operational');
  }
```

#### <u>Read a button and drive a LED from the page</u>

#### <u>ページからボタンを読み LED を駆動する</u>

```javascript
  function read_click() {
    // slave 1 , bit 0 : BUTTON1

    addMessage('BUTTON1 : ' + soem.in(1, 0, 0x01));
  }
  function led_click() {
    // slave 1 , bit 0 : LED1

    soem.out(1, 0, 0x01, 1);
  }
  function allOff_click() {
    // slave 1 , bits 0 to 3 : LED1 - LED4

    soem.out(1, 0, 0x0f, 0);
  }
  function twoLeds_click() {
    // slave 1 , byte offset 1 , bits 0 and 1

    soem.out(1, 8, 0x03, 0x03);
  }
```

| Call<br>呼び出し | Result on the XMC4800 Relax EtherCAT Kit<br>XMC4800 Relax EtherCAT Kit での結果 |
| :------------------------------------ | :--------------------------------------------------------- |
| soem.in(1, 0, 0x01) | the state of BUTTON1<br>BUTTON1 の状態 |
| soem.in(1, 1, 0x01) | the state of BUTTON2<br>BUTTON2 の状態 |
| soem.out(1, 0, 0x01, 1) | LED1 is ON<br>LED1 が点灯 |
| soem.out(1, 0, 0x0f, 0) | LED1 - LED4 are OFF<br>LED1 - LED4 が消灯 |
| soem.out(1, 8, 0x03, 0x03) | the two first LEDs of the second byte are ON<br>2 番目のバイトの最初の 2 つの LED が点灯 |

#### <u>Drive the io by a ladder</u>

#### <u>ラダーで io を駆動する</u>

The io must be registered after the master is started : the registered address becomes an io address of the ladder.

io はマスタを起動した後に登録します。 登録したアドレスはラダーの io のアドレスになります。  

```javascript
  soem.load('./decotofusoem.dll');
  soem.init(4096);
  soem.start(adapter, 1000000);

  ladders.registerSoemIn('IN0', 1, 0, 0x01);     // slave 1 , bit 0 : BUTTON1
  ladders.registerSoemOut('OUT0', 1, 0, 0x01);   // slave 1 , bit 0 : LED1

  ladders.fileOpen('ladder/test.json');
  ladders.connect();
  ladders.run();
```

The ladder which inverts the button to the LED :

ボタンを LED へ反転するラダーです。  

```
LD IN0
OUT /OUT0
```

| Step<br>段階 | Result<br>結果 |
| :----------- | :---------------------------------------------------- |
| BUTTON1 is OFF | LED1 is ON<br>BUTTON1 が OFF なら LED1 が点灯 |
| BUTTON1 is ON | LED1 is OFF<br>BUTTON1 が ON なら LED1 が消灯 |

### <u>Notes</u>

### <u>注記</u>

- the shared library is not in the repository : build it in https://github.com/mizoguch-ken/DecoTofu-SOEM from the SOEM source, SOEM is GPL-2.0 with a special exception and the EtherCAT Master License of Beckhoff Automation GmbH is required for an EtherCAT network master

- 共有ライブラリはリポジトリに含まれていません。 https://github.com/mizoguch-ken/DecoTofu-SOEM で SOEM のソースから作成してください。 SOEM は special exception 付き GPL-2.0 で、 EtherCAT ネットワークマスタには Beckhoff Automation GmbH の EtherCAT Master License が必要です  

- the library must export the names of the list decotofu/decotofusoem.exports : ec_adapters() answers the adapters of the machine and ec_wait_thread() waits the cyclic thread, an older library still works because DecoTofu waits longer than one cycle when the symbol is absent

- ライブラリは一覧 decotofu/decotofusoem.exports の名前を公開しなければなりません。 ec_adapters() が機械のアダプタを答え、 ec_wait_thread() が循環のスレッドを待ちます。 名前が無い古いライブラリでも、 DecoTofu は 1 循環より長く待つので動きます  

- on Windows, Npcap must be installed in WinPcap API-compatible Mode, else no adapter is found

- Windows では Npcap を WinPcap API 互換モードでインストールする必要があります。 しないとアダプタが見つかりません  

- the adapter name carries backslashes : write every backslash twice inside a javascript string, because the name '\\Device\\NPF_{...}' must be written with two backslashes in the code

- アダプタ名はバックスラッシュを含みます。 javascript の文字列の中ではバックスラッシュを 2 重に書いてください  

- the order matters : load() , init() , start() , then registerSoemIn() / registerSoemOut()

- 順序が重要です。 load()、 init()、 start()、 その後に registerSoemIn() / registerSoemOut() です  

- unregisterSoem() removes every registration of SOEM, so the ladder addresses which were bound to the io become free

- unregisterSoem() は SOEM の登録を全て解除します。 io に結ばれたラダーのアドレスは自由になります  

- an io which is not registered is reported only once and its block is ignored by the ladder cycle

- 登録されていない io は一度だけ報告され、 そのブロックはラダーサイクルが無視します  

- the arguments of po2so() and of the SDO functions follow the SOEM API : see the SOEM documentation

- po2so() と SDO の関数の引数は SOEM の API に従います。 SOEM のドキュメントを見てください  

- the configuration and the examples of the master are described at https://github.com/mizoguch-ken/GcodeFX/wiki/EtherCAT

- マスタの設定と例は https://github.com/mizoguch-ken/GcodeFX/wiki/EtherCAT にあります  


