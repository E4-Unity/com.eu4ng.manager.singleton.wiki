## MonoSingleton

### 설명

`MonoBehaviour`를 상속받은 제네릭 싱글톤 클래스입니다.

게임 시작 후 종료 시까지 파괴되지 않고 단 하나의 오브젝트를 사용하고 싶은 경우에는 SingletonManagerSettings에 등록하면 됩니다.
특정 씬에 수동으로 배치되거나 생성된 경우에는 해당 씬이 파괴될 때 같이 파괴됩니다.

또한, `Instance` 프로퍼티 호출 시 초기화 완료 상태를 보장합니다.
해당 싱글톤 클래스의 초기화 관련 코드는 `OnInitialize()`에서 작성하시면 됩니다.

### 프로퍼티

- Instance
- IsInitialized

### 재정의 메서드

- OnInitialize

### 클래스 다이어그램

![MonoSingleton drawio](https://github.com/user-attachments/assets/ebaa752c-a9dc-4896-9687-67d43fd75e04)
