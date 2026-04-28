TCAの TestStore は send と receive のクロージャの中で 
期待するStateを書くだけで自動的にアサーションしてくれます。

```
await store.send(.searchButtonTapped) {
    // ここに書いた値と実際のStateが違ったら自動でテスト失敗
    $0.isLoading = true
    $0.hasSearched = false
}
```

これが実質 XCTAssertEqual(store.state.isLoading, true) と同じ意味です。
ただし今回のテストで1箇所だけ #expect を使っています：

```
swift
// isButtonEnabledはcomputedPropertyなのでStateに含まれない
// sendのクロージャでは検証できないので#expectで別途確認している
#expect(store.state.isButtonEnabled == true)
```

isButtonEnabled は var isButtonEnabled: Bool { searchText.count >= 3 } という computed property なので send のクロージャには書けません。
こういう場合だけ #expect（または XCTAssertTrue）を使います。

|検証したいもの | 使うもの|
|--|--|
|Actionを送った後のStateの変化|send / receive のクロージャ|
|computed propertyや追加の検証|#expect / XCTAssertTrue|



