---
created: 2022-03-21 1043
updated: 2022-03-21 1043
---
## 똑똑하게 질문하기

---

### 안 돼요
+ 외않되?

---

### 목적 먼저 확인
- 질문자가 자신의 행위를 명확히 이해하지 못한 경우, 엉뚱한 부분을 계속 확인 해야 하는 경우가 있음
	- 예시
		- 질문: B 센터 OO 서버 접속이 안 돼요
		- 접근통제 각 단계별 점검 했으나 이상 없음
		- 질문자는 HTTPS 접속만 하면 되는 상황이었다면?
- 목적과 대상을 명확히 해야 함

---

### 좋은 질문
- B 센터 OO 서버 172.0.0.1 에 TCP 443 에 웹 브라우저로 접속하려 했으나 404 페이지도 안 뜨고 타임아웃 나옵니다. B 센터 VPN 연결은 되어 있습니다.
	- ICMP Ping, TCP Port 테스트 해봤으나 응답 없습니다
	- 시간 순으로 시도 한 행위
	- 화면에 나온 로그, 상태 전달

---

### 재현
- 재현하여 OSI 7 계층 단계별 점검

---

### 물리적 문제
- UTP 케이블 연결 불량
+ 수맥(...)

---

### 성능 문제
- VPN 연결이 자주 끊긴다
	- 메모리, CPU 문제?

---

### OS 에 대한 이해
- 동작 방식을 이해해야 삽질을 줄이고 빨리 이상 원인 찾을 수 있음
- 컴퓨터 구조 / 운영체제 / 자료구조 / 컴파일러 / 네트워크 / C 프로그래밍 / 시스템소프트웨어
	- 전산: 메모리 놀음
		+ 메모리 주소를 찾아 그 위치에 데이터(자료구조)를 올리고 값을 바꾸는 작업의 반복

---

### 네트워크 구성의 이해
- OSI 7 계층
- 장비별 역할
	- TCP/8443 접속 불가 -> OS 포트 오픈 확인 -> OS 방화벽 확인 -> OS 네트워크 설정 -> L4 구성 -> 방화벽 ...
	
---

### Utility
- Windows
	- [Sysinternals](https://docs.microsoft.com/en-us/sysinternals/)
	- [NirSoft](https://www.nirsoft.net/)
	- [WSCC](https://www.kls-soft.com/wscc/)
		- 윈도 시스템 프로그램 관리 센터: Sysinternals, NirSoft 포함
- Linux
	- coreutils, netcat, vmstat
	- strace
	- eBPF

note: 시스템 프로그램이 많이 도움이 됨. OS 에 대한 지식이 있으면 이해하기 좋음

---

### 메신저 문의
![[messenger.jpg]]

---

### 참고
- 원문: [How To Ask Questions The Smart Way](http://www.catb.org/~esr/faqs/smart-questions.html)
- 번역: https://wiki.kldp.org/wiki.php/DocbookSgml/Ask-TRANS
- [질문을 잘하는 개발자](https://jbee.io/essay/good_questionor/)

---

EOD

---

[[Home]]