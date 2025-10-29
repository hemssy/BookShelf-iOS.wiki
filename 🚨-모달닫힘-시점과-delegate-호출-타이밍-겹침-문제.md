## 코드 작성의도
책 상세정보 모달에서 "담기" 버튼 탭 시, 모달이 닫히고 담기완료 알럿이 뜸

## 발생한 버그
모달이 닫히고 알럿이 안뜸

```swift
    // 담기 버튼 탭 시 실행되는 함수
    @objc private func addBookTapped() {
        guard let book = book else { return }

        // 델리게이트를 통해 상위 뷰컨트롤러에 알림
        delegate?.didAddBook(book)

        // 모달 닫기
        dismiss(animated: true, completion: nil)
    }
```

## 버그 발생한 상황 설명
`BookDetailViewController.addBookTapped()`에서 delegate 호출 후에 바로 dismiss 하고 있고,
SearchViewController는 delegate에서 present(alert) 를 하고있다.


## 일단 해결방법부터 보면..
```swift
@objc private func addBookTapped() {
    guard let book = book else { return }

    // 모달을 닫은 뒤에 delegate 실행
    dismiss(animated: true) {
        self.delegate?.didAddBook(book)
    }
}
```

DetailVC에서 모달을 완전히 내리고(completion)나서, delegate를 호출하는 방식으로 해결했다.

delegate->dismiss 순서로 문제가 생긴거고,
dismiss->delegate 순서로 바꿔서 해결!


**해당 버그는 이번 과제에서 처음만난게 아니라 이전 과제들에서도 모달+알럿 로직을 구현할 때 여러 번 봤었다.**

## 왜 이런 버그가 발생했을까?

iOS에서 `present(_:animated:)`는 현재 최상단의 뷰컨트롤러가 다른 뷰를 올리는 구조이다.

지금 흐름은 모달(DetailVC)이 떠 있는 동안, 하단에 있는 SearchVC가 알럿을 띄우고 하는 상황이다.
BookDetailViewController 안에서 바로 `delegate?.didAddBook(book)`를 호출해서 SearchVC가 alert를 올리려고 하는 순간에, BookDetailViewController는 동시에 dismiss 중 인 것이다.

그러면 누가 알럿을 올려야 할까?

알럿은 화면에 보여지고 있는 컨트롤러가 올리는게 가장 안전하다.
지금 상황에서 보면, DetailVC는 담기를 트리거만 하고, 실제 UI(알럿 띄우기)는 SearchVC가 책임지는게 맞다.
근데 여기서, SearchVC가 알럿을 띄우는 순간에 최상단에 있어야한다. 그래서 dismiss 완료 후에 delegate를 호출해야 한다.

## present, dismiss는 메인 스레드에서 실행하자

present 와 dismiss는 메인 스레드에서 실행되어야 한다.
유저 탭 이벤트는 기본적으로 메인 스레드에서 발생하지만, dismiss 완료 콜백(completion) 안에서 다음 UI 작업을 이어붙이는 패턴이 가장 안전하다.
