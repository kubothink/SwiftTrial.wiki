# プロジェクトの作成

* Xcodeの起動画面の「Create a new Xcode project」をクリック。

（メニューのFile->New->Projectからでも作成可能。）

![Cerate a new Xcode project.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/ProjectCreate1.png)

* 作りたいアプリのテンプレートを選択。今回は最もシンプルな「Single View Application」を選択。

![Choose a template.]
(https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/ProjectCreate2.png)

* アプリの設定

![Choose Options.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/ProjectCreate3.png)

| 設定項目 | 設定値 |
|:-----------|------------:|
| Product Name | FirstApp |
| Organization Name | 任意 |
| Company Identifier | jp.yui-works |
| Class Prefix | （未入力） |
| Devices | iPhone |

「Company Identifier」と「Product Name」から作られる「Bundle Identifier」はアプリを識別するための値。
固有の値にするため、「Company Identifier」をドメイン名を逆にしたものを設定することが推奨されているが、お試し開発用であれば任意の値で良い。

* プロジェクト作成完了

![Project created.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/Xcode1.png)

# Xcodeの使い方

* Xcodeの画面構成

![about Xcode.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/Xcode2.png)

| エリア名 | 機能 |
|:-----------|------------:|
| ナビゲーターエリア | 編集するファイルの選択 |
| エディターエリア | ソースなどの編集 |
| デバッガーエリア | ログなどの表示 |
| インスペクターエリア | UI部品などの設定 |
| ライブラリーエリア | 画像素材やUI部品の選択 |

* 各エリアの表示/非表示

右上のボタンにて操作できる。

* シミュレーターの実行

左上のボタンにて実行できる。

# UI作成

## アプリの見た目部分を作成する

* 画像素材のインポート

今回は下記の画像を使用。（ブラウザから画像を保存してください。）

![neko.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/neko.jpg)
![fukidashi.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/fukidashi.png)

猫と吹き出し、それぞれの画像をナビゲーターエリアにドラッグ＆ドロップでインポートする。

![Import Images to Xcode.](https://raw.githubusercontent.com/jollyjoester/iOSTrial/master/Doc/Images/ImportImageToXcode.png)

「Copy items into destination group's folder(if needed)」にチェックを入れる。
（ここにチェックを入れるとプロジェクト内にファイルがコピーされる。）

![Copy items into destination group's folder.](https://raw.githubusercontent.com/jollyjoester/iOSTrial/master/Doc/Images/ChooseOptionForAddingFile.png)

ナビゲーターエリアのプロジェクト下に画像ファイルが2つ出来ていればOK！
![Images imported tod the Project](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/imageImported.png)

* 画像の配置

Main.storyboardを選択。エディターエリアにストーリーボードが表示される。

![Select Stroyboard.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/selectStoryboard.png)

ライブラリエリアの一番右のタブ（Media library）を選択すると先ほどインポートした画像があるのでストーリーボードにドラッグ＆ドロップ。

![Add Image to Storyboard.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/addImageToStoryboard.png)

* ラベルの配置

ライブラリエリアの右から２番目のタブ（Object library）を選択して、表示された一覧の中から「Label」をストーリーボードにドラッグ＆ドロップ。

![Add Label to Storyboard.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/addLabelToStoryboard.png)

「Label」を選択した状態で、インスペクターエリアで右から３番目のタブ「Attributes inspecter」を選択し、テキストや文字サイズ、アラインメントなど設定する。

![Edit Label Option.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/editLabel.png)


* ボタンの配置

ライブラリエリアの右から２番目のタブ（Object library）を選択して、
「Button」をストーリーボードにドラッグ＆ドロップ。文言を「祝」に変更。

![Add Button to Storyboard.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/addButtonToStoryboard.png)


「Button」を選択した状態で、インスペクターエリアで右から３番目のタブ「Attributes inspecter」を選択し、テキストや文字サイズ、テキストカラーなど設定する。

![Edit Button Option.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/editButtonOption.png)


# 動きの実装

## ボタンを押したときの動作を実装する

最初はLabelを非表示にしておき、Buttonを押したら表示されるようにする。

* ラベルを非表示にする

Assistant editorを開くと対応するソースコード（ViewController.swift）が開く。Labelを選択し、controlキーを押しながら「class ViewController: UIViewController {」と「override func viewDidLoad() {」の間にドラッグ＆ドロップする。

![Insert Label Outlet.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/connect1.jpg)


Labelの名前を入力する。（ここでは「serifu」と入力。）

![Input Label Name.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/connect2.jpg)

画面が表示されるときに実行されるメソッド「viewDidLoad」に下記の実装する。

```swift
override func viewDidLoad() {
   super.viewDidLoad()
   // この行を追加
   self.serifu.hidden = true
}
```

* Buttonを押したらLabelを表示する

Buttonを選択し、controlキーを押しながら「class ViewController: UIViewController {」とファイルの一番最後の閉じ括弧「}」の間にドラッグ＆ドロップする。

![Insert Button Action.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/buttonConnect.jpg)

Labelと同じくダイアログが表示されるので、connectionに「Action」を選択してAction名を入力する。（ここでは「buttonTapped」と入力。）


これで、ボタンが押されたときに実行されるメソッド「buttonTapped」が作成されたので、挙動を実装する。

```swift
@IBAction func buttonTapped(sender: AnyObject) {
    self.serifu.hidden = false
}
```

さらに、ボタンが繰り返し押された場合に、タップ毎に表示→非表示を繰り返すように処理を追加する。

```swift
@IBAction func buttonTapped(sender: AnyObject) {
   if self.serifu.hidden == true {
       self.serifu.hidden = false
   } else {
       self.serifu.hidden = true
   }
}
```

# 完成！

![Complete.](https://raw.githubusercontent.com/kubothink/SwiftTrial/master/doc/images/Complete.png)
