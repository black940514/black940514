# 안녕하세요, 김태연입니다

### AI Engineer | VLM · AI 에이전트 · 객체 탐지

도로 CCTV의 돌발상황을 판정하는 VLM과 객체 탐지 모델을 학습하고 평가해 현장 운영에 올렸습니다. 개인 프로젝트로는 의료 AI 에이전트를 만들고, 잘못된 처방을 막는지 직접 평가했습니다.

**[포트폴리오 보기](https://black940514.github.io/portfolio/)**

---

### 기술

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Qwen3-VL](https://img.shields.io/badge/Qwen3--VL-615CED?style=for-the-badge)
![LoRA](https://img.shields.io/badge/LoRA_·_QLoRA-8A2BE2?style=for-the-badge)
![vLLM](https://img.shields.io/badge/vLLM-2563EB?style=for-the-badge)
![AI Agent](https://img.shields.io/badge/AI_Agent-1C3C3C?style=for-the-badge)
![RT-DETRv2](https://img.shields.io/badge/RT--DETRv2-0B7A55?style=for-the-badge)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

### 대표 프로젝트

#### 1. VLM 돌발상황 판정
객체 탐지가 올린 CCTV 이벤트를 VLM이 다시 보고 유형을 판정합니다.
* **결과:** 정확도 39.7% → **92.6%** (평가영상 272건, 1회 추론)
* **방법:** Qwen3-VL-8B QLoRA 파인튜닝, 판정 대상을 빨간 박스와 확대 화면으로 지정
* **운영:** 4-bit 양자화로 추론 VRAM 58% 감소

#### 2. 잘못된 처방을 막는 의료 AI 에이전트 (개인 프로젝트)
환자 기록을 조회하고 처방하는 에이전트입니다. 합성 환자 데이터로 평가했습니다.
* **결과:** 잘못된 요청을 처방한 횟수 22 → **1회** (180회 중, 가드레일 끔 → 켬)
* **방법:** agent 루프, 업무별 도구 9개, 처방 직전 가드레일
* **복구:** 저장 응답이 끊긴 시험 180회 모두 등록 완료

#### 3. 도로 CCTV 객체 탐지와 학습 파이프라인
* **결과:** 72시간 국가 공인평가 정탐지율 **100%**, 오탐지 **0건** (R50), 운영 모델(R34)은 현장 671대에서 사용
* **방법:** 자동 라벨링, 사람 검수, 재학습, 비교 평가를 잇는 파이프라인

#### 4. 번호판 인식 실패 복구 (차량 Re-ID)
* **결과:** 실패 53,338건 중 **71.7%** 자동 복구, 층화 표본 1,000건 검수 정확도 97.3% (시범 운영 10일)
* **논문:** ITS World Congress 2026 Technical Paper, 제1저자 발표

---

### 공개 코드와 영상

* [컴퓨터비전 데모 영상](https://black940514.github.io/cv-portfolio-demos/)
* [수술 영상으로 혈관 지도 만들기](https://github.com/black940514/fetoscopy-vessel-map)
* [다중 객체 추적 알고리즘 비교](https://github.com/black940514/MOT-Algorithm-Study)

### 연락처

* **Email:** xodus4352@naver.com
* **Blog:** [ty-analyst.tistory.com](https://ty-analyst.tistory.com)
