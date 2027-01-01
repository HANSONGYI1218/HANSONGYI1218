<h1 align="center">안녕하세요, 한송이입니다 👋</h1>

<p align="center">
  <strong>DevOps · Cloud Infrastructure</strong><br>
  Kubernetes 환경에서 장애 복구 흐름을 구현하고, 배포와 반복 운영 작업을 자동화합니다.
</p>

<p align="center">
  <a href="https://github.com/HANSONGYI1218"><img alt="GitHub 프로필" height="27" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="mailto:hhan1218@naver.com"><img alt="이메일 보내기" height="27" src="https://img.shields.io/badge/Email-176A54?style=for-the-badge&logo=maildotru&logoColor=white"></a>
  <a href="https://github.com/DevOops-Team"><img alt="DevOops 팀 저장소" height="27" src="https://img.shields.io/badge/DevOops-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"></a>
</p>

## 🚀 현대오토에버 팀 프로젝트

### 1차 · AutoTrace | 컨테이너 배포 자동화

자동차 고장 진단 코드(DTC)의 등록·변경과 조회 서비스를 분리한 프로젝트입니다. [AutoTrace 저장소](https://github.com/HANSONGYI1218/autoever-autotrace)

**기여한 부분**

- **이미지 빌드 자동화** · GitHub Actions와 Docker Buildx로 AMD64·ARM64 컨테이너 이미지를 빌드하고 Docker Hub에 게시하는 워크플로를 구성했습니다. [GitHub Actions 워크플로](https://github.com/HANSONGYI1218/autoever-autotrace/tree/main/.github/workflows)
- **Kubernetes 배포와 영속 스토리지** · 서비스 배포 설정, Ingress, 헬스 체크를 구성하고 MariaDB·MongoDB의 데이터를 NFS CSI 기반 볼륨에 저장하도록 구성했습니다. [Kubernetes 매니페스트](https://github.com/HANSONGYI1218/autoever-autotrace/tree/main/k8s)

### 2차 · DevOops! | GPU Failover

**GPU Failover**는 AWS EKS에서 GPU 학습이 중단되면 마지막으로 승인된 체크포인트부터 다른 클러스터에서 학습을 재개하는 시스템입니다.

**기여한 부분**

- **Kubernetes 장애 복구** · 복구 컨트롤러에서 사용자가 취소한 작업의 자동 재제출과 복구 완료 처리를 차단했습니다. [K8s PR](https://github.com/DevOops-Team/K8s/pull/199)
- **운영 로그 조회** · Backend가 Loki에서 학습 Pod 로그를 조회하도록 API와 배포 설정을 연결해, 장애 이력에서 관련 로그를 확인할 수 있게 했습니다. [Backend PR](https://github.com/DevOops-Team/Backend/pull/86) · [GitOps PR](https://github.com/DevOops-Team/Gitops/pull/195)
- **Vault 기반 자격 증명 교체** · PostgreSQL 계정 비밀번호를 7일 주기로 교체하도록 구성하고, Vault Secrets Operator의 Kubernetes Secret 동기화와 백엔드 자동 재시작까지 연결했습니다. [IaC PR](https://github.com/DevOops-Team/IaC/pull/122) · [GitOps PR](https://github.com/DevOops-Team/Gitops/pull/204)

## 📌 주요 프로젝트

| 프로젝트 | 설명 | 저장소 |
| --- | --- | --- |
| **DevOops! · GPU Failover** | 현대오토에버 팀 프로젝트. AWS EKS 기반 GPU 학습 장애 복구와 운영 자동화 | [팀 저장소](https://github.com/DevOops-Team) · [K8s](https://github.com/DevOops-Team/K8s) · [GitOps](https://github.com/DevOops-Team/Gitops) · [IaC](https://github.com/DevOops-Team/IaC) |
| **알림톡 데이터 자동화** | 예약 엑셀의 날짜와 열 형식을 통일하고, 취소·중복 데이터를 걸러 카카오 알림톡 발송용 포맷으로 변환 | [kakao-alimtalk](https://github.com/HANSONGYI1218/kakao-alimtalk) |
| **퍼디즈 · Furdiz 서버** | 보호동물 임시보호 매칭 서비스의 API와 데이터 처리 | [Backend](https://github.com/HANSONGYI1218/pet-postering-server-app) |
| **한번 · HanBun 서버** | 한국기술교육대학교 학생들의 즉석 모임과 실시간 채팅을 지원하는 서버 | [Thunder-Server](https://github.com/Koreatech-Thunder/Thunder-Server) |
| **보안 취약점 실습** | 보안 취약점을 실습하고 분석 내용을 정리한 기록 | [security-portfolio](https://github.com/HANSONGYI1218/security-portfolio) |

## 🛠 기술 스택

| 영역 | 프로젝트에서 사용한 도구 |
| --- | --- |
| **클라우드·컨테이너** | AWS EKS · Kubernetes · Docker |
| **배포·인프라 관리** | Argo CD · Ansible · GitHub Actions |
| **운영·보안** | HashiCorp Vault · Vault Secrets Operator · Grafana Loki · PostgreSQL |
| **자동화·백엔드** | Python · Go · TypeScript · Node.js |

## 📊 GitHub 활동

<p align="center">
  <a href="https://github.com/HANSONGYI1218">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=HANSONGYI1218&amp;theme=github_dark">
      <img width="100%" alt="한송이의 GitHub 기여 활동" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=HANSONGYI1218&amp;theme=github">
    </picture>
  </a>
</p>
