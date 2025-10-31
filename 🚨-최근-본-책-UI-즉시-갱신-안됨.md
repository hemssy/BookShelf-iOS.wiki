## 코드 작성의도

사용자가 책 상세 모달을 열면 해당 책 정보를 '최근 본 책' 리스트에 저장하고,
홈 화면의 '최근 본 책' 섹션에서 표시되는 걸 구현하려고 함

## 발생한 버그

최근 본 책이 유저디폴트에 저장은 되는데, 홈 화면의 UI가 즉시 갱신이 안되고,
모달을 닫고나서 다른 탭 갔다가 다시 돌아와야 UI 업데이트가 되어있음

```swift
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    saveRecentBook()
}
```

## 버그 발생한 상황 설명

검색 결과->책 상세 모달->닫기 흐름에서 데이터는 잘 저장되었지만, 홈화면(SearchViewController)는 그 사실을 모름.

즉, 두 화면 사이의 데이터 변경 알림이 없어서 tableView.reloadData()가 호출되지 않는 상황이었다.

## 일단 해결방법부터 보면..

이전 팀프로젝트에서 이런 버그가 발생했었기 때문에 `NotificationCenter`를 사용해야 된다는 생각이 들었다.

```swift
// BookDetailViewController.swift 안에 viewWillDisappear 추가


override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    NotificationCenter.default.post(name: NSNotification.Name("RecentBooksUpdated"), object: nil)
}
```

```swift
// SearchViewController.swift 안에서 알림받고, tableView.reloadData 실행하는 함수 추가


NotificationCenter.default.addObserver(
    self,
    selector: #selector(handleRecentBooksUpdated),
    name: NSNotification.Name("RecentBooksUpdated"),
    object: nil
)

@objc private func handleRecentBooksUpdated() {
    loadRecentBooks()
    tableView.reloadData()
}

```

상세 모달이 닫힐 때(viewWillDisappear) 최근 본 책 갱신 알림 보내고 -> 홈화면에서 그 알림을 받아서 -> loadRecentBooks 함수가 `reloadData()` 실행

## 해당 버그와 동일하게 해결한 다른 버그

[🚨 코어데이터 저장 후 UI 즉시 갱신 안됨](https://github.com/hemssy/BookShelf-iOS/pull/33)