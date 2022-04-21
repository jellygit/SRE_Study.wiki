---
created: 2022-04-21 1733
updated: 2022-04-21 1733
---
Site Reliability Engineering
===================

## SRE(사이트 신뢰성 엔지니어링)
- IT 운영에 대한 소프트웨어 엔지니어링 접근 방식
- [Redhat 의 SRE 정의](https://www.redhat.com/ko/topics/devops/what-is-sre)

## SRE 팀의 역할
- 코드의 배포
- 설정
- 모니터링 방식
- 프로덕션 환경
	- 서비스 가용성
	- 대기 시간
	- 변경 관리
	- 비상 대응
	- 용량 관리

### 목적
1. 차세대 운영시스템 운영기술 사전 연구 및 습득
1. 인프라관리를 SRE 수준으로 향상

### 주요 연구 과제
1. 가상화 환경(HCI or Cloud)
	1. 자동화 구성, 운영 정책 선행 연구
	2. 분산 모니터링
2. 서비스 외부에서 모니터링
3. HCI, Cloud 환경용 IaC 기술 습득 
	1. 관측 가능성(Observability) 확보
4. 보안 컴플라이언스 준수하는 네트워크 - 서버 구성 연구
	- 개인적으로 AWS 계정 생성하여 테스트, 학습 진행 하였으나 소규모 기능 테스트에 제한됨
	- 기업용 기능: 망분리(VPC), 망간 통신
	- [[k8s]]

### 기대 효과
- 인프라 구성 테스트 가능: HCI, 가상화 환경의 네트워크, 서버, 보안 등 인프라 구성을 다날 환경과 별도 '격리된' 환경에서 구성
- 연구 필요한 기반 인프라: 내부 DNS(와 디렉터리 서비스), IdM

---

# 학습 자료
## 2022 년 3 월
### 지식 축적, 관리 
- [[KB]]: Knowledge base, 지식 축적을 위한 방법과 툴 소개.
	-  obsidian에서 [[markdown]] 사용을 권장.
### 편집기: editor
- [[editor]]: 왜 Vim 을 알아야 하나.
	- xNIX를 쓴다면 쉘과 VIM을 피할 수 없다.
### 소프트웨어 라이선스
- [[Software License]]: 다양한 소프트웨어 라이선스의 이해
### 질문 잘하는 방법
- [[How To Ask Questions The Smart Way]]

### 자율학습: IT 엔지니어 기초 상식

| 제목                                                                                                      | 분류               | 설명                                                                     |
| --------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------ |
| [missing semester](https://missing-semester-kr.github.io/)                                                | #essential         | 컴퓨터 공학과 기본 지식(bash, vim, regex, git, 암호화,... etcs)          |
| [Enterprise Information Security](https://infosec.mozilla.org)                                            | #security          | 모질라 재단에서 공개한 권장 보안설정. IAM, OpenID, AWS 를 아우르는 내용. |
| [고급 Bash 스크립팅 가이드](https://wiki.kldp.org/HOWTO/html/Adv-Bash-Scr-HOWTO/index.html)               | #bash, #script     | Bash 쉘 스크립트 기본부터 고급 작성 방법                                 |
| [Bash 입문자를 위한 핵심 요약 정리 (Shell Script)](https://blog.gaerae.com/2015/01/bash-hello-world.html) | #bash #script #vim | Bash 쉘 스크립트                                                         |
| [VI Editor](https://wiki.kldp.org/KoreanDoc/html/Vim_Guide-KLDP/Vim_Guide-KLDP.html)                      | #editor            | vi 에디터 사용방법                                                       |
| [Vim, 두 가지 관점](https://johngrib.github.io/wiki/two-views-of-vim/)                                    | #editor #vim       | vim 고급 사용 방법                                                       |

---

## 2022 년 4 월
- 퍼블릭 클라우드 서비스(PCP, Public Cloud Provider) 현황
- 기본 네트워크 구성 - 인스턴스 생성
- Wordpress WEB / DB 분리 구성
	- [[2022-04_SRE_Practice]]

---

## 2022 년 5 월
- [[ssm]] 구성

---
## 2022 년 6 월

---
## 2022 년 7 월

---
## 2022 년 8 월

---
## 2022 년 9 월

---
## 2022 년 10 월
