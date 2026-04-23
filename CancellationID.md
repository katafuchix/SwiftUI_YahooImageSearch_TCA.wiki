SwiftというよりTCA固有の概念で、正式には CancellationID と呼ばれます。
TCAの Effect には .cancellable(id:) と .cancel(id:) というAPIがあり、このIDに使える型は Hashable に準拠していれば何でもOKです。

```
// String でもOK
.cancellable(id: "debounce", cancelInFlight: true)

// enumでもOK（本来はこれが推奨だったがMainActor問題で使えないケースがある）
private enum CancelID { case debounce }
.cancellable(id: CancelID.debounce, cancelInFlight: true)

// 今回はenumがMainActor問題を起こすのでStringで代用している
private static let debounceID = "debounce"
.cancellable(id: Self.debounceID, cancelInFlight: true)
```


- .cancellable(id:) で登録して .cancel(id:) でキャンセルします。

```
// ① このEffectを "debounce" というIDで登録する
return .run { send in
    try await Task.sleep(for: .milliseconds(500))
    await send(.searchButtonTapped)
}
.cancellable(id: Self.debounceID, cancelInFlight: true)

// ② 同じIDを指定してキャンセルする
return .cancel(id: Self.debounceID)
```

流れとしては

```
「ダ」入力 → .run を debounceID で登録
「ッ」入力 → 同じ debounceID で新しい .run を登録
            → cancelInFlight: true なので前の .run が自動キャンセル
「ク」入力 → 同じ debounceID で新しい .run を登録
            → 前の .run が自動キャンセル
3文字未満に戻る → .cancel(id: debounceID) で明示的にキャンセル
```

同じIDを .cancellable と .cancel の両方に指定することで紐付けが成立しています！