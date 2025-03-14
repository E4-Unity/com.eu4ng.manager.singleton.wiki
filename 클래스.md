## SingletonManager

어느 씬에서 시작하더라도 `SingletonManagerSettings.SingletonPrefabs`에 등록된 프리팹들을 씬에 존재하는 어떤 오브젝트들보다 가장 먼저 생성하기 위한 클래스입니다.

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
static void OnBeforeSceneLoaded()
{
    CreateGlobalSingletons();
}
```

## SingletonManagerSettings

`SingletonManager` 클래스에서 사용하기 위한 설정값을 담고 있는 스크립터블 오브젝트 클래스입니다.

## SingletonManagerSettingsProvider

`Edit > ProjectSettings > SingletonManager` 창을 통해 `SingletonManagerSettings`을 설정할 수 있도록 해줍니다.

## 클래스 다이어그램

![SingletonManager drawio](https://github.com/user-attachments/assets/2671524b-382f-417b-b586-ca68740d0cdb)
