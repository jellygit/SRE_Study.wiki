### 자신만의 지식베이스 / 핸드북을 만들자

note:
- 컨플루언스나 모니위키가 KB 에 해당, 그러나 온라인이어야 조회 가능: 오프라인에선???

---

### 왜 KB를 만들어야 하나?
- 지식 노동자: 지식과 경험을 보존하고, 연결
- 필드(서버실)을 가야하는 엔지니어는 자신만의 핸드북이 있어야 한다.
	- 서버실에서 sub IP 추가, bonding 설정 해야 하면?
	- 스위치 admin close 된 포트를 열거나 vlan 변경해야 하면?
	- 핸드폰으로 검색 하면 된다
		+ 외부 통신 허용 안되는 환경에서 작업해야 하면?

---

## 지식 베이스 (Knowledge base)

지식 베이스는 전문가 시스템의 구성 요소의 하나로써, 인공지능 에이전트가 사용될 분야와 관련된 지적 활동과 경험을 통해서 축적한 전문 지식 그리고 문제 해결에 필요한 사실과 규칙 등이 저장되어 있는 데이터베이스이다.(출처: 위키백과)
 
---

## 핸드북 (편람, Handbook)

편람은 특정 분야에서 필요한 사항을 간략하게 설명하고 필요한 때에 필요한 항목을 즉시 확인할 수 있도록 한 참고 서적의 일종이다. 보통은 한 손으로 들고 다닐 수 있을 만큼 휴대가 간편한 크기로 만들어지며, 핸드북이라고도 불린다.(출처: 위키백과)

---

### KB 예시
- [Microsoft MSDN](https://docs.microsoft.com/en-us/)
- [Red Hat Customer Potal](https://access.redhat.com/search/#/): [예시](https://access.redhat.com/errata/RHSA-2020:3803)
- [The Linux Document Project](https://tldp.org/)
	- 각종 리북스 배포판 문서/Wiki: [예시](https://wiki.archlinux.org/title/Installation_guide)
note: 

- Microsoft 는 MSDN 이라는 개발자 네트워크에 방대한 문서가 존재
- 레드햇도 리눅스 버그, CVE, 기능에 대한 설명(유료)
- 리눅스, 오픈소스 프로젝트들은 얼굴 본 적 없는 사람들끼리 개발하므로 문서와 이메일 커뮤니케이션 중심으로 운영 됨.

---

### 구축 팁
- 언제 어디서나 볼 수 있도록: 여러 기기 동기화
- *보안*, *자료유출*
	- 기밀 / 비밀 정보 없도록 유의
	- 개인 참고 문서와 회사 귀속 자료는 분리

note: 개인 장치에 회사 기밀/비밀 자료를 저장하거나 유출해선 안됨. 회사와 분쟁 사유가 될 수 있음

---

### KB 구축 시 고려사항
- 검색 편리
- 프로그램에 대한 종속성
- 문서간 연관성
- 이력관리 (version control or version history)

note: 
- 검색이 잘 되려면 PDF나 워드프로세스 확장자로 저장되어 있어선 안됨. 텍스트 파일이어야 검색이 수월하며, 그래서 [[markdown]]이 널리 퍼지게 된 이유임.
- markdown 은 plain text 이지만 포메팅이 가능하며, 여러 기기 옮기기 수월
- 프로그램에 대한 종속성: 독점 서비스 회사가 망하면? notion 과 유사한 아이디어인 스프링노트 기억하는 사람?
- 관련있는 문서간 연결 - HTML 의 하이퍼링크 -> 위키에서 쉽게 연결
- 여러 사람이 편집하는 경우 이력관리가 꼭 되어야 함

---

## 개인 문서 / 회사 자료 구분
다음 중, 개인 자료와 회사 자료를 구분하시오
1. Linux Shell CLI 명령어 예제
2. 서비스 장비 내부 IP 목록
3. OS, 어플리케이션 버그
4. [[CVE]]
5. 네트워크 구성도
6. 계정 관리대장
7. 장애 대응 메뉴얼

---

| 프로그램명                                           | sync        | 모바일 APP | 비용 | 데이터 형식            |
| ---------------------------------------------------- | ----------- | ---------- | ---- | ---------------------- |
| [Obsidian](https://obsidian.md/)                     | O           | O          | 무료 | markdown               |
| [Notion](https://www.notion.so/)                     | O           | O          | 유료 | 자체 포멧              |
| [moinmoin](http://moinmo.in/)                        | X           | X          | 무료 | TEXT(moinmoin)         |
| [Evernote](https://evernote.com/intl/ko)             | O           | O          | 유료 | markdown(plugin)       |
| [Visual Studio Code](https://code.visualstudio.com/) | O (git연동) | X, web     | 무료 | markdown(plugin, foam) |
| One note                                             | O           | O          | X    | 자체 포멧(.one)                       |

note: 
- obsidian: version history 혹은 version control 까지 하려면 obisidian + git 을 써야 하나, 이 경우 여러 장치에서 관리가 어렵다.
- moinmoin: 로컬 시스템에서 실행하는 위키로 사용 가능함. 모바일 장치에서 사용하긴 어렵다.
- notion: 온/오프라인 사용 및 동기화, 버전 컨트롤, 여러 장치 사용, 모바일에서 사용 모두 만족하나 문서 생성 수 제한 있음 - 유료버전 써야 함
- Onenote: 데스크톱, 모바일 사용 가능 
- 본문 내용 검색 가능 여부, 비용, 연동 기기(개인 리눅스 머신이 있으면 선택지가 많아짐) 등을 종합적으로 고려 필요

---

### KB 용 앱 골라주세요!
- 종합 평가 시: Obsidian
	+ 주관적 평가임, 성향에 따라 달라질 수밖에 없음
- 손에 맞는, 중요시 하는 가치에 따라 선택지가 달라짐
- 데이터 연동 가능한 개인 리눅스 머신이 있으면 선택지 넓어짐

---

### 자료 작성  주의점
- 공식 자료(공식 홈페이지)가 최우선 순위
	- 공신력 있거나 관리 잘되는 QnA 사이트: MSDN, Stackoverflow, github
- 네이버는 네버..
	- 개인 블로그는 우선순위를 낮게 -> 업데이트 관리가 안됨, 잘못된 정보 정정이 안되는 등
	- IT 기술 문서는 한글보다 영어 우선: 최신 IT 기술 누가 만드나?
	+ 2021년경부터 구글 검색 품질이 떨어짐, 유료 검색엔진 등장(Neeva, You.com)

---

### 지식/테스크 관리 기법
- 툴부터 소개했지만, 자신만의 지식/테스크 관리 기법을 찾아 유지 해야 함
	- GTD(getting things done)
	- Zettelkasten
	+ 문헌정보학과
	
note:
- 자료가 어느 정도 모이면 예전 자료가 먼지 쌓인채로 활용이 안된다. 이를 방지하려면 검색이 잘 될 수 있도록, 또 연관 문서 간에 유기적인 연결을 해야 한다.
- 체계화 된 정보정리를 원한다면 문헌정보학과 전공도 고려해보라

---

### 기타 참고 자료
- [생각 정리하기](https://www.canda.blog/think-stack/)
- [마크다운 markdown 작성법](https://gist.github.com/ihoneymon/652be052a0727ad59601)
- 책: [인포메이션 아키텍처](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=12411008)

note: 이런 식으로 여러 도구를 이용하여 아이디어 정리하는 경우도 있으니 참고

---

EOD

---

[[Home]] #slide #학습조직
