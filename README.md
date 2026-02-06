# AI-SCI: AI for Scientific Computing

> 과학 컴퓨팅을 위한 AI 도구 문서 및 워크플로우 모음

---

## 개요

이 저장소는 과학 연구에서 사용되는 AI/ML 도구, 생물정보학 소프트웨어, 분자 시각화 도구 등의 문서와 예제를 포함합니다.

## 목차

### 단백질 구조 분석
- [FoldMason & PyMOL 가이드](docs/FOLDMASON_PYMOL_GUIDE.md) - 단백질 구조 정렬 및 시각화

### 계획된 문서
- [ ] AlphaFold 사용 가이드
- [ ] Molecular Dynamics (GROMACS, AMBER) 가이드
- [ ] 배터리 시뮬레이션 (PyBaMM) 가이드
- [ ] 기계학습 워크플로우

## 프로젝트 구조

```
AI-SCI/
├── docs/                 # 문서
│   └── FOLDMASON_PYMOL_GUIDE.md
├── scripts/              # 유틸리티 스크립트
├── examples/             # 예제 코드
└── README.md
```

## 설치 및 환경

각 도구별 설치 방법은 해당 문서를 참조하세요.

### Conda 환경 (권장)

```bash
# 환경 생성
conda create -n ai-sci python=3.10
conda activate ai-sci

# 공통 도구 설치
conda install -c conda-forge -c bioconda foldmason pymol-open-source
```

## 기여

문서 개선 및 새로운 도구 문서 추가를 환영합니다.

## 라이선스

MIT License

---

*마지막 업데이트: 2026-02-05*
