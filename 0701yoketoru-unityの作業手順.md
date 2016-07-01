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





