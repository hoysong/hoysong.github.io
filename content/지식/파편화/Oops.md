*Oops는 리눅스 커널이 비정상적인 동작을 감지했을 때 발생시키는 오류 보고입니다.*

> [!list] 대표적인 발생 원인
> - NULL 포인터 역참조
> - 잘못된 메모리 주소 접근
> - 커널 드라이버의 버그
> - 허용되지 않은 메모리 접근
> - 처리할 수 없는 CPU 예외

Oops가 발생하면 커널은 오류를 발생한 위치, CPU 레지스터 상태, 함수 호출 경로(Call Trace) 등의 정보를 출력합니다.

> [!example] 다음은 가상의 로그입니다.
> ```
> Unable to handle kernel NULL pointer dereference
> Internal error: Oops
> 
> PC is at example_driver_init+0x24
> LR is at platform_probe+0x68
> 
> Call trace:
>   example_driver_init
>   platform_probe
>   really_probe
>   driver_probe_device
> ```

함수 호출 경로를 역추적하여 어느 드라이버의 어떤 함수에 문제가 발생하였는지 조사할 수 있습니다.
Oops 발생 정도로 시스템이 동작할 수는 있지만, 정상적인 상태가 보장되는 것은 아닙니다.
또한 설정이나 오류 발생 상황에 다라 [[Kernel Panic]]으로 이어질 수 있습니다.

___
관련 문서: [[Ramoops]]
#조사요망