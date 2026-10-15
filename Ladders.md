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

### <u>循環と値</u>

The value of an address is a real number : 0 is False, an other value is True.

アドレスの値は実数です。 0 は False、 それ以外は True です。  

AND / OR / XOR / NOT / SFL / SFR are computed with the integer (long) part of the values, while DIV keeps the fractional part.

AND / OR / XOR / NOT / SFL / SFR は値の整数部 (long) で計算され、 DIV は小数を保ちます。  

The rising and the falling of an address are answered only to the cycle which makes them, and every block which reads the same address shares them.

アドレスの立上がり・立下りは、 それを作ったその循環にのみ答えられ、 同じアドレスを読む全てのブロックで共有されます。  

out and /out write 0 at every cycle when they are not energized, while set and res keep the value of the address when they are not energized : they are a latch.

out と /out は非通電の毎循環に 0 を書きます。 set と res は非通電の間はアドレスの値を保持します。 つまりラッチです。  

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

tim と /tim の時間 addr1 はミリ秒です。 そのブロックが通電していた循環時間の合計と比較され、 合計は非通電でリセットされます。 cnt と /cnt は通電している循環そのものを数え、 非通電でも計数を保持します。 立上がりエッジを数えるのではありません。 0 で割っても拒否されず、 アドレスの値は無限値または数ではない値になります。  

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

