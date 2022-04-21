---
created: 2022-04-21 1733
updated: 2022-04-21 1733
---
### 가입
1. 메일 주소로 가입, 한 번 가입한 메일 주소는 해지 시 재가입 불가
	1. 더 쓸 일이 없게 되면 카드 정보 삭제해서 더 이상 결제 되지 않도록 처리 필요
2. 해외 결제 되는 카드가 있어야 함
	1. 비자, 마스터, 아멕스, JCB, 유니온 페이
	1. 세금계산서 발행은 가능하다고 하나 제약 사항 있음
![[Screenshot 2022-04-13 at 12-44-10 AWS Console - Signup.png]]

![[Screenshot 2022-04-13 at 12-46-20 아마존 이커머스 멀티인증창.png]]

![[Screenshot 2022-04-13 at 12-46-55 AWS Console - Signup.png]]

![[Screenshot 2022-04-13 at 12-47-39 AWS Console - Signup.png]]

![[Screenshot 2022-04-13 at 12-47-51 AWS Console - Signup.png]]

![[Screenshot 2022-04-13 at 12-48-08 AWS Console - Signup.png]]

---

### 가입 완료
- 환영 메일 수신 되면 사용 가능

---

### AWS 콘솔 로그인
- https://console.aws.amazon.com/

#### Root 사용자 계정
- 계정의 소유자
- 결제 수단, 결제 정보 등의 모든 권한 보유 -> 해당 계정 권한은 최소화(스타트 업의 경우 사장만 로그인) 해야 함
- 해당 계정이 탈취되면 AWS 에서 이뤄지는 모든 비지니스 탈취 가능
- 스타트 업에서 해당 계정 뺏겨서 망하는 경우도 있다고 함...

![[Screenshot 2022-04-13 at 13-21-43 Amazon Web Services Sign-In.png]]
#### IAM 사용자
- Root 사용자가 생성하는 계정들. 권한 분할해서 각 담당자별로 나눠줌
- Root IP (12자리 숫자) / IAM ID / IAM PW 입력하여 로그인
![[Screenshot 2022-04-13 at 13-26-06 Amazon Web Services Sign-In.png]]

### Root 사용자 첫 로그인 화면
- Region이 '버지니아 북부'로 설정 되어 있음, 리전 별로 리소스 요금이 다르니 주의 필요
![[Screenshot 2022-04-13 at 13-30-32 AWS Management Console.png]]

---

### 기본 설정
1. [x] Console 설정: 기본 Region - ap-northeast-2 로 변경
2. IAM
	1. [x] Root 사용자 MFA 설정
	2. [x] IAM 계정  생성
		1. [x] PW
		2. [x] role
		3. [x] group
3. VPC
4. Subnet
5. Routing Table
6. EC2 생성
7. ELB 구성

---

#### Console 설정
![[console_setting.png]]

---

### IAM 설정
| 계정명    | 이름   |
| --------- | ------ |
| aaaa00014 | 김재원 |
| puy700    | 길기철 |
| jwddja003 | 김정엄 |
| chlove113 | 유춘환 |
| plein     | 윤현실 |
| dlwogud   | 이재형 |
| jb1992    | 이정봉 |
| jee1130   | 이지훈 |
| jhlim     | 임준휘 |
| vvwvvu    | 정은수 |
| jschoi    | 최진성 |
| kjo4253   | 태성호 |
| hanjh121  | 한지훈 |
| yukyoung  | 허유경 |

---
[[AWS]]