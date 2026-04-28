Binding(get:set:) はSwiftUIの機能で、読み取りと書き込みを自分でカスタマイズしたBindingを作るものです。

```
Binding(
    get: { store.isShowingDetail },      // 読み取り：Stateから値を取得
    set: { if !$0 { store.send(.detailDismissed) } }  // 書き込み：Actionを発火
)
```

通常の @State なら $isShowingDetail と書くだけで自動でBindingが作られますが、
TCAの場合はStateの変更を必ずActionを通して行う必要があるので、set の中で store.send() を呼んでいます。

selectedImage も同じです：

```
Binding(
    get: { store.selectedImage },                          // Stateから読む
    set: { store.send(.selectedImageChanged($0)) }         // Actionで書く
)
```

計算プロパティというより**「読み書きの処理をカスタマイズしたBinding」**という方が正確です。
TCAでSwiftUIの双方向バインディングが必要なときの定番パターンです！



### getが呼ばれるタイミング
Viewが描画されるとき
store.isShowingDetail が変わって再描画されるとき

### setが呼ばれるタイミング
fullScreenCover が閉じられたとき（isPresented が true → false になるとき）

- 流れとしては：

```
画像タップ
→ store.send(.imageTapped)
→ State.isShowingDetail = true
→ get が呼ばれて true を返す
→ fullScreenCover が開く

✕ボタンで閉じる
→ set が呼ばれて false が渡ってくる
→ store.send(.detailDismissed)
→ State.isShowingDetail = false
→ get が呼ばれて false を返す
→ fullScreenCover が閉じる
```

get と set は全く別のタイミングで独立して動きます！