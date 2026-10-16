## <u>WebCam</u>

## <u>カメラ</u>

### <u>Overview</u>

### <u>概要</u>

The WebCam plug-in opens a camera, shows its image, and gives the image bytes or a converted blob to the page.

WebCam プラグインはカメラを開き、 画像を表示し、 画像のバイトデータまたは変換後の blob をページに与えます。  

| Item<br>項目 | Value<br>値 |
| :----------- | :----------------------------------------------------- |
| Jar<br>jar | WebCam.jar |
| JS name<br>JS 名 | webcam |
| Jar size<br>jar サイズ | about 1.2 GB : javacv bundles every platform preset<br>約 1.2 GB。 javacv が全プラットフォームの preset を同梱するため |
| Repository<br>リポジトリ | [WebPlugins/WebCam](https://github.com/mizoguch-ken/WebPlugins/tree/main/WebCam) |

### <u>Description</u>

### <u>説明</u>

- open(deviceNumber) takes a camera, play() and stop() start and end the capture, save(path) writes one image into a file

- open(deviceNumber) がカメラを取得し、 play() と stop() が撮影を始め・終え、 save(path) が 1 枚の画像をファイルへ書きます  

- the captured image is not shown by the plug-in unless show() is asked : the plug-in window is a window of its own, which can be placed and made transparent

- show() を依頼しない限り撮影した画像はプラグインが表示しません。 プラグインのウィンドウは自身のウィンドウで、 位置や不透明度を変えられます  

- setNotifyResultImage() gives the image bytes to a page function, setNotifyResultBlob() gives a converted blob : the conversion is described by the JSON text given with the function name

- setNotifyResultImage() は画像のバイトデータをページの関数へ与え、 setNotifyResultBlob() は変換後の blob を与えます。 変換は関数名と一緒に渡す JSON のテキストで指定します  

### <u>Usage</u>

### <u>使い方</u>

Put WebCam.jar in the web/plugins folder and restart the application.

WebCam.jar を web/plugins フォルダへ入れてアプリケーションを再起動します。  

#### <u>Camera</u>

#### <u>カメラ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| webcam.getWebcams() | the list of the cameras of the computer<br>コンピュータのカメラの一覧 |
| webcam.open(int deviceNumber) | take the camera of the number : true when it is taken<br>番号のカメラを取得します。 取得できたなら true |
| webcam.isOpened() | answer whether a camera is taken<br>カメラを取得しているかを答えます |
| webcam.play()<br>webcam.stop() | start / end the capture<br>撮影を始め / 終えます |
| webcam.isPlaying() | answer whether the capture is running<br>撮影中かを答えます |
| webcam.save(String path) | write one image into a file<br>1 枚の画像をファイルへ書きます |
| webcam.getImageType() / webcam.setImageType(String type) | answer / set the image type : 'jpg', 'png' ...<br>画像の種類を答え / 設定します |
| webcam.getImageSize() / webcam.setImageSize(int width, int height) | answer / set the image size in pixels<br>画像のピクセルサイズを答え / 設定します |
| webcam.getImageColor() / webcam.setImageColor(String color) | answer / set the color conversion : 'COLOR_BGR2GRAY' ...<br>色の変換を答え / 設定します |
| webcam.licenses() | show the licenses of the plug-in<br>プラグインのライセンスを表示します |

#### <u>Image window</u>

#### <u>画像のウィンドウ</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| webcam.show()<br>webcam.hide()<br>webcam.isShowing() | show / hide / answer the image window<br>画像のウィンドウを表示 / 非表示 / 表示の確認 |
| webcam.isFocused()<br>webcam.requestFocus() | answer / ask the focus of the image window<br>画像のウィンドウのフォーカスを答え / 要求します |
| webcam.getWidth() , webcam.setWidth(double)<br>webcam.getMinWidth() , webcam.setMinWidth(double)<br>webcam.getMaxWidth() , webcam.setMaxWidth(double)<br>webcam.getHeight() , webcam.setHeight(double)<br>webcam.getMinHeight() , webcam.setMinHeight(double)<br>webcam.getMaxHeight() , webcam.setMaxHeight(double) | the size of the image window<br>画像のウィンドウのサイズ |
| webcam.getOpacity() / webcam.setOpacity(double value) | answer / set the opacity<br>不透明度を答え / 設定します |
| webcam.isAlwaysOnTop() / webcam.setAlwaysOnTop(boolean state) | answer / set the window above the other windows<br>他より前面かどうかを答え / 設定します |
| webcam.getX() / webcam.setX(double x)<br>webcam.getY() / webcam.setY(double y) | answer / set the window position<br>ウィンドウの位置を答え / 設定します |

#### <u>Notifications</u>

#### <u>通知</u>

| Function<br>関数 | Meaning<br>意味 |
| :--------------- | :------------------------------------------------------------- |
| webcam.setNotifyResultImage(String func) | the captured image is given as the bytes and the type<br>撮影した画像をバイトデータと種類として渡します |
| webcam.setNotifyResultBlob(String func, String blobInfo) | the captured image is given as a converted blob, described by a JSON text<br>撮影した画像を変換した blob として渡します。 JSON のテキストで変換を指定します |

### <u>Example</u>

### <u>使用例</u>

#### <u>Show the camera image</u>

#### <u>カメラの画像を表示する</u>

```javascript
  function setup() {
    addMessage(webcam.getWebcams());
    webcam.open(0);
    webcam.show();
    webcam.play();
  }
  function stop_click() {
    webcam.stop();
  }
  function save_click() {
    webcam.save('./image.jpg');
  }
```

#### <u>Show the image inside the page</u>

#### <u>画像をページの中に表示する</u>

The notification receives the bytes as a JSON text of numbers : they are turned into the base64 url of an image element.

通知はバイト数を数値の JSON テキストとして受けます。 それを画像要素の base64 の url へ変換します。  

```html
<img id="image" alt="camera">

<script type="text/javascript">
  function resultImage(imageData, imageType) {
    var image = document.getElementById('image');
    var base64 = '';
    var bytes = new Uint8Array(JSON.parse(imageData));

    for (var i = 0; i < bytes.byteLength; i++) {
      base64 += String.fromCharCode(bytes[i]);
    }
    image.src = 'data:image/' + imageType + ';base64,' + btoa(base64);
  }
  function setup() {
    webcam.setNotifyResultImage('resultImage');
    webcam.setImageType('jpg');
    webcam.setImageSize(320, 240);
    webcam.open(0);
    webcam.play();
  }
</script>
```

#### <u>Get a blob made for a model</u>

#### <u>モデル用の blob を得る</u>

The blob conversion is described by a JSON text : the scale, the size, the mean, the channels and the depth.

blob の変換は JSON のテキストで指定します。 拡大、 サイズ、 平均、 チャンネル、 深さです。  

```javascript
  function resultBlob(blobData) {
    var blob = JSON.parse(blobData);

    // blob carries the numbers which the model reads
    // blob はモデルが読む数値を運びます

    dbg.log('blob : ' + blob.length);
  }
  function setup() {
    webcam.setNotifyResultBlob('resultBlob', JSON.stringify({
      scalefactor: 1.0,
      size: {width: 28, height: 28},
      mean: [0, 0, 0, 0],
      swapRB: false,
      crop: false,
      ddepth: 'CV_32F'
    }));
    webcam.setImageColor('COLOR_BGR2GRAY');
    webcam.open(0);
    webcam.play();
  }
```

### <u>Notes</u>

### <u>注記</u>

- WebCam.jar is about 1.2 GB because javacv bundles every platform preset : keep it only in the installation which uses a camera

- WebCam.jar は javacv が全プラットフォームの preset (android, ios, linux, macosx, windows, gpl 版) を同梱するため約 1.2 GB あります。 カメラを使う導入先にだけ置いてください  

- open() assigns the camera only after a successful start() : a failed open() closes it and isOpened() stays false, so the next open() is not refused with "Camera device is already open"

- open() は start() が成功した後にカメラを代入します。 失敗した場合はカメラを閉じ、 isOpened() は false のままなので、 次の open() が "Camera device is already open" で拒否されることはありません  

- stop() ends the capture but its return value carries no information : check isPlaying()

- stop() は撮影を終えますが戻り値に情報はありません。 isPlaying() で確認してください  

- the warning "Versions of org.bytedeco:javacpp:1.5.14 and org.bytedeco:videoinput:0.200-1.5.9 do not match" is harmless in this build

- 「Versions of org.bytedeco:javacpp:1.5.14 and org.bytedeco:videoinput:0.200-1.5.9 do not match」の警告はこの構成では実害がありません  

- a real capture test is run only when a device number is given : mvn -B -f pom.xml test -Dwebcam.device=0

- 実機の撮影テストはデバイス番号を与えた時にだけ実行されます。 mvn -B -f pom.xml test -Dwebcam.device=0 です  

- the image notification is asked for every captured image : a heavy conversion in the page makes the picture late, so choose a small size

- 画像の通知は撮影した画像の毎に依頼されます。 ページで重い変換を行うと画像が遅れるため、 小さいサイズを選んでください  

