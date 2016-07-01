- Unityを起動
- アップデートは不要。更新ウィンドウは閉じてよい
- Projectsからyoketoru-unityを選択して、プロジェクトを開く


# プレイヤーの作成
プレイヤーを作成する。

- Unityでは、キャラクターやカメラ、ライトなど、ゲームに登場するすべてのものは「GameObject」である
- GameObjectに、制御するのに必要な機能を、Componentというもので追加していく
- スクリプトもComponent
- 動くものには、[Physics(物理制御)]>[Rigidbody(剛体)]を追加する
- 物理挙動を活用するには、移動は「座標(transform, position)」ではなく、「速度(rigidbody, velocity)」で制御するとよい

## ゲームオブジェクトの作成
- [Hierarchy]>[Create]>[3D Object]>[Sphere]を選択して球を作成
- [Inspector]ビューの[Transform]の[Position]をすべて0にする
- [Hierarchy]ビューから[Main Camera]を選択して、[Transform]の[Position]の[Y]を0にする
- [Hierarchy]ビューの[Sphere]の名前を[Player]に変更
- [Inspector]ビューの[Add Component]>[Physics]>[Rigidbody]を入れる
- [Inspector]ビューの[Rigidbody]欄の[Use Gravity]のチェックをはずして、重力を解除

## スクリプトの作成
C＃と同じように、マウスの座標にプレイヤーを移動させる。

- プレイヤーの位置を、マウスの座標に設定すればよい。
  - (マウスの座標-プレイヤーの座標) = マウスの座標への距離
  - 相手の座標から、自分の座標を引くと、相手の座標までのベクトル(距離)が求まる
  - マウスの座標までの距離を、速度に入れれば、そこにプレイヤーが移動する
  - 速度を、GameObjectに足す処理は、Unityが自動的にやるので、われわれは速度を設定するだけでよい
- [Hierarchy]から[Player]を選択
- [Inspector]の[Add Component]>[New Script]を選択して、名前を[Player]で作成
- [Player]スクリプトをドラッグして、[Scripts]フォルダーにドロップ
- [Player]をダブルクリックしてMonoDevelopを開く
- [Player.cs]タブをクリックして、Playerスクリプトに切り替える

### Rigidbodyを制御できるようにする
- 速度を設定したい
- 速度は、Rigidbodyのvelocityプロパティで制御する
- プレイヤーに割り当てたRigidbodyコンポーネントを取り出す

上記をやるのが以下の手順。
- Player.csのクラス内に、Rigidbodyのインスタンスを入れるための変数rbを宣言
```
	private Rigidbody rb = null;
```
- 自分に付けられているRigidbodyを開始時(Start())に取り出す
```
	void Start () {
		rb = GetComponent<Rigidbody> ();
	}
```

### マウスの座標を取得
マウスの座標を仮に表示してみる。

- 通常の更新処理はUpdate()に書くが、物理挙動の場合は別のループで制御されるので、FixedUpdate()を使う
- マウスの座標は、 Input.mousePosition で取得できる
- Debug.Log()で、指定の変数や文字列を、コンソールに出力できる
```
	// 物理挙動の更新処理
	void FixedUpdate () {
		Debug.Log (Input.mousePosition);
	}
```
- 画面左下を0,0とした時の、マウスのピクセル座標が求まる
- 上記を3Dに置き換える必要がある = 2D座標を 3Dの座標に変換する
- マウス座標はXとYのみ。奥行きが必要=Z=カメラからマウスがどのぐらい奥にあるのかを指定する距離
- 今回は、カメラから見て、PlayerのZ座標がその値
- PlayerのZ-カメラのZ
- 「unity3d マウス座標 3D」をキーワードに検索すると、それらしい情報が得られる

続く





- 

