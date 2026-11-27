<div align="center">
  2026WebCapstone
  <h1> ⏯ YouTool ⏹ </h1>

💻 유튜브 채널 관리 도우미

<img width="845" alt="2026WebCapstone YouTool 소개 이미지" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/overview.png" />

</div>

# **📖 Table of Contents**
- [Introduction](#-introduction)
- [Demo](#demo)
- [System-Architecture](#-system-architecture)
- [ERD](#-erd)
- [API](#-api)
- [Monitoring](#-monitoring)
- [How To Start](#-how-to-start)

# 📣 Introduction

## YouTool 유튜브 채널 관리 도우미

- 자동화된 채널 영상 정보 수집
- 영상별 댓글 반응 분석
- 썸네일 유형 별 시청자 반응 분석
- 경쟁채널 등록 및 분석/비교

# 🎥Demo

# 온보딩 페이지

![Image](https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/onboarding.gif)

# 메인 페이지

연결한 유튜브 채널의 영상 목록과 반응 지표를 확인할 수 있습니다.

![YouTool 메인 화면 예시](https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/dashboard.png)

# 댓글 분석 페이지

영상별 댓글의 긍정·부정 반응을 요약하고, 댓글 목록을 키워드로 검색할 수 있습니다.

# 썸네일 분석 페이지
<img width="3684" height="1823" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/thumbnails.png" />

# 경쟁 채널 분석 페이지
<img width="3628" height="1771" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/competitors-1.png" />
<img width="3600" height="1759" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/competitors-2.png" />
<img width="3593" height="1757" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/competitors-3.png" />
<img width="3575" height="1770" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/competitors-4.png" />

# **💻 System Architecture**

<img width="963" height="550" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/architecture.png" />

# 🛠️ Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| **Frontend** | [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white)](https://www.typescriptlang.org/) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) [![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=black)](https://reactjs.org/) [![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=TailwindCSS&logoColor=white)](https://tailwindcss.com/) [![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=Vite&logoColor=white)](https://vitejs.dev/) |
| **Backend** | [![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white)](https://nodejs.org/ko) [![BullMQ](https://img.shields.io/badge/BullMQ-E74C3C?style=for-the-badge&logo=redis&logoColor=white)](https://docs.bullmq.io/) [![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/) |
| **DevOps** | [![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=Nginx&logoColor=white)](https://www.nginx.com/) [![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white)](https://www.docker.com/) [![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=GitHubActions&logoColor=white)](https://github.com/features/actions) [![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/) [![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=GoogleCloud&logoColor=white)](https://cloud.google.com/) |
| **Monitoring** | [![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=Grafana&logoColor=white)](https://grafana.com/) [![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)](https://prometheus.io/) [![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=Alertmanager&logoColor=white)](https://prometheus.io/docs/alerting/latest/alertmanager/) ![cAdvisor](https://img.shields.io/badge/cAdvisor-2E7D32?style=for-the-badge&logo=cAdvisor&logoColor=white) |
| **etc** | [![n8n](https://img.shields.io/badge/n8n-FF6353?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/) [![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=Slack&logoColor=white)](https://slack.com/) [![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white)](https://www.notion.so/) [![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=Figma&logoColor=white)](https://www.figma.com/) [![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=white)](https://swagger.io/) [![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=Medium&logoColor=white)](https://medium.com/) |

# 💾 ERD

<img width="2048" height="908" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/erd.png" />

# ✨ API

<img width="1432" height="1383" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/api-1.png" />
<img width="1431" height="1299" alt="image" src="https://raw.githubusercontent.com/2026WebCapstone/.github/main/profile/assets/api-2.png" />

# 📊 Monitoring

# 🚀 How to Start

1. Clone The Repository
    ```
    git clone https://github.com/2026WebCapstone/backend.git
    git clone https://github.com/2026WebCapstone/frontend.git
    ```

2. ENV Setting

    `DATABASE_URL`에는 [대상 백엔드의 Docker Compose 설정](https://github.com/2026WebCapstone/backend/blob/main/docker-compose.yml)에 맞는 PostgreSQL 사용자, 비밀번호, 데이터베이스 이름을 입력합니다.
    
    ```
    GOOGLE_CLIENT_ID=
    GOOGLE_CLIENT_SECRET=
    JWT_SECRET=
    JWT_EXPIRES_IN=
    ```
    
    ```
    PORT=8000
    NODE_ENV=development
    ```
    
    ```
    FRONTEND_URL=http://localhost
    DATABASE_URL="postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@postgres:5432/<POSTGRES_DB>"
    ```
    
    ```
    OPENAI_API_KEY=
    GOOGLE_API_KEY=
    ```
