## Context API에 대해

Context API는 종종 Redux나 Mobx같은 "상태 관리 도구"들과 비교된다.

상태 관리로 정의될 수 있기 위해선,
* 초기 값을 저장할 수 있고,
* 현재 값을 읽을 수 있으며,
* 값을 업데이트할 수 있어야
한다.

하지만 Context API를 공부하고 사용해본 결과, 그저 값을 애플리케이션 전반에서 사용할 수 있게 하는 도구에 가까웠다.  
(그것도 context tree안에 한해서..)  
때문에 **단순 props drilling을 피하기 위해서**라면, Redux나 Mobx보다 가볍고 빠른 Context API를 사용하는 것이 적합하다.

## context 구현 (feat. useReducer)

Context API로 상태 관리를 하기 위해 useState나 useReducer같은 hook이 필요했다.  
둘 중 useReducer를 사용하기로 했는데, *component와 logic을 분리*하는 것이 깔끔해보였다.


필요한 context는 우선 **1) todos 2) dispatcher 3) nextId** 3개로 추렸다.  
하나로 합치지 않는 이유는 사용하지 않는 곳에서 의도치않게 re-rendering 되는 것을 방지하기 위해서다.

### todos
todos에 있는 item은 **id, description, isDone, createdAt, updatedAt**으로 구성했다.  
(createdAt과 updatedAt은 추후 수정과 정렬을 위해 미리 준비해뒀다.)

### dispatcher
useReducer의 return으로 나오는 dispath를 context로 넘겨주면, 필요한 곳에서 가져다 쓴다.  
create component와 item toggle & remove에 사용된다.

### nextId
item을 생성했을 때, nextId를 어떻게 할 지에 대한 방법은 2가지 정도 떠올랐다.
1. reducer가 알아서 id를 넣어주고 최신화하는 방법
2. create component가 직접 id를 넣어주고 nextId를 최신화하는 방법

코드 맥락 상 1번이 자연스럽지만, 우선 context를 많이 써보자는 의미로 2번의 방법을 선택했다.  
(변덕스럽게 바꿀 수도 있다..)