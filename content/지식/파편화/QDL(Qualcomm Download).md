*퀄컴 기기가 지원하는 Crash Dump 모드에 진입하면 PC에서 Sahara 프로토콜을 이용해 메모리 데이터를 수신할 수 있습니다.*
## QDL의 역할 미리보기
*QDL은 포팅 대상 기기로부터 개발 PC가 메모리를 수신할 수 있도록 도와줍니다.*
예를 들어 포팅 대상 기기에서 다음과 같은 모드에 진입합니다.

> [!example]
> 1. Kernel 및 시스템 정지
> 2. Crash Dump 모드 진입
> 3. Sahara Memory Debug

위 상황이라면 QDL은 개발 PC에서 다음을 진행할 수 있도록 해주는 것입니다.

> [!example]
> 1. 포팅 대상 기기로부터 QDL 메모리 수신(PC 측)
> 2. 수신한 RAM Dump 파일 분석 가능해짐.

___
#지식 #kernel 