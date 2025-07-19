## 오브젝티브란?
오브젝티브는 게임 목표이자 목표의 달성 여부를 저장하는 객체이며 구조는 다음과 같습니다. <br>
<img width="374" height="322" alt="image" src="https://github.com/user-attachments/assets/0ecc78ac-33b2-4c14-af8f-208d0c181e5c" />

오브젝티브들은 Objective/Data 폴더 내의 DataAsset에 오브젝티브의 이름을 Key로 사용하여 인스턴스 형태로 저장되며, 해당 오브젝티브에 대한 Description, State, Progress Count, Complete Count에 대한 초기값들을 지정해 줄 수 있습니다. 여기서 Description은 인게임에서는 사용되지 않으며 다른 개발자를 위한 해당 오브젝티브의 간략한 설명을 적어주시면 됩니다. 

## 오브젝티브 사용법

### 오브젝티브 상태 변경 방법
Objective는 None, Standby, Complete, Fail, InProgress 총 5가지의 상태를 가지며 각 상태가 변화할 때 마다 델리게이트를 실행합니다. <br>
오브젝티브에 대한 상태 변경 방법은 다음과 같습니다.
- 서브시스템에 접근해 오브젝티브 상태 직접 변경
<img width="938" height="352" alt="image" src="https://github.com/user-attachments/assets/514241ff-c5db-4519-a5a0-5c2bdfbb1fd1" />

- 오브젝티브의 ProgressCount를 증가시켜 CompleteCount가 되었을 시 자동으로 Complete
<img width="708" height="273" alt="image" src="https://github.com/user-attachments/assets/ea41b726-ab8d-415d-a930-21b9dd1bc52a" />

* 이때 ProgressCount는 해당 오브젝티브가 InProgress 상태 일때에만 Count가 증가합니다.<br>

### 오브젝티브의 델리게이트 활용 방법
<img width="1000" height="95" alt="image" src="https://github.com/user-attachments/assets/51e702b0-f194-48ac-9dd3-c1eadc3f0215" />

오브젝티브는 두개의 델리게이트를 가지고 있습니다. 이 델리게이트들은 서브시스템을 통해 오브젝티브에 직접 접근하여 함수를 바인딩해 사용하거나, 쉬운 사용을 위한 ObjectiveHandler 컴포넌트를 사용할 수 있습니다.

사용예시:
- 직접 오브젝티브에 접근하여 함수 바인딩하는 방법
<img width="1253" height="722" alt="image" src="https://github.com/user-attachments/assets/47b17ec7-7915-4f70-8749-86a413d345cf" />

- 핸들러 컴포넌트를 사용하는 방법
1. 액터에 오브젝티브 핸들러 추가 (액터 컴포넌트) 
<img width="553" height="481" alt="image" src="https://github.com/user-attachments/assets/c7564075-ffb9-4096-adcc-d109a417b10c" />

2. 추가한 오브젝티브 핸들러 디테일에서 오브젝티브의 챕터와 이름 지정
<img width="560" height="450" alt="image" src="https://github.com/user-attachments/assets/bc1b1b5a-008c-46fb-98e1-a01c98e2bcd9" />

3. 오브젝티브 핸들러 디테일에서 사용할 이벤트 함수 추가
<img width="557" height="285" alt="image" src="https://github.com/user-attachments/assets/03d92399-47b8-43b9-8798-ff17a1085b41" />

4. 이벤트 함수에 내용 추가
<img width="696" height="237" alt="image" src="https://github.com/user-attachments/assets/afb78ea7-f2b5-4a45-bf56-c7a118d0d2d7" />

## 레벨 블루프린트에서 오브젝티브 상태 변경시 주의사항
오브젝티브는 GameInstance 뿐만 아니라 GameState도 현재 레벨에서 사용된 오브젝티브를 참조하고 있기 때문에 만약 레벨 블루 프린트의 BeginPlay에서 오브젝티브의 상태를 변경한다면 SetObjectiveStateDelayed 함수를 사용해야 합니다.

<img width="938" height="352" alt="image" src="https://github.com/user-attachments/assets/514241ff-c5db-4519-a5a0-5c2bdfbb1fd1" />