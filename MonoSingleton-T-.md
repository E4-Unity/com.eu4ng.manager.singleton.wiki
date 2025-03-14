## MonoSingleton<T>

MonoBehaviour를 상속받은 제네릭 싱글톤 클래스입니다.

게임 시작 후 종료 시까지 파괴되지 않고 단 하나의 오브젝트를 사용하고 싶은 경우에는 SingletonManagerSettings에 등록하면 됩니다.
특정 씬에 수동으로 배치되거나 생성된 경우에는 해당 씬이 파괴될 때 같이 파괴됩니다. 