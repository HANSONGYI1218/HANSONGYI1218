<h1 align="center">안녕하세요, 한송이입니다 👋</h1>

<p align="center">
  <strong>웹 서비스를 만들고, 데이터 처리와 배포·장애 복구까지 연결합니다.</strong>
</p>

<p align="center">
  <a href="https://github.com/HANSONGYI1218"><img alt="GitHub 프로필" height="27" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="mailto:hhan1218@naver.com"><img alt="이메일 보내기" height="27" src="https://img.shields.io/badge/Email-176A54?style=for-the-badge&logo=maildotru&logoColor=white"></a>
  <a href="https://github.com/DevOops-Team"><img alt="DevOops 팀 저장소" height="27" src="https://img.shields.io/badge/DevOops-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"></a>
</p>

## 🚀 현대오토에버 팀 프로젝트 · DevOops

**GPU Failover**는 AWS EKS에서 GPU 학습이 중단되면, 마지막으로 승인된 체크포인트부터 다른 클러스터에서 학습을 이어가는 시스템입니다.

**제가 기여한 부분**

- **복구 제어** · Kubernetes 복구 컨트롤러에서 사용자 취소가 접수된 작업의 자동 재제출과 복구 완료 처리를 차단했습니다. [K8s PR](https://github.com/DevOops-Team/K8s/pull/199)
- **운영자 화면** · 복구 작업 목록과 실행 세대별 타임라인을 개선하고, 장애 이력에서 학습 Pod 로그를 조회할 수 있게 했습니다. [Frontend PR](https://github.com/DevOops-Team/Frontend/pull/130) · [Backend PR](https://github.com/DevOops-Team/Backend/pull/86)
- **자격 증명 교체** · Vault로 PostgreSQL 계정의 비밀번호를 주기적으로 교체하고, Kubernetes Secret 동기화부터 백엔드 재시작까지 연결했습니다. [IaC PR](https://github.com/DevOops-Team/IaC/pull/122) · [GitOps PR](https://github.com/DevOops-Team/Gitops/pull/204)

[팀 저장소](https://github.com/DevOops-Team) · [복구 컨트롤러](https://github.com/DevOops-Team/K8s)

## 📌 주요 프로젝트

| 프로젝트 | 설명 | 저장소 |
| --- | --- | --- |
| **퍼디즈 · Furdiz** | 희망 조건과 동물 특성을 점수화해서 임시보호자를 매칭하고, 돌봄 기록을 공유하는 웹 서비스 | [Frontend](https://github.com/HANSONGYI1218/pet-fostering-front-app) · [Backend](https://github.com/HANSONGYI1218/pet-postering-server-app) |
| **알림톡 포맷 매니저** | 예약 엑셀의 날짜와 열 형식을 통일하고, 취소·중복 데이터를 걸러 카카오 알림톡 발송용 포맷으로 변환 | [kakao-alimtalk](https://github.com/HANSONGYI1218/kakao-alimtalk) |
| **보안 활동 포트폴리오** | 보안 학습과 활동을 정리한 Next.js 포트폴리오 | [security-portfolio](https://github.com/HANSONGYI1218/security-portfolio) |
| **한번 · HanBun** | 한국기술교육대학교 학생들의 즉석 모임과 채팅을 지원하는 서비스 | [Thunder-Server](https://github.com/Koreatech-Thunder/Thunder-Server) |
| **Digital Twin** | 협동로봇과 가상 시뮬레이션을 연동한 원격제어 실습 | [DigitalTwin](https://github.com/HANSONGYI1218/DigitalTwin) |

## 🛠 기술 스택

| 영역 | 프로젝트에서 사용한 도구 |
| --- | --- |
| **웹** | TypeScript · React · Next.js · Node.js · Tailwind CSS |
| **데이터·자동화** | PostgreSQL · Prisma · Redis · Zod · 엑셀 파싱 및 검증 |
| **인프라·운영** | AWS EKS · Kubernetes · Argo CD · Vault · Ansible · Vercel |

## 📊 GitHub 활동

<p align="center">
  <a href="https://github.com/HANSONGYI1218">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=HANSONGYI1218&amp;theme=github_dark">
      <img width="46%" alt="한송이의 GitHub 기여 통계" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=HANSONGYI1218&amp;theme=github">
    </picture>
  </a>
  <a href="https://github.com/HANSONGYI1218?tab=repositories">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=HANSONGYI1218&amp;theme=github_dark">
      <img width="46%" alt="저장소 수 기준 주요 프로그래밍 언어" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=HANSONGYI1218&amp;theme=github">
    </picture>
  </a>
</p>
