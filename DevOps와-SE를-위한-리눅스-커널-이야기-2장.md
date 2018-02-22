# 2장 top을 통해 살펴보는 프로세스 정보들
> 시스템의 전반적인 상태를 빠르게 파악 할 수 있는 명령 top에 대해서 알아보자

## 2.1 시스템의 상태 살피기
```bash
[ec2-user@ip-172-31-0-146 ~]$ top -b
top - 11:56:43 up 16 days,  7:37,  1 user,  load average: 0.00, 0.00, 0.00
Tasks:  73 total,   1 running,  72 sleeping,   0 stopped,   0 zombie
Cpu(s):  0.0%us,  0.0%sy,  0.0%ni,100.0%id,  0.0%wa,  0.0%hi,  0.0%si,  0.0%st
Mem:    501220k total,   420568k used,    80652k free,   141304k buffers
Swap:        0k total,        0k used,        0k free,   205648k cached
```
- -b옵션을 하면 순간 캡쳐로 정보 log를 찍어줌(없으면 3초마다 업데이트 됨)
- 시스템이 구동한지 16일 됨
- 이 서버에 로그인 한 user 수 , load Average는 어느 정도인 가 알려줌
- 구동중인 프로세스 갯수(tasks) 73개 동작중
- cpu, memory, swap 메모리 사용량에 대해서 알려줌
- swap 메모리 사용여부는 시스템의 상태에 영향을 많이 끼침

```bash
  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND
12255 ec2-user  20   0 15296 2184 1908 R  0.3  0.4   0:00.21 top
    1 root      20   0 19648 2520 2192 S  0.0  0.5   0:01.99 init
    2 root      20   0     0    0    0 S  0.0  0.0   0:00.00 kthreadd
    3 root      20   0     0    0    0 S  0.0  0.0   0:01.00 ksoftirqd/0
    4 root      20   0     0    0    0 S  0.0  0.0   0:00.00 kworker/0:0
    5 root       0 -20     0    0    0 S  0.0  0.0   0:00.00 kworker/0:0H
    6 root      20   0     0    0    0 S  0.0  0.0   0:02.74 kworker/u30:0
```
- PID, 메모리 사용률, 상태, CPU 점유 시간을 나타냄
- PR은 프로세스의 실행 우선 순위을 나타냄
- NI는 PR의 조정값 PR+NI => 실제 PR값으로 결정
- VIRT, RES, SHR 를 통해서 프로세스가 사용하는 메모리 양을 알 수 있
- S는 프로세스의 상태를 나타냄 => CPU를 사용하면서 작업중 / I/O를 기다리는 중 / 유휴 상태

## 2.2 VIRT, RES, SHR
- VIRT 는 task가 사용하고 있는 가상 메모리의 전체 양
- RES 는 task가 사용하고 있는 물리 메모리 전체 양
- SHR 다른 프로세스와 공유하고 있는 메모리 양

