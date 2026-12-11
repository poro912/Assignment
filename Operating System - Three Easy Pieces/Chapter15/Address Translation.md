<h1> 주소 변환 Address Translation </h1>

<h2> Index </h2>

- [용어](#용어)
- [서론](#서론)
- [sub-title](#sub-title)
	- [function\_name](#function_name)
- [**Parametters**](#parametters)
- [**Return Value**](#return-value)

## 용어

| 용어 | 정의 |
| :--- | :--- |
| **TLB (Translation Lookaside Buffer)** | 주소 변환 속도를 높이고 메모리 접근 횟수를 줄이기 위해, 최근 사용한 가상 페이지 번호와 물리 프레임 번호 매핑을 저장하는 고속 캐시 |
| **TLB Flush** | 문맥 교환(프로세스 전환) 등으로 주소 공간이 바뀔 때, 이전 프로세스의 잘못된 매핑 참조를 막기 위해 TLB 항목을 비우거나 무효화하는 과정(ASID/PCID 사용 시 일부 생략 가능) |
| **PCB (Process Control Block)** | 프로세스를 관리하고 제어하기 위해 프로세스 상태, PID, 레지스터 값, 메모리·I/O 정보 등을 저장하는 커널 내 자료구조 |
| **Context Switching** | CPU가 현재 실행 중인 프로세스의 상태(레지스터 등)를 PCB에 저장하고, 다음 실행할 프로세스의 저장된 상태를 복구해 실행 흐름을 전환하는 작업 |
| **Multi-Level Page Table** | 단일 선형 페이지 테이블의 메모리 낭비와 큰 연속 공간 할당 문제를 줄이기 위해, 페이지 테이블을 계층(트리) 구조로 나누어 필요한 부분만 할당하는 방식 |
| **PDE (Page Directory Entry)** | 다단계 페이지 테이블에서 페이지 디렉터리를 구성하는 항목으로, 하위 페이지 테이블의 물리적 위치와 유효 비트(Valid) 등의 제어 정보를 저장 |
| **objdump** | GNU 바이너리 유틸리티(binutils)의 명령어로, 실행 파일·오브젝트 파일·라이브러리의 섹션 정보, 심볼, 역어셈블리 코드 등을 출력하는 분석 도구 |
| **드라이버 · 소프트웨어 측 지원<br>(Hardware / Driver Support, SW -> HW)** | OS와 디바이스 드라이버가 CPU, 메모리, NIC, I/O 장치 등 물리 자원을 인식·제어하고 추상화하여 상위 계층에 안전하고 일관된 인터페이스로 제공하는 기능 |
| **아키텍처 · 하드웨어 측 지원<br>(Architectural Support for OS, HW -> SW)** | 인터럽트, 특권 모드, MMU, 원자적 명령어 등 복잡한 제어·보호·연산 기능을 하드웨어 수준에서 지원해 OS 구현을 단순화하고 성능을 높이는 구조 |
| **otool (object tool)** | macOS(Darwin) 환경에서 Mach-O 실행 파일, 오브젝트 파일, 공유 라이브러리의 헤더, 섹션, 디스어셈블리 등 내부 구조를 확인하는 분석 도구 |
| **커널 모드 (Kernel Mode)** | CPU가 모든 명령어를 실행하고 메모리·장치 등 시스템 전체 자원에 직접 접근할 수 있는 특권 실행 모드(Supervisor / Privileged Mode) |
| **사용자 모드 (User Mode)** | 일반 응용 프로그램이 실행되는 제한된 모드로, 하드웨어나 핵심 커널 자원에 직접 접근하지 못하며 시스템 콜 등을 통해서만 커널 기능을 요청 |
| **프로세서 상태 워드 (PSW, Processor Status Word)** | 현재 CPU의 실행 상태를 나타내는 레지스터로, 조건 플래그(Zero, Carry, Sign 등), 인터럽트 마스크, 실행 모드(커널/사용자) 비트 등을 포함 |
| **베이스 레지스터 (Base Register)** | 프로세스가 적재된 물리 메모리의 시작 주소를 저장하는 레지스터로, 논리 주소에 더해 실제 물리 주소를 계산하는 기준점 역할 |
| **바운드 레지스터 (Bound Register)** | 프로세스가 접근할 수 있는 주소 범위(크기 또는 한계 주소)를 저장하는 레지스터로, 할당된 영역을 벗어난 잘못된 메모리 접근을 차단 |
| **PC (Program Counter)** | CPU가 다음에 실행할 명령어의 메모리 주소를 보관하는 레지스터(일반적으로 명령어 인출 후 다음 명령어 주소로 갱신) |
| **로더 (Loader)** | 디스크에 저장된 실행 파일을 메모리로 적재하고, 재배치(Relocation) 및 심볼 연결·초기화를 수행해 실행 가능한 상태로 준비하는 시스템 프로그램 |
| **MMU (Memory Management Unit)** | CPU가 생성한 가상(논리) 주소를 실제 물리 주소로 변환하고, 페이지 권한 검사 및 메모리 보호를 수행하는 하드웨어 장치 |


## 서론

## sub-title

### function_name

[function]
**Parametters**
-----------

**Return Value**
------------

**Description**



https://velog.io/@junttang/OS-2.6-MV-6-Multi-Level-Page-Tables