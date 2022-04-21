---
created: 2022-04-21 1733
updated: 2022-04-21 1734
---
### 웹 서비스 구성
#### 1. AWS EC2 101
- 목표: 실습 PC에서 AWS 인스턴스에 실행되는 Wordpress 실행
- 요구사항: 실습자 간 자원 구분 가능하도록 실습 과정 중 생성하는 모든 리소스에 태그 작성 (AWS IAM 계정명 기입)
```mermaid  
graph TD;  
	subgraph outside
		C[Client]
	end

	subgraph AWS VPN
		subgraph Subnet
			WEB[Wordpress]
		end
	end
	C --> |HTTP,HTTPS|WEB
```

#### 2. AWS EC2 구성
- 101 에서 구성한 서비스는 취약점 점검 결과 웹/DB 가 동일 인스턴스로 구성 되어 보안성 취약하다는 지적을 받았다
- 목표: WEB / DB 인스턴스를 분리하라
	- 상세: WEB 페이지는 외부에서 **꼭 필요한 포트만** 접속할 수 있어야 하며, DB는 외부에서 직접 접속할 수 없어야 함
```mermaid  
graph TD;  
	subgraph outside
		C[Client]
	end

	subgraph AWS VPN
		subgraph Web Subnet
			WEB[Wordpress]
		end
		subgraph DB Subnet
			DB[DB]
		end
	end
	C --> |HTTP,HTTPS|WEB
	WEB -.-> |TCP/3306|DB
```

### 3. Load Balancer
- Web 서버 점검, 장애 감내 등의 서비스 안정성을 위해 Web 서버를 이중화 하라
- 목표: Web 서버 이중화
	- ALB 사용 시, ALB 와 인스턴스간 프로토콜은?
	- 이중화 서버를 다른 가용 영역에 배포 시의 장단점은?

```mermaid  
graph TD;  
	subgraph outside
		C[Client]
	end

	subgraph AWS VPN
		ALB[ALB]
		subgraph Web Subnet
			WEB1[Wordpress-1]
			WEB2[Wordpress-2]
		end
		subgraph DB Subnet
			DB[DB]
		end
	end
	C --> |HTTP,HTTPS|ALB
	ALB --> |???|WEB1 & WEB2
	WEB1 -.-> |TCP/3306|DB
	WEB2 -.-> |TCP/3306|DB
```
