## <u>Ladders</u>

## <u>ラダー</u>

![sample](https://github.com/mizoguch-ken/DecoTofu/wiki/images/Ladders/sample.png |width=560px)

It is input from the left side of the block and is output from the right side.

ブロックの左側から入力され、右側から出力されます。  



### <u>Shortcuts</u>

### <u>ショートカット</u>

| Keys<br>キー          | Action<br>動作 |
| :-------------------- | :------------------------------------------------------------------------------------ |
| Enter                 | display the input box of the selected block, whose contents are kept as the default value<br>選択したブロックの入力ボックスを表示します。 現在の値が既定値として入ります |
| arrow keys            | move the selection<br>選択を移動します |
| Shift + arrow keys    | move the selection range<br>選択範囲を移動します |
| Ctrl + arrow keys     | connect the block<br>ブロックを接続します |
| /                     | flip the block<br>ブロックを反転します |
| Ctrl + /              | rising / falling<br>立上がり・立下りにします |
| Ctrl + N / O / S      | new / open / save the ladder file<br>ラダーファイルの新規・開く・保存 |
| Ctrl + Alt + S        | save the ladder file with an other name<br>名前を付けて保存 |
| Ctrl + Z / Ctrl + Y   | undo / redo<br>元に戻す・やり直し |

The menus of the ladder window show every shortcut of the editor.

ラダーのウィンドウのメニューにエディタの全てのショートカットが表示されます。  

### <u>Address</u>

### <u>アドレス</u>

An address is a text which is not a number. An address which begins with a dot '.' belongs to only one ladder, an other address is global and is shared by every ladder.

アドレスは数値でないテキストです。 ドット '.' で始まるアドレスはそのラダーだけのもの、 それ以外のアドレスはグローバルで全てのラダーで共有されます。  

A text written as a number is read as a constant, so it cannot be used as an address.

数値の形に書かれたテキストは定数として読まれるため、 アドレスには使えません。  

| Address<br>アドレス | Scope<br>範囲 |
| :------------------ | :------------------------------------------------------------- |
| in1<br>out1         | global : shared by every ladder<br>グローバル : 全てのラダーで共有されます |
| .in1<br>.out1       | local : only the ladder which holds the block<br>ローカル : ブロックのあるラダーだけ |

### <u>Constant</u>

### <u>定数</u>

| Constant<br>定数     | Notation<br>表記 |
| :------------------- | :------------------------------------------------- |
| 123<br>-123          | decimal<br>10進 |
| 1.5<br>-.5<br>1e3    | decimal with a fraction or an exponent<br>小数・指数 |
| 0x1f<br>-0x1f        | hexadecimal<br>16進 |
| 0b1010<br>-0b1010    | binary<br>2進 |

The radix which a constant was written with is kept by the block and is used again to show it.

定数を書いた進数はブロックに保持され、 同じ進でもう一度表示されます。  

### <u>Cycle and Value</u>

### <u>実行と値</u>

The value of an address is a real number : 0 is False, an other value is True.

アドレスの値は実数です。 0 は False、 それ以外は True です。  

AND / OR / XOR / NOT / SFL / SFR are computed with the integer (long) part of the values, while DIV keeps the fractional part.

AND / OR / XOR / NOT / SFL / SFR は値の整数部 (long) で計算され、 DIV は小数を保ちます。  

The rising and the falling of an address are answered only to the cycle which makes them, and every block which reads the same address shares them.

アドレスの立上がり・立下りは、 それを作ったその循環にのみ答えられ、 同じアドレスを読む全てのブロックで共有されます。  

out and /out write 0 at every cycle when they are not energized, while set and res keep the value of the address when they are not energized : they are a latch.

out と /out は非通電の毎実行時に 0 を書きます。 set と res は非通電の間はアドレスの値を保持します。 つまりラッチです。  

The commands are not case sensitive, but the editor writes them with capital letters : LD , /LD , @LD , OUT , SET ...

コマンドは大文字小文字を区別しません。 ただしエディタは大文字で書きます。 LD , /LD , @LD , OUT , SET などです。  

### <u>Load</u>

### <u>入力</u>

| Name<br>名前     | Block<br>ブロック | Meaning<br>意味                        | Writing<br>([] Is optional)<br>書き方<br>([]はオプション) |
| :--------------- | :---------------- | :------------------------------------- | :-------------------------------------------------------- |
| LOAD             | addr<br>`-\|   \|-` | if addr<>0 then True else False      | ld addr[;comment]                                         |
| LOAD_NOT         | addr<br>`-\|/  \|-` | if addr<>0 then False else True      | /ld addr[;comment]                                        |
| LOAD_RISING      | addr<br>`-\| ↑ \|-` | if Rising-addr then True else False  | @ld addr[;comment]                                        |
| LOAD_RISING_NOT  | addr<br>`-\|/↑ \|-` | if Rising-addr then False else True  | /@ld addr[;comment]                                       |
| LOAD_FALLING     | addr<br>`-\| ↓ \|-` | if Falling-addr then True else False | %ld addr[;comment]                                        |
| LOAD_FALLING_NOT | addr<br>`-\|/↓ \|-` | if Falling-addr then False else True | /%ld addr[;comment]                                       |

### <u>Out</u>

### <u>出力</u>

| Name<br>名前    | Block<br>ブロック | Meaning<br>意味                      | Writing<br>([] Is optional)<br>書き方<br>([]はオプション) |
| :-------------- | :---------------- | :----------------------------------- | :-------------------------------------------------------- |
| OUT             | addr<br>`-(   )`  | if True then addr=1 else addr=0      | out addr[;comment]                                        |
| OUT_NOT         | addr<br>`-(/  )`  | if True then addr=0 else addr=1      | /out addr[;comment]                                       |
| OUT_RISING      | addr<br>`-( ↑ )`  | if Rising then addr=1 else addr=0    | @out addr[;comment]                                       |
| OUT_RISING_NOT  | addr<br>`-(/↑ )`  | if Rising then addr=0 else addr=1    | /@out addr[;comment]                                      |
| OUT_FALLING     | addr<br>`-( ↓ )`  | if Falling then addr=1 else addr=0   | %out addr[;comment]                                       |
| OUT_FALLING_NOT | addr<br>`-(/↓ )`  | if Falling then addr=0 else addr=1   | /%out addr[;comment]                                      |

### <u>Load Function</u>

### <u>入力機能</u>

| Name<br>名前             | Block<br>ブロック             | Meaning<br>意味                                      | Writing<br>([] Is optional)<br>(addr/const Is addr or const)<br>書き方<br>([]はオプション)<br>(addr/constは addr または const) |
| :----------------------- | :---------------------------- | :--------------------------------------------------- | :----------------------------------------------------------- |
| COMPARISON_EQUAL         | addr<br>`-\|= addr1/const1\|-`  | if addr = addr1/const1 then True else False  | = addr addr1/const1[;comment]                                |
| COMPARISON_NOT_EQUAL     | addr<br>`-\|<> addr1/const1\|-` | if addr <> addr1/const1 then True else False | <> addr addr1/const1[;comment]                               |
| COMPARISON_LESS          | addr<br>`-\|< addr1/const1\|-`  | if addr < addr1/const1 then True else False  | < addr addr1/const1[;comment]                                |
| COMPARISON_LESS_EQUAL    | addr<br>`-\|<= addr1/const1\|-` | if addr <= addr1/const1 then True else False | <= addr addr1/const1[;comment]                               |
| COMPARISON_GREATER       | addr<br>`-\|> addr1/const1\|-`  | if addr > addr1/const1 then True else False  | > addr addr1/const1[;comment]                                |
| COMPARISON_GREATER_EQUAL | addr<br>`-\|>= addr1/const1\|-` | if addr >= addr1/const1 then True else False | >= addr addr1/const1[;comment]                               |
| COMPARISON_AND_BITS      | addr<br>`-\|& addr1/const1\|-`  | if addr & addr1/const1 then True else False  | & addr addr1/const1[;comment]                                |
| COMPARISON_OR_BITS       | addr<br>`-\|\| addr1/const1\|-` | if addr \| addr1/const1 then True else False | \| addr addr1/const1[;comment]                               |
| COMPARISON_XOR_BITS      | addr<br>`-\|^ addr1/const1\|-`  | if addr ^ addr1/const1 then True else False  | ^ addr addr1/const1[;comment]                                |

### <u>Out Function</u>

### <u>出力機能</u>

| Name<br>名前     | Block<br>ブロック                          | Meaning<br>意味                                      | Writing<br>([] Is optional)<br>(addr/const Is addr or const)<br>書き方<br>([]はオプション)<br>(addr/constは addr または const) |
| :--------------- | :----------------------------------------- | :--------------------------------------------------- | :----------------------------------------------------------- |
| SET              | addr<br>`-\|SET \|`                        | addr=1 ; the value is kept when the block is not energized | set addr[;comment]                                           |
| RESET            | addr<br>`-\|RES \|`                        | addr=0 ; the value is kept when the block is not energized | res addr[;comment]                                           |
| AND_BITS         | addr<br>`-\|AND addr1/const1 addr2/const2\|` | addr=addr1/const1 & addr2/const2                     | and addr addr1/const1 addr2/const2[;comment]                 |
| OR_BITS          | addr<br>`-\|OR addr1/const1 addr2/const2\|`  | addr=addr1/const1 \| addr2/const2                    | or addr addr1/const1 addr2/const2[;comment]                  |
| XOR_BITS         | addr<br>`-\|XOR addr1/const1 addr2/const2\|` | addr=addr1/const1 ^ addr2/const2                     | xor addr addr1/const1 addr2/const2[;comment]                 |
| NOT_BITS         | addr<br>`-\|NOT addr1/const1\|`              | addr=~addr1/const1                                   | not addr addr1/const1[;comment]                              |
| ADDITION         | addr<br>`-\|ADD addr1/const1 addr2/const2\|` | addr=addr1/const1 + addr2/const2                     | add addr addr1/const1 addr2/const2[;comment]                 |
| SUBTRACTION      | addr<br>`-\|SUB addr1/const1 addr2/const2\|` | addr=addr1/const1 - addr2/const2                     | sub addr addr1/const1 addr2/const2[;comment]                 |
| MULTIPLICATION   | addr<br>`-\|MUL addr1/const1 addr2/const2\|` | addr=addr1/const1 * addr2/const2                     | mul addr addr1/const1 addr2/const2[;comment]                 |
| DIVISION         | addr<br>`-\|DIV addr1/const1 addr2/const2\|` | addr=addr1/const1 / addr2/const2                     | div addr addr1/const1 addr2/const2[;comment]                 |
| AVERAGE          | addr<br>`-\|AVE addr1/const1 addr2/const2\|` | addr=(addr1/const1 + addr2/const2) / 2               | ave addr addr1/const1 addr2/const2[;comment]                 |
| SHIFT_LEFT_BITS  | addr<br>`-\|SFL addr1/const1 addr2/const2\|` | addr=addr1/const1 << addr2/const2                    | sfl addr addr1/const1 addr2/const2[;comment]                 |
| SHIFT_RIGHT_BITS | addr<br>`-\|SFR addr1/const1 addr2/const2\|` | addr=addr1/const1 >> addr2/const2                    | sfr addr addr1/const1 addr2/const2[;comment]                 |
| SIGMOID          | addr<br>`-\|SIG addr1/const1 addr2/const2\|` | addr=(Tanh(addr1/const1 * addr2/const2 / 2) + 1) / 2 | sig addr addr1/const1 addr2/const2[;comment]                 |
| RANDOM           | addr<br>`-\|RND \|`                          | addr=Random() , a random value between 0 and 1 , 1 excluded | rnd addr[;comment]                                           |
| TIMER            | addr<br>`-\|TIM addr1/const1\|`              | if the sum of the cycle times of the energized cycles >= addr1 then addr=1 else addr=0 ; reset when the block is not energized | tim addr addr1/const1[;comment]                              |
| TIMER_NOT        | addr<br>`-\|/TIM addr1/const1\|`             | while the sum of the cycle times of the energized cycles < addr1 then addr=1 else addr=0 ; reset when the block is not energized | /tim addr addr1/const1[;comment]                             |
| COUNTER          | addr<br>`-\|CNT addr1/const1\|`              | if the count of the energized cycles >= addr1 then addr=1 else addr=0 ; the count is kept when the block is not energized | cnt addr addr1/const1[;comment]                              |
| COUNTER_NOT      | addr<br>`-\|/CNT addr1/const1\|`             | while the count of the energized cycles < addr1 then addr=1 else addr=0 ; the count is kept when the block is not energized | /cnt addr addr1/const1[;comment]                             |
| MOVE             | addr<br>`-\|MOV addr1/const1\|`              | addr=addr1/const1                                    | mov addr addr1/const1[;comment]                              |

The time addr1 of tim and /tim is in milliseconds : it is compared with the sum of the cycle times of the cycles where the block was energized, and that sum is reset when the block is not energized. cnt and /cnt count the energized cycles themselves and keep their count when the block is not energized : they do not count the rising edges. A division by 0 is not refused, the value of the address becomes an infinite value or a not a number value.

tim と /tim の時間 addr1 はミリ秒です。 そのブロックが通電していた実行時間の合計と比較され、 合計は非通電でリセットされます。 cnt と /cnt は通電している実行そのものを数え、 非通電でも計数を保持します。 立上がりエッジを数えるのではありません。 0 で割っても拒否されず、 アドレスの値は無限値または数ではない値になります。  

### <u>Collaboration</u>

### <u>連携</u>

It is necessary to register WEB in the page script.

WEBをページのスクリプトで登録する必要があります。  

```
ladders.registerWeb();
ladders.unregisterWeb();
```

The script of a SCR block is executed in the page, so WEB must be registered to use a script. The input text of a block is separated at every ';' : the script is the field after the address and the comment is the next field, so a ';' written inside the script is read as a separator and the fields after the second ';' are ignored.

SCR ブロックのスクリプトはページで実行されるため、 スクリプトを使うには WEB の登録が必要です。 ブロックの入力テキストは ';' の毎にフィールドへ分割されます。 スクリプトはアドレスの次のフィールド、 その次がコメントのフィールドなので、 スクリプトの中に書いた ';' は区切りとして読まれ、 2回目の ';' より後のフィールドは無視されます。  

| Name<br>名前 | Block<br>ブロック       | Meaning<br>意味 | Writing<br>([] Is optional.)<br>書き方<br>([]はオプション) |
| :----------- | :---------------------- | :-------------- | :--------------------------------------------------------- |
| SCRIPT       | addr<br>`-\|SCR script\|` | the script is executed in the page ; a ';' cannot be written inside the script | scr addr;script[;comment]                                  |



It is necessary to register SOEM in the page script.

SOEMをページのスクリプトで登録する必要があります。  

```
ladders.registerSoemIn(address, slave, bitsOffset, bitsMask);
ladders.registerSoemOut(address, slave, bitsOffset, bitsMask);
ladders.unregisterSoem();
```

| Argument<br>引数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------------ |
| address          | the address of the io which is read or written by the ladder<br>ラダーが読み書きする io のアドレス |
| slave            | the number of the slave<br>スレーブの番号 |
| bitsOffset       | the offset in bits from the beginning of the data of the slave<br>そのスレーブのデータの先頭からのビットオフセット |
| bitsMask         | the mask of the bits which are read from the slave or written to the slave<br>スレーブから読む・スレーブへ書くビットのマスク |

The registered address becomes an io address of the ladder, so every block can read it or write it. unregisterSoem() removes every registration of SOEM.

登録したアドレスはラダーの io のアドレスになるため、 全てのブロックがそれを読んだり書いたりできます。 unregisterSoem() は SOEM の登録を全て解除します。  

### <u>Comment</u>

### <u>コメント</u>

| Name<br>名前  | Block<br>ブロック | Meaning<br>意味 | Writing<br>([] Is optional.)<br>書き方<br>([]はオプション) |
| :------------ | :---------------- | :-------------- | :--------------------------------------------------------- |
| BLOCK_COMMENT | comment           | the comment which is kept with the address of the io<br>io のアドレスに保持されるコメント | ;comment                                                   |

### <u>Menus</u>

### <u>メニュー</u>

| Menu<br>メニュー | Items<br>項目 |
| :--------------- | :------------------------------------------------------------- |
| File<br>ファイル | New , Open , Save , Save As.. , Export as PDF , Difference , Recent Files<br>新規 , 開く , 保存 , 名前を付けて保存 , PDF へ出力 , 比較 , 最近のファイル |
| Edit<br>編集 | Undo , Redo , Cut , Copy , Paste , Select , Tab<br>元に戻す , やり直し , 切る , コピー , 貼り付け , 選択 , タブ |
| View<br>表示 | Tab Select , Find Blocks<br>タブ選択 , ブロック検索 |
| Tools<br>ツール | Connect , Run , Stop<br>接続 , 実行 , 停止 |

The menus of the ladder window show every shortcut of the editor, so a shortcut is always read from the menu.

ラダーのウィンドウのメニューはエディタの全てのショートカットを表示しますので、 ショートカットはいつもメニューから読めます。  

A ladder is edited in the ladder window and it is saved as a JSON file : the comparison item compares the saved file with the edited ladder, and the export makes a PDF of it.

ラダーはラダーウィンドウで編集され、 JSON ファイルとして保存されます。 比較は保存済みのファイルと編集中のラダーを比べ、 出力はそれを PDF にします。  

### <u>Window and cycle</u>

### <u>ウィンドウと循環</u>

- the ladder is connected by ladders.connect() and it cycles by ladders.run() : ladders.stop() ends the cycle

- ラダーは ladders.connect() で接続され、 ladders.run() で実行します。 ladders.stop() は実行を終わります  

- an error of the ladder cycle is reported and the cycle is stopped when the error is repeated

- ラダーサイクルのエラーは報告され、 エラーが続く場合はサイクルが停止します  

- an io which is not registered is reported only once and its block is ignored by the cycle : the other blocks keep working

- 登録されていない io は一度だけ報告され、 そのブロックはサイクルが無視します。 他のブロックは動き続けます  

- the SCR block script of a loaded ladder is run after its confirmation, and it is removed when the confirmation is refused

- 読み込んだラダーの SCR ブロックのスクリプトは確認後に実行され、 確認が拒否された場合は除去されます  

- the scripts are removed when they can not be confirmed, as when a page loads the ladder without the user

- ユーザーの確認ができない場合 (ページによる読み込みなど) もスクリプトは除去されます  

### <u>Settings</u>

### <u>設定</u>

ladder/properties.xml keeps the ladder settings : a damaged value is reported and its default value is used.

ladder/properties.xml にはラダーの設定が保存されます。 値が壊れている場合は報告され、 既定値が使われます。  

| Setting<br>設定 | Meaning<br>意味 | JS function<br>JS 関数 |
| :-------------- | :------------------------------------------------------------- | :--------------------- |
| HISTORY_GENERATION | the count of the generations kept for the undo and the redo<br>元に戻す・やり直しのために保持する世代の数 | ladders.getHistoryGeneration()<br>ladders.setHistoryGeneration(int historyGeneration) |
| IDEAL_CYCLE_TIME | the ideal time of one cycle in milliseconds, which the cycle aims at : the timer blocks read a time in milliseconds<br>1 実行の理想時間 (ミリ秒)。 サイクルが目指す時間。 タイマーのブロックはミリ秒で時間を読む | ladders.getIdealCycleTime()<br>ladders.setIdealCycleTime(long idealCycleTime) |
| LADDER_SCRIPT_ENABLE | the scripts of the SCR blocks are enabled<br>SCR ブロックのスクリプトを有効にします | - |

### <u>Ladder functions</u>

### <u>ラダー関数</u>

The ladders functions are given to the page : they control the ladder window, the io registration and the cycle.

ladders の関数はページに与えられます。 ラダーのウィンドウ、 io の登録、 実行を制御します。  

#### <u>Window</u>

#### <u>ウィンドウ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| ladders.isShowing() / ladders.show() / ladders.hide() | answer / show / hide the ladder window<br>ラダーのウィンドウを答え / 表示 / 非表示 |
| ladders.isFocused() / ladders.requestFocus() | answer / ask the focus of the ladder window<br>フォーカスを答え / 要求します |
| ladders.getTitle() | the title of the ladder window, which keeps its file name<br>ラダーのウィンドウのタイトル。 ファイル名を保持します |
| ladders.getWidth() , ladders.setWidth(double) , ladders.getMinWidth() , ladders.setMinWidth(double) , ladders.getMaxWidth() , ladders.setMaxWidth(double) , ladders.getHeight() , ladders.setHeight(double) , ladders.getMinHeight() , ladders.setMinHeight(double) , ladders.getMaxHeight() , ladders.setMaxHeight(double) | the size of the ladder window<br>ラダーのウィンドウのサイズ |
| ladders.getOpacity() / ladders.setOpacity(double value) | answer / set the opacity<br>不透明度を答え / 設定します |
| ladders.isAlwaysOnTop() / ladders.setAlwaysOnTop(boolean state) | answer / set the window above the other windows<br>他より前面かどうかを答え / 設定します |
| ladders.isMaximized() / ladders.setMaximized(boolean state) | answer / set the window maximized<br>最大化かどうかを答え / 設定します |
| ladders.getX() / ladders.setX(double value) , ladders.getY() / ladders.setY(double value) | answer / set the window position<br>ウィンドウの位置を答え / 設定します |

#### <u>File and cycle</u>

#### <u>ファイルと実行</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| ladders.fileNew() | a new empty ladder<br>空の新しいラダー |
| ladders.fileOpen(String path) | open the JSON ladder file : true when it is opened<br>JSON のラダーファイルを開きます。 開けたなら true |
| ladders.fileSave() | save the ladder on the name it was opened with<br>ラダーを開いた名前に保存します |
| ladders.getFileName() | the name of the opened ladder file<br>開いているラダーファイルの名前 |
| ladders.connect() | connect the edited ladder : true when it is connected<br>編集中のラダーを接続します。 接続できたなら true |
| ladders.run() | begin the cycle of the connected ladder : true when it runs<br>接続したラダーの実行を始めます。 動いたら true |
| ladders.stop() | end the cycle<br>実行を終わります |

#### <u>Address and io</u>

#### <u>アドレスと io</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| ladders.getValue(String address) | the value of the address which the ladder keeps<br>ラダーが保持するアドレスの値 |
| ladders.setValue(String address, double value) | write the value of the address : the ladder reads it at the next cycle<br>アドレスの値を書きます。 ラダーは次の実行で読みます |
| ladders.registerWeb() | enable the SCR blocks of the ladder : their script is run in the page<br>ラダーの SCR ブロックを有効にします。 スクリプトはページで実行されます |
| ladders.unregisterWeb() | remove the registration of the page<br>ページの登録を解除します |
| ladders.registerSoemIn(String address, int slave, long bitsOffset, long bitsMask) | bind an input bit of an EtherCAT slave to the address<br>EtherCAT スレーブの入力ビットをアドレスへ結びます |
| ladders.registerSoemOut(String address, int slave, long bitsOffset, long bitsMask) | bind an output bit of an EtherCAT slave to the address<br>EtherCAT スレーブの出力ビットをアドレスへ結びます |
| ladders.unregisterSoem() | remove every registration of SOEM<br>SOEM の登録を全て解除します |

ladders.getValue() and ladders.setValue() read and write the same addresses as the blocks, so the page and the ladder speak together : the io registration is described at [EtherCAT](EtherCAT).

ladders.getValue() と ladders.setValue() はブロックと同じアドレスを読み書きします。 ページとラダーで値を渡せます。 io の登録は [EtherCAT](EtherCAT) にあります。  

### <u>Examples</u>

### <u>使用例</u>

Every line below is the text written in the input box of one block : the blocks of a line are written from the left rail to the right, and a new line is a new rung. The same text is written in the box when the block is selected and Enter is pressed.

以下の 1 行は 1 ブロックの入力ボックスに書くテキストです。 ブロックは左のレールから右へ並び、 次の行は次の段です。 ブロックを選択して Enter を押すと同じテキストが入ります。  

#### <u>Start and stop latch</u>

#### <u>始動・停止のラッチ</u>

set and res keep the value of the address when they are not energized, so the two rungs make a latch : the motor keeps running after the start button is released.

set と res は非通電の間はアドレスの値を保持しますので、 2 つの段でラッチになります。 始動ボタンを放してもモーターは動き続けます。  

```
LD start ; start button
SET run
```

```
/LD stop ; stop button, normally closed
RES run
```

```
LD run
OUT motor
```

out writes 0 at every cycle when it is not energized, so the third rung writes the run address to the output : /LD stop answers True while the normally closed stop button is not pressed, and its False opens the rung when the button is cut.

out は非通電の毎実行に 0 を書きますので、 3 番目の段は run の値を出力へ書きます。 /LD stop は通常閉の停止ボタンが切れていない間 True を答えます。  

#### <u>On delay timer</u>

#### <u>オンディレータイマー</u>

tim compares the sum of the cycle times of the energized cycles with its time in milliseconds, and that sum is reset when the block is not energized.

tim は通電していた実行時間の合計をミリ秒で比較し、 合計は非通電でリセットされます。  

```
LD start
TIM delay 1000 ; 1000 ms
```

```
LD delay
OUT lamp ; the lamp is lit one second after the start
```

/tim answers the opposite, while the sum is below the time :

/tim は合計が時間の間、 逆を答えます。  

```
LD start
/TIM wait 500 ; wait 500 ms
OUT ready
```

#### <u>Blink with a timer and a toggle</u>

#### <u>タイマーとトグルの点滅</u>

The first rung makes one cycle pulse every 800 ms : when .t becomes 1 the rung opens, the timer is not energized so its sum and its value are reset, and the timer starts again.

1 番目の段は 800 ms 毎に 1 実行のパルスを作ります。 .t が 1 になると段が開き、 タイマーは非通電になりますので合計も値もリセットされ、 タイマーは再び始まります。  

```
LD run
/LD .t
TIM .t 800
```

The second rung toggles the bit 0 of .blink with XOR during the pulse, the third rung writes it to the lamp.

2 番目の段はパルスの間 XOR で .blink のビット 0 を反転し、 3 番目の段はそれをランプへ書きます。  

```
LD .t
XOR .blink .blink 1
```

```
LD .blink
OUT lamp
```

#### <u>Count the energized cycles</u>

#### <u>通電循環を数える</u>

cnt counts the energized cycles themselves and keeps its count when the block is not energized : it does not count the rising edges.

cnt は通電している実行そのものを数え、 非通電でも計数を保持します。 立上がりエッジを数えるのではありません。  

```
LD run
CNT .n 100 ; the 100th energized cycle
```

```
@LD .n
OUT finished ; one cycle pulse
```

The count is kept, so the page or an other ladder must write 0 to .n to begin again : ladders.setValue('.n', 0) is refused by the local address of an other ladder, so use a global address when the page must clear it.

The count is kept, so the page or an other ladder must write 0 to the counter address to begin again : an address which begins with '.' belongs to only one ladder, so use a global address when the page must clear it.

計数は保持されますのでもう一度数えるにはカウンターのアドレスへ 0 を書く必要があります。 ドット '.' で始まるアドレスはそのラダーだけのものですので、 ページが消すならグローバルアドレスを使ってください。  

#### <u>Rising edge and one cycle pulse</u>

#### <u>立上がりと 1 循環のパルス</u>

The rising of an address is answered only to the cycle which makes it, and every block which reads the same address shares it : @LD gives one cycle pulse.

アドレスの立上がりは、 それを作ったその実行にのみ答られ、 同じアドレスを読む全てのブロックで共有されます。 @LD は 1 実行のパルスになります。  

```
@LD start ; True only on the cycle which made the rising
OUT pulse
```

```
%LD stop ; True only on the cycle which made the falling
OUT stopped
```

#### <u>Comparison and move</u>

#### <u>比較と転送</u>

The comparison blocks read their first address and compare it with an address or a constant ; mov writes a value into an address.

比較のブロックは最初のアドレスを読み、 もう一つのアドレスまたは定数と比較します。 mov は値をアドレスへ書きます。  

```
LD enable
MOV temp 25.5 ; the radix of a constant is kept by the block
```

```
< temp 30 ; True while temp is below 30
OUT fan
```

```
>= count 10 ; True from the 10th
OUT full
```

#### <u>Arithmetic and bits</u>

#### <u>演算とビット</u>

AND / OR / XOR / NOT / SFL / SFR are computed with the integer (long) part of the values, while DIV keeps the fractional part.

AND / OR / XOR / NOT / SFL / SFR は値の整数部 (long) で計算され、 DIV は小数を保ちます。  

```
LD on
ADD sum a b
```

```
LD on
DIV rate total 60.0
```

```
LD on
AND mask input 0x0f ; the hexadecimal radix is kept
```

A division by 0 is not refused : the value of the address becomes an infinite value or a not a number value, so a <> self comparison is the way to test it.

0 で割っても拒否されません。 アドレスの値は無限値または数ではない値になりますので、 自分自身との <> 比較がそれを調べる方法です。  

```
<> value value ; True only when value is not a number
OUT error
```

#### <u>Script block</u>

#### <u>スクリプトブロック</u>

WEB must be registered in the page script before a SCR block is used : `ladders.registerWeb();`

SCR ブロックを使う前に、 ページのスクリプトで WEB を登録します。 `ladders.registerWeb();` です。  

```
SCR .init;document.title = 'ladder is running'
```

The input text of a block is separated at every ';' : the script is the field after the address and the comment is the next field, so a ';' written inside the script is read as a separator and the fields after the second ';' are ignored.

ブロックの入力テキストは ';' の毎にフィールドへ分割されます。 スクリプトはアドレスの次のフィールド、 その次がコメントのフィールドなので、 スクリプトの中に書いた ';' は区切りとして読まれ、 2 回目の ';' より後のフィールドは無視されます。  

#### <u>Ladder and page together</u>

#### <u>ラダーとページを一緒に使う</u>

```javascript
  function ladderOpen_click() {
    ladders.fileOpen('ladder/motor.json');
    ladders.connect();
    ladders.show();
  }
  function ladderRun_click() {
    ladders.run();
  }
  function ladderStop_click() {
    ladders.stop();
  }
  function emergency_click() {
    // the page writes an address which the ladder reads at the next cycle

    ladders.setValue('stop', 1);
  }
  function show_click() {
    document.getElementById('lblRun').textContent = ladders.getValue('run');
    document.getElementById('lblCount').textContent = ladders.getValue('count');
  }
```

The ladder reads 'stop' and writes 'run' : the page and the ladder share every address which is not local.

ラダーは 'stop' を読み、 'run' を書きます。 ページとラダーはローカルでない全てのアドレスを共有します。  

### <u>Notes</u>

### <u>注記</u>

- the commands are not case sensitive, but the editor writes them with capital letters : LD , /LD , @LD , OUT , SET ...

- コマンドは大文字小文字を区別しません。 ただしエディタは大文字で書きます。 LD , /LD , @LD , OUT , SET などです  

- a text written as a number is read as a constant, so it cannot be used as an address

- 数値の形に書かれたテキストは定数として読まれるため、 アドレスには使えません  

- the value of an address is a real number : 0 is False, an other value is True

- アドレスの値は実数です。 0 は False、 それ以外は True です  

- out and /out write 0 at every cycle when they are not energized, while set and res keep the value of the address : they are a latch

- out と /out は非通電の毎実行に 0 を書きます。 set と res はアドレスの値を保持します。 つまりラッチです  

- the ladder is saved as a JSON file and it is exported as a PDF with the fonts of the application

- ラダーは JSON ファイルとして保存され、 アプリケーションのフォントで PDF へ出力されます  

- the path given to ladders.fileOpen() is read from the current directory first, then from the directory of the application

- ladders.fileOpen() へ渡すパスはまず現在のディレクトリから読まれ、 次にアプリケーションのディレクトリから使われます  

- a SCR block does nothing when the page did not register WEB, and the script of a loaded ladder is removed when its confirmation is refused

- ページが WEB を登録し無い限り SCR ブロックは働きません。 読み込んだラダーのスクリプトは確認が拒否されれば除去されます    

