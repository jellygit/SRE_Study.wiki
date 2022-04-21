---
created: 2022-04-21 1734
updated: 2022-04-21 1734
---
### Software License

---

### 왜 알아야 하나?

 - 소프트웨어 자산 관리(SAM, Software Asset Management)
- 비즈니스 모델의 이해
	- 상용 소프트웨어의 비즈니스 모델의 변화
	- 오픈 소스 기반 회사의 비즈니스 모델
 - 불법 복제로 인한 피해 방지

---

최초의 개인용 컴퓨터 (PC, Personal Computer)
- 1976, Apple I  
	+ 1975, MITS Altair 8800 최초
	+ 대량 생산 / 판매는 1977, Apple II
+ 1981, IBM PC
	+ 현대 모든 x86 시스템은 IBM PC 호환 시스템
	+ Intel / AMD 구분은 상관 없음

note:

Apple II 가 상업적으로 성공하여 최초의 PC로 인식

IBM PC 등장 이전까진 하드웨어와 소프트웨어가 같이 제공되는 형태. 

빌 게이츠가 IBM PC에 MS DOS 를 납품하면서 소프트웨어 단독으로 판매하는 비즈니스 모델을 확립(수많은 소송)

---

EULA (End User License Agreement) 

소프트웨어 사용자 라이선스 계약

note: 소프트웨어를 설치하다 보면 EULA 라는 내용을 본 적이 있을 것. 동의 하는 경우에만 설치 가능하다는 문구와 함께.

---

### Microsoft License
- https://www.microsoft.com/licensing/docs
![[MS license.png]]

+ 변호사 불러주세요

note: 현재의 라이선스는 매우 복잡하여 전담 인력이 있어야 할 정도.

Windows 라이선스의 경우 하드웨어 한 대당 라이선스 하나였으나, CPU 코어 수에 따라 구매하는 방식으로 변화

---

배포 / 복사 / 사용 / 수정 방법에 따른 정의

1. 상용
2. 프리웨어 (Freeware)
3. 쉐어웨어 (Shareware)
4. 애드웨어
5. Open source / Free Software
6. Public Domain Software: 아무런 제한이 없는 소프트웨어

note: 인터넷 이전 B2C 라이선스는 비교적 단순했다. 소프트웨어 배포가 물리 매체(플로피 디스크, CD)가 있어야 했으므로 해당 미디어 구매 -> 이용권리 구매였던 것.

쉐어웨어는 기능 사용에 제한이 있음: 일정 기간만 사용 가능하거나, 일부 기능만 사용 가능
	
---

### 상용 소프트웨어
- 카피 당 판매
	- 업데이트(패치)는 할인된 가격으로 제공 하거나 무료
	- 컴퓨터 한 대 당 라이선스 하나가 상식이던 시절
- 인터넷 통해 기능, 보안 패치 -> 메이저 업그레이드만 유료
- SaaS, 구독 형태로 변화: Office 365, Adobe Creative Cloud

note: 메이져 버전 업그레이드 시 판매하던 방식에서 구독 방식으로 전환하며 소프트웨어 회사들이 안정적인 수익으로 회사 운영이 가능해짐

---

### 상용 소프트웨어의 판매 단위
- B2C
	- HW 한 대당 하나
	- 사용자 한 명이 일정 장치에 설치(한 명의 사용자가 다섯개 장치에 설치)
- B2B
	- CPU 코어 수(4코어 당 한 개)
	- 스토리지 용량 단위(1TB 단위로 10만원)
	- 사용자 수(EX: 100명 당)
	- 사용 시간, 사용량 (클라우드)
	- 그 외 기상천외한 조건(SAP 라이선스)

---

### Freeware
- 무료 소프트웨어
- 개인 이용 무료, 기관, 회사 사용 시 유료인 경우가 많음
- 제3자가 Freeware 를 팔면 저작권 위반
- 기술력 과시나 사용자 정보 획득 위해 무료 제공하는 경우
	+ 카카오톡
	+ Chrome Browser: 광고 사업, 사용자 활동 정보 수집을 위해 브라우저 무료 제공
	+ 스마트폰 기본 앱: 지도

---

### OSS / FS (1/2)
- Apache License 2.0
- GNU General Public License v3.0
- MIT License
- BSD 2-Clause "Simplified" License
- BSD 3-Clause "New" or "Revised" License
- Boost Software License 1.0
- Creative Commons Zero v1.0 Universal

--

### OSS / FS (2/2)
- Eclipse Public License 2.0
- GNU Affero General Public License v3.0
- GNU General Public License v2.0
- GNU Lesser General Public License v2.1
- Mozilla Public License 2.0
- The Unlicense

