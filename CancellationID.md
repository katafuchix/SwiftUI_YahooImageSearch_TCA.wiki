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