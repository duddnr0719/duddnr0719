<!-- Profile README — https://github.com/duddnr0719 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="100%" alt="Youngwook Park (duddnr0719) — Medical Imaging AI · On-device LLM · GPU Infra">
  </picture>
</p>

<p align="center">
  의료 영상에서 신뢰할 수 있는 신호를 찾고, 그 연구가 돌아가는 인프라까지 직접 만듭니다.
</p>

<p align="center">
  <a href="mailto:duddnr0719@sch.ac.kr"><img src="https://img.shields.io/badge/Email-duddnr0719%40sch.ac.kr-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://duddnr0719.github.io"><img src="https://img.shields.io/badge/Blog-duddnr0719.github.io-222222?style=flat-square&logo=hugo&logoColor=white" alt="Blog"></a>
  <a href="https://doi.org/10.3390/jcm15239516"><img src="https://img.shields.io/badge/Paper-J.%20Clin.%20Med.%202026-0A66C2?style=flat-square&logo=doi&logoColor=white" alt="Paper"></a>
  <a href="https://github.com/SCH-EC-LAB"><img src="https://img.shields.io/badge/Lab-SCH--EC--LAB-0d9488?style=flat-square&logo=github&logoColor=white" alt="Lab"></a>
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#publications--awards">Publications</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#github-stats">Stats</a>
</p>

---

## About

순천향대학교 효율컴퓨팅 연구실(ECLab)에서 **흉부 CT·X-ray 의료 영상 AI**와 **엣지 디바이스 위의 LLM**을 연구합니다.
관심사는 "논문 수치"보다 **실제로 돌아가는 시스템** — Jetson에서 초당 몇 토큰이 나오는지, 모델이 병변을 보고 판단한 건지 촬영 장비를 외운 건지(shortcut) 같은 것들입니다.

- 🔬 **Medical Imaging** — 흉부 CT 호흡근 정량과 폐기능 연관 분석, 흉부 X선 결핵 진단, XAI(Grad-CAM) 기반 shortcut·누수 검증
- 🧠 **On-device LLM** — 1-bit/저비트 양자화, llama.cpp + CUDA, NVIDIA Jetson 배포
- 📡 **Edge & IoT** — 멀티모달 센서 이상 탐지, GRPO 기반 강화학습 튜닝
- 🛠️ **Infra** — Slurm GPU 클러스터 구축·운영, LLM 에이전트용 Slurm MCP 서버, Docker 재현 환경

## Publications & Awards

- **Pectoralis Muscle Mass on Routine Chest CT and Its Association with Diffusing Capacity: A Retrospective Cross-Sectional Study** — *J. Clin. Med.* 2026, 15(23), 9516 (제1저자) · [doi:10.3390/jcm15239516](https://doi.org/10.3390/jcm15239516)
- **Edge-Deployed LLM for Multi-Modal IoT Sensor Anomaly Detection** — MIRU 2026 Track B 포스터, 나가사키 (제1저자)
- **Auditing a Slurm MCP Tool That LLM Agents Call: A Single-Cluster, Single-Model Case Study** — 제1저자, 투고 준비 중 · [원고·데이터](https://github.com/SCH-EC-LAB/slurm-mcp-paper-release) · [doi:10.5281/zenodo.24919621](https://doi.org/10.5281/zenodo.24919621)
- 🥈 순천향대학교 공과대학 **은상** (2026.11) — 스마트 주차 실시간 관제 · VLM 안내 시스템 (캡스톤 디자인)

## Featured Projects

| Project | What it is | Stack |
|---|---|---|
| **[slurm-mcp](https://github.com/SCH-EC-LAB/slurm-mcp)** | AI 에이전트가 호출 사용자 권한으로 Slurm에 잡을 제출하는 per-user stdio MCP 서버 — 특권 데몬·서비스 토큰 없이 가드레일과 GPU failover 제공 | `Python` `MCP` `Slurm` |
| **[bonsai-27b-jetson](https://github.com/duddnr0719/bonsai-27b-jetson)** | 27B 1-bit LLM(PrismML Bonsai)을 Jetson Orin NX 16GB에서 CUDA 가속으로 구동하는 셋업 가이드 + 벤치마크 | `llama.cpp` `CUDA` `Shell` |
| **[mmtb-task2-tb-cxr](https://github.com/duddnr0719/mmtb-task2-tb-cxr)** | TREAT-MMTB 2026 Task 2 — 흉부 X선 결핵 진단. modality shortcut 누수를 진단하고, 크롭 없이도 폐를 보는 DenseNet121-xrv 모델로 Docker 제출본 구성 | `PyTorch` `DenseNet121-xrv` `Docker` |
| **[edge-llm-iot-anomaly](https://github.com/duddnr0719/edge-llm-iot-anomaly)** | GRPO로 튜닝한 Qwen2.5-3B를 Jetson Orin NX 16GB에 올려 실시간 멀티모달 센서 이상 탐지 (MIRU 2026 포스터) | `TRL/GRPO` `Qwen2.5` `Jetson` |
| **[f1-project](https://github.com/duddnr0719/f1-project)** | F1 규정·데이터 RAG 챗봇 — FIA 규정 PDF 임베딩 + 실시간 레이스 데이터, LangGraph ReAct 에이전트, SSE 스트리밍 | `FastAPI` `LangGraph` `ChromaDB` |
| **[Study](https://github.com/duddnr0719/Study)** | 학습·사이드 프로젝트 로그 — Spring Boot CRUD API, K8s GPU 배포 프리셋, arXiv 아카이버 | `Spring` `K8s` `Python` |

## Tech Stack

<table>
  <tr>
    <td><b>AI / ML</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
      <img src="https://img.shields.io/badge/Hugging%20Face%20TRL-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face TRL">
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph">
      <img src="https://img.shields.io/badge/llama.cpp-555555?style=flat-square" alt="llama.cpp">
    </td>
  </tr>
  <tr>
    <td><b>Edge / GPU</b></td>
    <td>
      <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
      <img src="https://img.shields.io/badge/Jetson%20Orin%20NX-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Jetson Orin NX">
      <img src="https://img.shields.io/badge/Slurm-005EB8?style=flat-square&logo=linux&logoColor=white" alt="Slurm">
    </td>
  </tr>
  <tr>
    <td><b>Infra</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
    </td>
  </tr>
  <tr>
    <td><b>Backend / Web</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
      <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
      <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
    </td>
  </tr>
</table>

## GitHub Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=duddnr0719&amp;show_icons=true&amp;hide_border=true&amp;include_all_commits=true&amp;hide_rank=true&amp;theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=duddnr0719&amp;show_icons=true&amp;hide_border=true&amp;include_all_commits=true&amp;hide_rank=true&amp;theme=default">
    <img height="150" src="https://github-readme-stats.vercel.app/api?username=duddnr0719&amp;show_icons=true&amp;hide_border=true&amp;include_all_commits=true&amp;hide_rank=true&amp;theme=default" alt="GitHub stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=duddnr0719&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=duddnr0719&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=default">
    <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=duddnr0719&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=default" alt="Top languages">
  </picture>
</p>

---

<p align="center"><sub>Currently working on chest CT/X-ray imaging and CXR model interpretability.</sub></p>