![diagram](https://techtalk.intersec.com/wp-content/uploads/2013/07/Memory-Types.png)

1. VIRT는 가상 메모리 여서 커도 상관없음
2. RES가 실제 물리 메모리여서 메모리 점유율이 이걸로 결정

## 2.3 VIRT와 RES 그리고 Memory Commit의 개념
- 프로세스가 커널로 부터 사용예약을 한 메모리가 VIRT(가상메모리)
- 프로세스가 1GB의 메모리 요청 => 커널은 가상의 메모리 주소를 전달(실제 메모리를 할당 하지 않는다) Memory commit 이라 부름
- 프로세스가 할당받은 메모리 영역에 쓰기 작업을 하면 그제서야 커널이 실제 물리 메모리에 가상 메모리 공간을 매핑함 => page Table이라 부름
- 실제 메모리 공간(RES)가 가득차면 swap 을 사용 혹은 OOM으로 프로세스를 죽이는 방법 으로 메모리 확보

### Memory commit 같은 기술을 쓰는 이유는 무엇일까?
1. fork() 같은 시스템 콜을 사용하면 실행중인 프로세스를 복제함
1. 보통 이런 시스템 콜은 exec() 콜로 다른 프로세스로 변하는데 이때 메모리 영역의 대부분이 필요가 없어짐 => 굳이 실제 메모리에 다 올릴 일이 없다
1. COW(Copy-On-Write) 기법은 Memory commit 덕분에 쓰기작업을 시작할때 메모리 할당을 시작해서 효율적

vm.overcommit_memory 라는 파라매터를 통해서 할당되는 메모리양을 제어

## 2.4 프로세스 상태 보기
> S를 통해서 프로세스의 현재 상태를 알 수 있음

```bash
       w: S  --  Process Status
          The status of the task which can be one of:
             'D' = uninterruptible sleep
             'R' = running
             'S' = sleeping
             'T' = traced or stopped
             'Z' = zombie
```
- 'D' uniterruptible sleep 상태로 디스크 혹은 네트워크 I/O 를 대기하고 있는 프로세스를 말함 => 대기하는 동안 run 큐 에서 빠져서 wait 큐에 들어감
- 'R' running 실행 중인 프로세스(실제로 CPU를 소모중인것)
- 'S' sleeping wait 큐 이지만 D라는 다르게 요청하면 즉시 사용가능
- 'T' traced or stopped 프로세스의 시스템 콜을 추적하고 있는 중 => 자주못봄
- 'Z' zombie 부모 프로세스가 죽은 자식 프로세스 (좀비)

![process](https://idea.popcount.org/2012-12-11-linux-process-states/76a49594323247f21c9b3a69945445ee.svg)

D,S, 등은 이벤트가 완료되면 W로 바뀜

좀비 프로세스 만들어지는 순서
1. fork를 통해 자식 프로세스 생성(모든 프로세스(자식)는 fork()를 통해서 만들어짐)
1. Running 완료후 종료 => 부모에게 알림
1. 그러나 부모가 비정삭적인 동작으로 먼저 죽음
1. 자식 프로세스는 죽음을 알려줄 곳 없음 => 부모가 체크하지 못해 프로세스 테이블을 채우고 있음(시스템의 리소는 차지 하지 않음)
- **문제점**: PID를 계속 점유하여 쌓이다가 PID 고갈로 프로세스를 할당하지 못하는 경우가 발생

## 2.5 프로세스의 우선순위
> PR 과 NI를 통해 프로세스 동작 순위를 결정하자 

- CPU마다 Run Queue라는 것이 존재
- Run Queue에 우선순위 별로 프로세스 Task가 연결되어 있음
- 높은 순으로 꺼내서 Dispatcher 에 전달 => 정보를 저장하고 CPU에 연산 전달

### 그렇다면 PR과 NI는 무엇? 
1. PR은 실제 우선순위
1. NI는 nice라고 부르며 해당 값으로 PR값을 낮출수 있다

### 프로세스와 CPU core 수 관계
1. 프로세스가 두개인데 CPU core 수가 2개이면 우선순위가 의미가 없다.(경쟁이 없기 때문)
1. 프로세스 수가 CPU core 수 보다 낮을때 비로서 효과를 본다
1. CPU core마다 run queue를 가지는데 가장 높은 우선순위를 가진 프로세스부터 CPU core의 run queue를 차지함

## 2.6 요약
1. top 을 통해서 CPU, memory, Swap 의 사용량 및 각 프로세스들의 상태와 메모리 점유 상태를 확인
1. VIRT는 할당된 가상메모리 전체 크기, RES는 실제 메모리 크기, SHR은 다른 프로세스와 공유하고 있는 메모리 크기 
1. 커널은 프로세스에 바로 물리 메모리를 할당하지 않고 사용할때(쓰기 작업) 비로소 할당 => Memory commit
1. vm.overcommit_memory 0이먄 최대값을 바탕으로 진행, 1이면 overcommit 2이면 설정된 비율로 진행
1. 프로세스 상태에는 D(I/O 대기),R(실행중),S(sleep상태),T(tracing 중),Z(좀비상태) 등이 있다 
1. 우선순위가 존재(CPU 처리 우선순위) nice 명령을 통해서 조절 가능
