## 상황 및 문제 설명

효율적인 프로젝트 진행을 위해 프로젝트의 시작에 앞서 프로젝트 전반의 기술스택을 선정한다.

## 옵션
- Jetpack Compose vs XML
- Flow vs LiveData
- hilt vs koin
- coroutine vs Rxjava

## 선택한 옵션 및 결과
### 선택한 옵션
- Jetpack Compose
- Flow

### 각 옵션의 장단점
- Jetpack Compose 장점
  - 작성하는 코드를 Kotlin과 XML로 나누지 않고 순수 Kotlin으로만 작성하기 때문에 보다 쉽고 간단하게 유지관리할 수 있다.
  - 선언적 API를 통해 Compose가 나머지를 알아서 다 처리하므로 개발자는 UI를 설명하기만 하면 된다. ‘어떻게’ UI를 구성해야 하는지 모두 명령해야 했던 이전과는 달리, 개발자는 Compose에게 ‘무엇을’ 구성할지만 전달하면 된다.
  - Fragment를 사용할 필요가 없이 Composable 함수 호출로 View를 바꿀 수 있다. 이로 인해 Fragment의 생명주기를 고려할 필요가 없어진다.

- Jetpack Compose 단점
  - XML에 비해 참고할 자료와 오픈소스가 적다.
  - State 관리가 까다롭고, 부수효과가 발생할 여지가 있다.

- Flow 장점
  - 순수 Kotlin 라이브러리이기 때문에 순수 java/kotlin을 사용해야하는 Domain Layer에 적합하다.
  - Coroutine으로 비동기 데이터 스트림을 처리할 수 있기 때문에 LiveData보다 향상된 성능으로 사용할 수 있고, Data Layer에서 사용할 수 있다. 

- Flow 단점
  - 생명주기를 알지 못하기 때문에 repeatOnLifecycle과 같은 추가 처리가 필요하다. 