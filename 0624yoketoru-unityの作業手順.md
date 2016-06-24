# プロジェクトの作成
- Unityを起動
- 必要ならログイン
- [NEW]で新しいプロジェクトを作成
- yoketoru-unityという名前で、3Dで[Create project]を選択
- しばらく待つ


# タイトルシーンを作成
- [Hierarchy]ビューから[Create]>[UI]>[Text]を選択
- [Text]を選択
- [Alt]キーを押しながら[Rect Transform]の左上の[top left]と書いてある資格の場所をクリックして、左上の場所をクリック
- [Text]欄を[Title]に書き換える
- [File]>[Save Scene]メニュー選択
- 名前を[Title]で保存
- [Project]ビューから[Create]>[Folder]
- 名前を[Scenes]にする
- [Title]シーンをドラッグして、[Scenes]フォルダーにドロップ

# 新しいの作り方
- [File]>[New Scene]メニューを選択
- 以下、同じことをして、Game, GameOver, Clearのシーンを作成して、[Project]ビューの[Scenes]フォルダーにすべて入れる

# シーンの切り替え
- シーンをプロジェクトに登録
- [File]>[Build Settings...]メニューを選択
- [Project]ビューの[Scenes]フォルダー内の4つのシーンを選択
- 選択したシーンをドラッグして、[Scenes in Build]欄にドロップ
- Titleを一番上に移動
- [Build Settings]ウィンドウを閉じる


# シーンを切り替えるスクリプトの作成
- スクリプトを実行するためには、何らかのゲームオブジェクトにアタッチ（追加）する必要がある
- ゲーム管理のようなシステム的なスクリプトを動かすためには、そのための空のゲームオブジェクトを作って、そこにスクリプトをアタッチすることが多い
- [Hierarchy]ビューの[Create]>[Create Empty]で、空のゲームオブジェクトを作成
- 名前を[Manager]とする
- [Hierarchy]ビューの[Manager]をクリックして選択
- [Inspector]ビューの[Add Component]>[New Script]を選択
- [Title Manager]という名前にして、[Create and add]を押す
- [Project]ビューの[Create]>[Folder]を選択
- 作成したフォルダーの名前を[Scripts]にする
- 作成された[TitleManager]をドラッグして、[Scripts]フォルダーにドロップ
- [TitleManager]をダブルクリックしてエディターで開く(しばらくかかる)
- エラーが表示されたら、エラーウィンドウを閉じてから、一度エディターを閉じて、同じ操作をして再度開く

## コードを書く
- タイトル画面用のスクリプトの例
```
using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;

public class TitleManager : MonoBehaviour {

	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {
		if (Input.GetMouseButtonDown(0)) {
			SceneManager.LoadScene ("Game");
		}
	}
}
```
同様にして、Game, GameOver, Clearシーンにも、遷移を実装する。

