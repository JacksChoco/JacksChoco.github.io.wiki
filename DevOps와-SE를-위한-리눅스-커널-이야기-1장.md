# 1장 시스템 구성 정보 확인
> 시스템 구성 정보를 확인하여 문제점을 빠르게 캐치하자

현재 사용중인 커널, 부팅시 사용한 커널, 하드웨어 CPU, 메모리 사용정보 알아낸다

## 1.1 커널 정보 확인하기
1. 커널 버전 관련 정보 확인
```bash
uname -a
Darwin MacBook-Pro.local 17.3.0 Darwin Kernel Version 17.3.0: Thu Nov  9 18:09:22 PST 2017; root:xnu-4570.31.3~1/RELEASE_X86_64 x86_64
```
=> x86 계열의 64비트 운영체제를 사용 중

2. 커널 디버그 메세지 확인
```bash 
dmesg
Command 0x2 completed. inCount: 2 data:0x5Command 0x1 completed. inCount: 2 
data:0x1001Command 0x16 completed. inCount: 2 data:0x40e0Command 0xa completed. inCount: 2 
data:0x0Command 0xb completed. inCount: 2 data:0x0Command 0x12 completed. inCount: 2 
data:0xffffCommand 0x13 completed. inCount: 2 data:0xffffCommand 0xf completed. inCount: 2 
data:0x1950Command 0x10 completed. inCount: 2 data:0x19baSmartBattery: finished polling type 4
```
리눅스에서 다시 한번 해봐야될듯

## 1.2 CPU 정보 확인하기
### 1. dmidecode
- bios 옵션
```bash
[ec2-user@ip-172-31-0-146 ~]$ sudo dmidecode -t bios
# dmidecode 2.12
SMBIOS 2.7 present.

Handle 0x0000, DMI type 0, 24 bytes
BIOS Information
	Vendor: Xen
	Version: 4.2.amazon
	Release Date: 08/24/2006
	Address: 0xE8000
	Runtime Size: 96 kB
	ROM Size: 64 kB
	Characteristics:
		PCI is supported
		EDD is supported
		Targeted content distribution is supported
	BIOS Revision: 4.2
```
=> 이 서버는 Xen에서 만든 서버, 2006년 8월 24일에 업데이트된 4.2.amazon

- system 옵션
```bash
[ec2-user@ip-172-31-0-146 ~]$ sudo dmidecode -t system
# dmidecode 2.12
SMBIOS 2.7 present.

Handle 0x0100, DMI type 1, 27 bytes
System Information
	Manufacturer: Xen
	Product Name: HVM domU
	Version: 4.2.amazon
	Serial Number: ec24f119-253d-ff14-364a-ea63b5dbd383
	UUID: EC24F119-253D-FF14-364A-EA63B5DBD383
	Wake-up Type: Power Switch
	SKU Number: Not Specified
	Family: Not Specified

Handle 0x2000, DMI type 32, 11 bytes
System Boot Information
	Status: No errors detected
```
=> 장비는 Xen에서 만든 HVM domU 모델(성능 확인을 하는 제일 중요한 요소)

- processor 옵션
```bash
[ec2-user@ip-172-31-0-146 ~]$ sudo dmidecode -t processor
# dmidecode 2.12
SMBIOS 2.7 present.

Handle 0x0401, DMI type 4, 26 bytes
Processor Information
	Socket Designation: CPU 1
	Type: Central Processor
	Family: Other
	Manufacturer: Intel
	ID: F2 06 03 00 FF FB 89 17
	Version: Not Specified
	Voltage: Unknown
	External Clock: Unknown
	Max Speed: 2400 MHz
	Current Speed: 2400 MHz
	Status: Populated, Enabled
	Upgrade: Other
```
=> Version이 현재 쓰고 있는 CPU 소켓(EC2는 안나오네..) 소켓은 한개 Version이 제대로 안나와서 코어수 확인 불가

### 2. cpuinfo
```bash
[ec2-user@ip-172-31-0-146 ~]$ cat /proc/cpuinfo
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 63
model name	: Intel(R) Xeon(R) CPU E5-2676 v3 @ 2.40GHz
stepping	: 2
microcode	: 0x3b
cpu MHz		: 2400.107
cache size	: 30720 KB
physical id	: 0
siblings	: 1
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx rdtscp lm constant_tsc rep_good nopl xtopology eagerfpu pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm fsgsbase bmi1 avx2 smep bmi2 erms invpcid xsaveopt
bugs		:
bogomips	: 4800.16
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```
=> Intel(R) Xeon(R) CPU E5-2676 v3 @ 2.40GHz 의 CPU를 사용하고 코어수는 한개

### 3.lscpu
```bash
[ec2-user@ip-172-31-0-146 ~]$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                1
On-line CPU(s) list:   0
Thread(s) per core:    1
Core(s) per socket:    1
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 63
Model name:            Intel(R) Xeon(R) CPU E5-2676 v3 @ 2.40GHz
Stepping:              2
CPU MHz:               2400.107
BogoMIPS:              4800.16
Hypervisor vendor:     Xen
Virtualization type:   full
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              30720K
NUMA node0 CPU(s):     0
```

## 1.3 메모리 정보 확인하기

### 1. dmidecode => 타입 메모리
```bash
[ec2-user@ip-172-31-0-146 ~]$ sudo dmidecode -t memory
# dmidecode 2.12
SMBIOS 2.7 present.

Handle 0x1000, DMI type 16, 19 bytes
Physical Memory Array
	Location: Other
	Use: System Memory
	Error Correction Type: Multi-bit ECC
	Maximum Capacity: 512 MB
	Error Information Handle: Not Provided
	Number Of Devices: 1

Handle 0x1100, DMI type 17, 34 bytes
Memory Device
	Array Handle: 0x1000
	Error Information Handle: 0x0000
	Total Width: 64 bits
	Data Width: 64 bits
	Size: 512 MB
	Form Factor: DIMM
	Set: None
	Locator: DIMM 0
	Bank Locator: Not Specified
	Type: RAM
	Type Detail: None
	Speed: Unknown
	Manufacturer: Not Specified
	Serial Number: Not Specified
	Asset Tag: Not Specified
	Part Number: Not Specified
	Rank: Unknown
	Configured Clock Speed: Unknown
```
=> memory 영역을 두군데로 Physical Memory Array / Memory Device 나눠짐
- Physical Memory Array는 CPU 소켓 하나에 할당된 물리 메모리 그룹을 말함 => 메모리가 512MB를 최대로 1개 꽂을 수 있음
- Memory Device 실제로 시스템에 꽂혀 있는 메모리 => 512MB의 메모리가 꽂혀 있음

```bash
[ec2-user@ip-172-31-0-146 ~]$ sudo dmidecode -t memory | grep -i size
	Size: 512 MB
```
=> 총 메모리 크기 512MB

## 1.4 디스크 정보 확인
```bash
df
```

## 1.5 네트워크 카드 정보 확인하기

```bash
ethtool (-i ~ -k) eth0
```

=> 네트워트 카드의 성능, 스펙, 최적화 기능(on/off)등 을 확인 가능

## 1.6 요약
- dmidecode 를 통해 CPU, 메모리, BIOS 정보 확인
- CPU 정보는 /proc/cpuinfo에 많이 담겨있음
- free 메모리 크기 파악 가능 
- df 로 마운트된 블록 디바이스 파악 가능
- 네트워크 카드 정보는 ethtool