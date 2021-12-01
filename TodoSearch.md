## debounce
키워드 타이핑 중 발생하는 불필요한 re-rendering을 막기 위해 debounce를 사용했다.  
debounce는 lodash나 underscore같은 패키지를 사용하지 않고 직접 구현해봤다.  

## search context 추가
검색결과가 `<TodoList>`에 반영되도록 하기 위해, `search`와 `setSearch`를 전달하는 context를 추가했다.  
`<TodoSearch>`는 `setSearch`를 통해 `search`를 수정하고, `<TodoList>`는 이를 가져다 `todos`와 비교해서 결과를 보여주도록 했다.  

처음엔 `<TodoSearch>`가 직접 filter하고, `search`에 id list를 담았다.  
하지만 결과값이 클 경우 `search`가 불필요하게 커질 수 있고, 맥락 상 `<TodoList>`가 filter하는 것이 자연스럽기 때문에  
`<TodoSearch>`는 `search`에 keyword만 담고, `<TodoList>`가 이를 가지고 filter하는 형태로 구현했다.  

추가로 keyword가 영어일 경우, 대소문자를 구분하지 않도록 구현했다.

## 전체 list를 보여주는 시점
검색이 끝나고 다시 전체 list가 나타나야하는 시점은 2개였다.
1. `search`가 비어있는 경우
2. `<TodoSearch>`의 `input`이 닫혀있는 경우

1번은 `&&`를 이용해 해결했고, 2번은 `useEffect`에 `input`의 open여부를 dependency로 넣음으로서 해결했다.