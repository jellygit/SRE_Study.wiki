### TEXT Editor

---

### Hardware 와 Software
- 편집기(Text Editor)는 엄연한 시스템 소프트웨어
- 에니악 - 전선을 여기저기 연결하며 물리적으로 프로그래밍
- 천공 카드 -> 소프트웨어
- 한 줄 한 줄 편집 -> 전체 화면 편집
- ...
+ 202x년: GPU 가속

note:
- 하드웨어와 소프트웨어의 구분
- 시스템 소프트웨어와 어플리케이션
- 시스템 소프트웨어인 에디터의 발전 과정

---

### TEXT Editor 역사
- 1973, [ed](https://www.gnu.org/software/ed/manual/ed_manual.html)
- 1976, [vi](http://ex-vi.cvs.sourceforge.net/ex-vi/ex-vi/)
- 1976, [emacs](https://www.gnu.org/software/emacs/)
- 1989, pico
	- 1999, [nano](https://www.nano-editor.org/)
- 1991, [vim](https://www.vim.org/)

---

 현대 유명 Editor (1/2)
 
1. [UltraEdit Text Editor](https://www.ultraedit.com/)
2. Microsoft Visual Studio Code
3. Sublime Text
4. Atom
5. [vi(m)](https://www.vim.org/)
6. Brackets
7. [Notepad++](https://notepad-plus-plus.org/downloads/)
8. Expresso
9. Coffee Cup- The HTML Editor.
10. TextMate

--


현대 유명 Editor (2/2)

11. Light Table
12. BBEdit
13. Komodo Edit
14. Blue Fish
15. [emacs](https://www.gnu.org/software/emacs/)
16. [에디트플러스](https://www.editplus.com/kr/)
17. [AcroEdit](http://www.acrosoft.pe.kr/board/acroedit/7436)

---

### IDE
Integrated Development Environment

- [Microsoft Visual Studio](https://visualstudio.microsoft.com/ko/)
	- [Visual Studio Code](https://code.visualstudio.com/)
- [eclipse](https://visualstudio.microsoft.com/ko/)
- [Jetbrains IntelliJ IDEA](https://www.jetbrains.com/ko-kr/idea/)

---

### Text Editor 기능
- 텍스트 편집 / 찾기 / 문법 강조
- 치환(replace) + 정규표현식(regular expression) 지원
- 파일 내용 비교
- 대용량 파일 편집: 시스템 메모리보다 큰 파일 편집 가능한가?
- 디스크 저장 전에 프로그램 종료 되었을 때 복원 가능 여부

---

### IDE 기능
- 프로젝트 관리
- 컴파일(빌딩), 디버깅, 버전관리(SVN, git 연동)
- ctags: 함수, 변수, 클래스 등의 인덱스 관리
- 파일 업로드 / 다운로드
- 반복 입력 구문 지원 / 자동완성

---

Text Editor VS IDE
- 최신 Text Editor 는 plugin 을 지원하여 IDE 와 구분이 모호해짐

---

### 왜 Vim 을 쓸 줄 알아야 하나?
- Linux 시스템 기본 에디터
- Vi 가 없는 Linux 배포판은 없다. (주요 배포판 기준)
- 서버 엔지니어는 기본 환경을 능숙하게 다룰 수 있어야 함
	- 커스텀 환경이 아닌 곳에서 작업 가능해야 - 핸드북
- AWS 리눅스 쓸 때

note: 개발장비만을 입맛에 맞게 커스텀할 수 있는 상황이 아니며 여러 사람이 사용하는 경우 더더욱

---

### Vim 기본 학습
- 튜토리얼
```
# 커맨드 라인에서
vimtutor
```
- 내장 도움말
```
:help
```
- Vim 종료 
```
:q!
```

note: 프로그램 내 도움말이 방대한 내용을 담고 있다.

---

![[vim-tutor.svg]]

---

### Vim 고급
| 제목                                                                                 | 분류                  | 설명                 |
| ------------------------------------------------------------------------------------ | --------------------- | -------------------- |
| [VI Editor](https://wiki.kldp.org/KoreanDoc/html/Vim_Guide-KLDP/Vim_Guide-KLDP.html) | #editor               | vi 에디터 사용방법   |
| [Vim, 두 가지 관점](https://johngrib.github.io/wiki/two-views-of-vim/)               | #editor #vim          | vim 고급 사용 방법   |
| [Vim 교정학원](https://www.youtube.com/watch?v=lNWuf48vgV4)                          | #editor #vim #youtube | vim 다양한 기능 탐구 |

---

### 미니 팁
- ESC
```
ctrl-c
```
```
ctrl-[
```

---

- wordwrap 사용 시, 바로 윗 줄로 커서 이동: ```gj``` ```gk```
![[vim-wordwrap-moving.svg]]

---

- 제어문자 입력: ctrl-q 누른 뒤 제어문자 입력.
	- 줄바꿈의 경우
```
ctrl-q
ctrl-m
```

![[vim-control-char.svg]]

---

### 타 OS 에서 실행
- 인코딩: CP949(EUC-KR), UTF-8

---

### 번외

Emacs 도 알아야 하나?
- 스스로 완성해나가는 에디터(Lisp 개발 필수) -> 어렵다
	- 닭과 달걀의 문제
- Bash 기본 키 바인드(단축키) 가 Emacs 방식
	- 키 바인드를 습득하면 효율 급상승
	- CLI 이용 시의 자유도를 위해선 습득해야 함

---

### emacs 튜토리얼
- 튜토리얼 시작 
```
ctrl-h, t
```
![[emac-tutor.svg]]

note:
- Emacs 를 잘 쓰려면 Lisp 작성을 잘해야 -> Lisp 는 Emacs 에 대한 이해가 있어야 잘 만들 수 있다
- vi, emacs 종료만 할줄 알아도 50% 이상은 배운 것
---

- Emacs 종료
```
ctrl-x, ctrl-c
```

---

### 참고 문서
- [VI에디터 사용 방법](https://wiki.kldp.org/KoreanDoc/html/Vim_Guide-KLDP/Vim_Guide-KLDP.html)

---

EOD

---

[[Home]] #editor
