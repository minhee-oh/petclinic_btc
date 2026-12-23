# 🐾 PetClinic on AWS: 3-Tier 인프라 구축 (AWS 2Team · CORE)

베스핀글로벌 멀티클라우드 엔지니어 부트캠프 6기 **[10] 클라우드 인프라 구축 프로젝트** 결과물입니다.
Spring PetClinic(WAR)을 AWS 위에 **WEB(Apache) – WAS(Tomcat) – DB(RDS MySQL)** 3-Tier로 올렸습니다. 접속이 갑자기 몰리는 시나리오에 맞춰 오토스케일링과 모니터링을 설계했습니다.

- 기간: 2026.09.14 ~ 2026.10.01
- 인원: 4명 (AWS 2팀)
- 내 담당: DB · 가용성 · 모니터링

> 애플리케이션 코드는 강의용 원본 [SteveKimbespin/petclinic_btc](https://github.com/SteveKimbespin/petclinic_btc)(Spring Framework PetClinic)를 포크한 것입니다. 원본 실행 방법은 맨 아래에 남겨 두었습니다.

---

## 1. 시나리오와 서비스 목표

PetClinic 오픈소스로 보호자·반려동물·수의사 정보를 조회하고 진료를 예약하는 **VetCore** 서비스를 가정했습니다. 앱을 새로 만들기보다 AWS 인프라 경로와 운영 구조를 검증하는 데 초점을 뒀습니다.

**시나리오**: 병원장이 희귀 질환 치료법과 치료제를 방송·기사로 소개합니다. 그 뒤 보호자들이 진료 가능 여부를 조회하고, 예약이 열리는 시간에 조회와 예약 신청이 한꺼번에 몰립니다.

> 평상시 조회 → 방송·기사 소개 → 진료 조회 증가 → 예약 오픈(요청 집중) → 인원 마감 → 트래픽 정상화

| 목표 | 기준 |
|------|------|
| SLA (내부 검증 목표) | 정상 요청 성공률 99.5% 이상, 조회 p95 2초 이하, 진료 방문 등록 p95 3초 이하 |
| RTO | 1시간 이내 복구 (EC2 장애는 ASG가 새 인스턴스로, RDS 장애는 Multi-AZ 자동 Failover로) |
| RPO | 15분 (RDS 자동 백업, PITR 7일 보존, 변경 전 수동 스냅샷) |

## 2. 아키텍처

![AWS 3-Tier 아키텍처](docs/architecture.png)

**요청 흐름**
1. 사용자가 도메인에 접속하면 Route 53이 CloudFront로 연결합니다.
2. WAF가 요청을 거르고(국가 차단, 그 외는 기록), 통과한 요청만 CloudFront로 들어옵니다. HTTPS 인증서는 ACM을 씁니다.
3. 이미지 같은 정적 파일은 CloudFront가 S3에서 바로 전달합니다(OAC).
4. 나머지 요청은 VPC Origin으로 Internal ALB(WEB)에 들어갑니다. 인터넷 게이트웨이를 거치지 않습니다.
5. WEB(Apache)는 Internal ALB(WAS)를 거쳐 WAS(Tomcat)로 요청을 넘깁니다.
6. WAS는 RDS MySQL에 데이터를 저장하고, 사용자 세션은 ElastiCache에 보관하도록 구성했습니다.

| 계층 | 구성 |
|------|------|
| 네트워크 | VPC, 2개 AZ(A, C)에 Public / WEB / WAS / DB 서브넷, Regional NAT Gateway, S3 Gateway Endpoint, SSM Interface Endpoint |
| 엣지·보안 | Route 53, AWS WAF, CloudFront, S3(정적 파일, OAC), 보안그룹 |
| WEB | Apache, Ubuntu 24.04 골든 AMI, t3.micro, ASG 2~4대, Internal ALB 뒤 (Private) |
| WAS | Tomcat 9 + Corretto 11 골든 AMI, t3.medium, ASG 2~4대(CPU 60% / 대상당 요청 5,500), 로그 전용 EBS, Internal ALB 뒤 (Private) |
| 데이터 | RDS MySQL 8.0 Multi-AZ (db.t3.small, 암호화), ElastiCache(세션 보관, Primary/Replica) |
| 비밀 관리 | SSM Parameter Store (SecureString) |
| 접속 | SSM Session Manager (Bastion 없이 Private 서버에 접속) |
| 운영 | CloudWatch → SNS → AWS Chatbot → Slack, CloudTrail → S3 |

- WEB, WAS, DB는 모두 Private 서브넷에 있고, 계층 사이는 보안그룹으로 필요한 통신만 허용합니다.
- WAS는 S3에서 WAR 파일을 S3 Gateway Endpoint로 받습니다. NAT를 거치지 않습니다.

## 3. 팀 구성

| 이름 | 역할 | 담당 |
|------|------|------|
| 유현하 | Leader | Network · DNS · CDN (VPC, Route 53, CloudFront, WAF, SSM 접속) |
| 설동화 | Actioner | WEB Tier (Apache, Internal ALB, WEB ASG) |
| 이지형 | Analyst | WAS Tier (Tomcat, WAS ASG, 로그 백업) |
| **오민희** | Writer | **DB Tier · Monitoring** (RDS, Auto Scaling 연동, CloudWatch, 알람) |

## 4. 내 담당: DB · 가용성 · 모니터링

### RDS MySQL
- **MySQL 8.0, db.t3.small, gp3 20GiB**
- **Multi-AZ + 암호화**, DB 서브넷 2개(AZ-a, AZ-c, Private). Primary가 멈추면 Standby가 자동으로 승격되고, 엔드포인트는 그대로입니다.
- 앱 계정(`petclinic_app`)에는 SELECT · INSERT · UPDATE · DELETE만 줬습니다. 마스터 계정은 운영 전용입니다.
- 접속 정보는 **Parameter Store SecureString**에 두고, WAS 기동 시 `-Djdbc.*` 시스템 프로퍼티로 주입
- ASG가 새로 띄우는 인스턴스도 RDS를 쓰도록 앱 설정을 **골든 AMI / 시작 템플릿 user-data**에 반영
- **커넥션 용량 점검**: 점검 당시 `db.t3.micro`의 `max_connections` 기본값은 61인데 앱 풀은 인스턴스당 `maxActive=30`. WAS가 3대 이상으로 스케일아웃하면 연결이 부족해지므로, 풀 축소 또는 인스턴스 클래스 상향을 결정 사항으로 남김. 최종 구성은 `db.t3.small`이며, 대시보드의 연결 수 경고선은 120(`max_connections` 150 × 0.8)으로 뒀습니다.

### CloudWatch · 로깅
- 테스트 단계별 **CloudWatch 대시보드**, SNS 알람, 비용 대시보드 구성
- 알람을 등급으로 나눠 **CloudWatch Alarm → SNS → AWS Chatbot → Slack** 채널(`#vetcore-alerts-l1/l2/l3`)로 보냄

| 등급 | 의미 | 예 |
|------|------|-----|
| L1 | 즉각 대응 | RDS 연결 상한, 5xx 급증 |
| L2 | 압박 경고 | RDS CPU 80% 이상 |
| L3 | 조기 경보 | CPU 크레딧 |

- 대응 방식도 두 가지로 구분
  - **자동 대응**: ASG 스케일링, EC2 Recover
  - **수동 대응**: Slack 알림을 받은 담당자가 원인 확인
- 계층별 로그 설계

| 계층 | 로그 | 용도 |
|------|------|------|
| WEB (Apache) | access / error log | 요청 확인, ProxyPass 실패 원인 |
| WAS (Tomcat) | catalina.out, access log | 5xx 스택트레이스 |
| RDS | error / slow query log | 쿼리 지연, 연결 실패 원인 |
| ALB | access log | 요청 단위 추적 (지표는 집계값) |
| ASG | Activity History | 어떤 알람으로 스케일아웃/인 했는지 |


## 5. 부하 테스트 (JMeter)

- 테스트 플랜: [`src/test/jmeter/petclinic_test_plan.jmx`](src/test/jmeter/petclinic_test_plan.jmx)
- 시나리오 요청: 메인, 보호자 검색·목록·상세, 수의사 목록, 방문 기록 조회·등록(POST)

**단계 설계** (아래 VU·RPS는 목표로 잡은 설계값입니다)

| 단계 | VU | RPS | 시간 | 목적 |
|------|----|-----|------|------|
| 1. 평시 | 20 | 2 | 3분 | 기준선 측정 |
| 2. 완만한 증가 | 20 → 200 | 120 | 5분 | 예측 가능한 증가에 과잉 반응하지 않는지 |
| 3. 급증(피크) | 1,300 | 500 | 15분 (램프업 90초) | 스케일아웃 유도 |
| 4. 마감 후 하강 | 1,300 → 500 | 192 | 5분 | 단계적 감소 |
| 5. 감소 | 500 → 250 | 100 | 5분 | 스케일인 유도 |
| 6. 평시 복귀 | 250 → 20 | 2 | 15분 | 최소 인스턴스로 줄어드는지 |

**대시보드에서 확인한 것**
- 요청이 몰린 구간에 WEB과 WAS가 각각 **2대에서 4대로** 늘었습니다.

## 6. 트러블슈팅

### NAT Gateway 교체 후 외부 연결 끊김

- **상황**: 비용을 줄이려고 NAT Gateway를 지우고 새로 만든 직후, WAS에서 mysql-client 설치가 실패했습니다. DB 연결 확인이 멈췄습니다.
- **원인 찾기**: WAS에서 RDS 3306 포트는 연결됐습니다. 그래서 내부 통신과 보안그룹은 정상이라고 봤습니다. 외부 주소로 보낸 요청은 시간 초과가 났습니다. 문제를 인터넷으로 나가는 경로로 좁혔습니다.
- **원인**: Private 라우팅 테이블의 기본 경로(0.0.0.0/0)가 이미 지운 예전 NAT Gateway를 가리키고 있었습니다.
- **해결**: 기본 경로를 새 NAT Gateway로 바꾼 뒤, 외부 연결과 mysql-client 설치가 되는 것을 확인했습니다.
- **재발 방지**: NAT 교체 순서를 3단계로 정리했습니다. 새 NAT 만들기 → 모든 Private 라우팅 테이블 바꾸기 → 외부 연결 확인.

### 그 밖의 이슈 (팀)

| 이슈 | 영역 |
|------|------|
| SSM 접속 이슈 | 접속 |
| WEB ↔ WAS 연동 실패 / Timeout | WEB·WAS |
| IAM 인스턴스 프로파일 S3 권한 누락 | IAM |
| 도메인 연결 후 504 Gateway Timeout | 네트워크·ALB |
| CloudFront 이미지 접근 시 403 AccessDenied | CloudFront·S3 |

## 7. 결과와 회고

- 자원을 새로 만들 때는 그 자원을 쓰던 설정까지 함께 확인해야 한다는 것을 배웠습니다.
- 문제가 생기면 되는 것과 안 되는 것을 나눠 보면 원인을 더 빨리 찾을 수 있었습니다.

**추후 보완할 점**
- 일부 IAM 사용자가 Admin 권한이라, 역할별로 권한을 나누고 최소 권한을 적용하려 합니다.
- DB 비밀번호 같은 민감 정보는 Parameter Store에서 Secrets Manager로 옮겨 자동 교체를 적용하려 합니다.

---

<details>
<summary>원본 PetClinic 실행 방법 (강의 제공 README)</summary>

## Running petclinic locally

### Tomcat 설치 및 Start
Tomcat 설치 가이드를 참조하여 Tomcat 설치 후, tomcat-users.xml 에 User 및 Role 추가

[ Ubuntu 18.04 : Tomcat 9 설치하는 방법 ](https://jjeongil.tistory.com/1351)

Tomcat User 및 Role 추가

```
# $TOMCAT_HOME/conf/tomcat-users.xml 파일에 아래 행들을 추가

    <role rolename="manager-script"/>
    <role rolename="manager-gui"/>
    <role rolename="manager-jmx"/>
    <role rolename="manager-status"/>
    <user username="tomcat" password="tomcat" roles="manager-gui,manager-script,manager-status,manager-jmx"/>
```

Tomcat 을 실행 ( 위의 Tomcat 설치 가이드를 통해서 이미 실행되어 있는 경우에는 Skip )

```
$TOMCAT_HOME/bin/catalina.sh start
```

### Tomcat 배포 ( H2 In-memory Database 활용 )
```
git clone https://github.com/SteveKimbespin/petclinic_btc.git 
cd petclinic_btc
./mvnw tomcat7:deploy
```

You can then access petclinic here: [http://localhost:8080/petclinic](http://localhost:8080/petclinic)

<img width="1042" alt="petclinic-screenshot" src="https://cloud.githubusercontent.com/assets/838318/19727082/2aee6d6c-9b8e-11e6-81fe-e889a5ddfded.png">

### 외부에 구성한 MySQL Database 연결 방법

MySQL 을 각 CSP 의 DB Service 로 구성
  - database 명 : petclinic  
  - db user 및 password 설정

MySQL database 접속 설정을 하기 위해, pom.xml 파일에 정의 된 'MySQL' profile 을 아래와 같이 수정후, 재배포(redeploy)한다.
  - jdbc.url 부분에 정의되어 있는 DNS 또는 IP Address 를 연결하고자 하는 MySQL IP 로 변경한다. ( 필요시 database 도 수정)
  - db 접속 User ID 및 Password 수정

```
<properties>
    <jpa.database>MYSQL</jpa.database>
    <jdbc.driverClassName>com.mysql.cj.jdbc.Driver</jdbc.driverClassName>
    <jdbc.url>jdbc:mysql://localhost:3306/petclinic?useUnicode=true</jdbc.url>
    <jdbc.username>petclinic</jdbc.username>
    <jdbc.password>petclinic</jdbc.password>
</properties>
```      

Tomcat 에 재배포

```
# 기존에 배포되어 있는 환경에 MySQL 연결 설정 수정후, 재배포 하는 경우
./mvnw tomcat7:redeploy -P MySQL

# 최초 배포하는 경우
./mvnw tomcat7:deploy -P MySQL
```


You can then access petclinic here: [http://localhost:8080/petclinic](http://localhost:8080/petclinic)






</details>

## License

원본 Spring PetClinic과 동일하게 [Apache License 2.0](LICENSE.txt)을 따릅니다.