---

### Opensource & Free software

- Open Source Software: OSS
- 소프트웨어 소스 코드를 공개
	- Windows 소스 본 사람?
	- Opensource =/= Freeware
	+ Opensource =/= Free Software

note: 오픈소스는 공짜가 아닙니다. 오픈 소스, 자유소프트웨어도 비용을 받고 판매나 설치해줘도 됩니다

또한 소스가 공개 되어 있다고 해서 자유 소프트웨어가 아닙니다.
- 수정, 배포에 대한 권한 확인이 필요함
- GPL 은 수정한 소스도 GPL 이어야 함, 수정한 소스 공개 않으면 라이선스 위반
- 수정한 소스에서 원 저작자 이름 삭제하면 안되는 라이선스도 있음
- GPL 위반으로 프로그램 소스 전체 공개하는 경우도 있음

차이가 있다는 것은 염두에 둬야 합니다

---

### GPL: GNU General Public License
- Linux 커널이 채택하여 널리 퍼지고, 유명해진 라이선스
- 리눅스 커널 + GNU 시스템 소프트웨어를 합쳐서 배포하는 것이 일반적인 리눅스 배포판
- GPL 소스를 사용한 프로그램은 GPL을 채택 해야 함
	- License 변경하려면 기여한 주체들의 동의 필요
	+ BSD, Apache License 채택

---

### GNU: GNU's Not UNIX
- 자유 소프트웨어 재단(FSF, Free Software Foundation) 의 OS 프로젝트
	- 자체 커널 Hurd
- 설립자: 리처드 스톨만
	- GCC, GDB, Emacs 제작자

note: 리처드 스톨만의 사상과 인성은 따로 봐야 할 것

https://kldp.org/node/75461

---

### OSS 의 배포
- FTP mirror: 원본 FTP 내용을 똑같이 받아 배포하는 mirror
	- 트래픽 분산, 지역 접근성
	- 대학 혹은 참여 기업 위주로 운영: 한국은 회선 비용 문제로 참여율 낮음
	- Linux 배포판 저장소(repository)는 여전히 미러 위주 운영
- Perl: CPAN
- git 등장 -> github

---

### [다중 라이선스](https://ko.wikipedia.org/wiki/%EB%8B%A4%EC%A4%91_%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4)
- [MySQL](https://www.mysql.com/about/legal/licensing/oem/)
	- GPL, Community Edition
	- 상용 라이선스: 소스 수정 후 소스 공개 하지 않을 경우

---

### Opensouce, 자유 소프트웨어 기반 회사는 '서비스'를 판매
- Red hat
- Ubuntu

---
### 비영리 재단
- 비영리 재단: [Apache Software Foundation](https://www.apache.org/)
- Apache HTTP Server, Tomcat, kafka, hadoop, maven, zookeeper, NetBeans...
- 스폰서쉽
	- Apache 재단 홈페이지는 구글 SEO 랭크 높음 -> 2년 이상 연속 기부 시, 링크를 걸어줌 -> 구글 검색 랭킹이 올라감
	- 각 기업 홍보 목적으로 기부

---

일반 사용자는 안 쓰지만, 기업에서 쓰는 기능은 유료
- LDAP, SSO, 다중 사용자, 권한 설정
- 고가용성(HA)
- 기술지원

---

### 그 외
- [Elasticsearch](https://www.elastic.co/kr/pricing/faq/licensing): SSPL
	- [Elasticsearch를 둘러싼 AWS와 Elastic의 대립](https://blog.opsnow.com/elasticsearch%EB%A5%BC-%EB%91%98%EB%9F%AC%EC%8B%BC-aws%EC%99%80-elastic%EC%9D%98-%EB%8C%80%EB%A6%BD/)
	- 자사 자유 소프트웨어에 기여하지 않는 경쟁사

note: Apache License 2.0 에서 별도 라이선스로 변경. 개선한 프로그램을 자기네 서비스에만 사용하는 AWS 와 대립 끝에 변경함

---

### 생각해 볼 것
* 자주 사용하는 소프트웨어 라이선스, EULA 확인
	* 카카오톡, Chrome browser
* 내 프로그램 라이선스: 어떤걸 선택하고 싶나, 이유와 해당 라이선스 특징
 
---

### 참고
- [소프트웨어 사용권](https://ko.wikipedia.org/wiki/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4_%EC%82%AC%EC%9A%A9%EA%B6%8C)
- [오픈소스 라이선스 변화의 흐름](https://tech.kakao.com/2021/09/08/opensource-license/)
- [공개SW 가이드/보고서](https://www.oss.kr/oss_guide)

---

EOD

---

[[Home]] #license #software #gnu