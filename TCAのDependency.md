- Protocol

```
// Protocolで書くと
protocol ImageSearchProtocol {
    func search(_ query: String, page: Int) async throws -> [ImageData]
}

// 本番用
class ImageSearchClient: ImageSearchProtocol {
    func search(...) { /* 本物の通信 */ }
}

// テスト用
class MockImageSearchClient: ImageSearchProtocol {
    func search(...) { /* ダミーデータ */ }
}
```

- TCAのDependency

```
// TCAのDependencyで書くと
struct ImageSearchClient {
    var search: (_ query: String, _ page: Int) async throws -> [ImageData]
}

// 本番用
static let liveValue = ImageSearchClient(search: { /* 本物の通信 */ })

// テスト用
static let testValue = ImageSearchClient(search: { _, _ in [] })
```

Protocolは「クラスや構造体に準拠させる」のに対して、TCAのDependencyは「関数をプロパティとして差し替える」だけなので、モックを作るのにわざわざ新しいクラスを定義しなくていいのがメリットです。