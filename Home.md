## 개요

싱글톤 클래스 관리를 위한 유니티 패키지입니다.

## 설치 방법

- [Git URL을 통한 설치 - Unity 매뉴얼](https://docs.unity3d.com/kr/2021.3/Manual/upm-ui-giturl.html)
- [Git 종속성 - Unity 매뉴얼](https://docs.unity3d.com/kr/2021.3/Manual/upm-git.html)

```
https://github.com/E4-Unity/com.eu4ng.manager.singleton.git?path=/package#v0.2.0
```

## 주요 기능

- `Singleton`: 제네릭 싱글톤 클래스
- `MonoSingleton`: `MonoBehaviour`를 상속받은 제네릭 싱글톤 클래스
- `DeveloperSettings`: 제네릭 싱글톤 스크립터블 오브젝트
- `SingletonManager`: 어느 씬에서 시작하더라도 `SingletonManagerSettings`에 등록된 프리팹들을 씬에 존재하는 어떤 오브젝트들보다 가장 먼저 생성합니다.

## Project Settings
- Edit > ProjectSettings > SingletonManager
- Resources/DeveloperSettings/SingletonManagerSettings.asset

![image](https://github.com/user-attachments/assets/828af6f7-a2ec-435f-ab85-3b0abc1f4f75)

## 로그 활성화 방법

- ProjectSettings > Player > Script Compilation > Scripting Define Symbols: `LOG_SINGLETONMANAGER`

![image](https://github.com/user-attachments/assets/33de980b-b1b8-43b6-976f-3165dac9cfa9)
