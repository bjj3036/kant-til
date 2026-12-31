# KANT Private LLM Engineer TIL

**KANT Private LLM Engineer 부트캠프** 기간 동안 매일 학습한 개념, 실습, 트러블슈팅을 정리하는 TIL(Today I Learned) 저장소입니다.

## 디렉터리 구조

```text
kant-til/
├── README.md                      # 저장소 소개 및 월별 TIL 목차
├── AGENTS.md                      # 작성·보안·목차 관리 규칙
├── templates/
│   └── til-template.md            # 일일 TIL 기본 템플릿
├── .agents/
│   └── skills/
│       ├── til-write/SKILL.md     # 일일 TIL 작성·보강 및 목차 갱신 스킬
│       └── til-review/SKILL.md    # 문서 퇴고·보안 점검·목차 동기화 스킬
└── til/
    └── YYYY-MM/
        ├── YYYY-MM-DD.md          # 일일 TIL 문서
        └── assets/                # 이미지 첨부 시 사용 (YYYY-MM-DD-<desc>.png)
```

## 작성 원칙

- **하루 1파일**: `til/YYYY-MM/YYYY-MM-DD.md` 형식으로 기록합니다.
- **문제 해결 & 의사결정 중심**: 단순 개념 나열을 넘어 배경, 트레이드오프, 문제 해결 과정(문제 → 원인 → 해결 → 결과)을 남깁니다.
- **공개 안전성**: API 키·토큰·내부 주소 등 민감정보를 제외하고, 학습 내용을 본인의 언어로 재구성합니다.

## TIL 목차

<!-- TIL-INDEX:START -->
### 2026-12

| 날짜 | 제목 | 태그 |
| --- | --- | --- |
| 2026-12-31 | [지수·로그·삼각함수 미분, 다변수 연쇄법칙·오차역전파 및 해석적·수치적 미분 실습](til/2026-12/2026-12-31.md) | `calculus`, `chain-rule`, `backpropagation`, `numerical-differentiation`, `gradient-check`, `mse` |
| 2026-12-30 | [NumPy 행렬 크기(shape) 변환·브로드캐스팅 및 미분과 경사하강법](til/2026-12/2026-12-30.md) | `numpy`, `broadcasting`, `calculus`, `derivative`, `chain-rule`, `gradient-descent` |
| 2026-12-29 | [행렬 연산과 딥러닝](til/2026-12/2026-12-29.md) | `linear-algebra`, `matrix`, `transpose`, `rank`, `deep-learning`, `neural-network` |
| 2026-12-28 | [벡터, 내적, 노름, 코사인 유사도와 NumPy 실습](til/2026-12/2026-12-28.md) | `numpy`, `vector`, `linear-algebra`, `dot-product`, `norm`, `cosine-similarity` |
| 2026-12-24 | [벡터의 차, 스칼라곱 성질 및 내적](til/2026-12/2026-12-24.md) | `vector`, `linear-algebra`, `scalar-multiplication`, `dot-product` |
| 2026-12-23 | [임베딩 기법, 프롬프트 엔지니어링·프롬프팅 패턴 및 벡터 기초](til/2026-12/2026-12-23.md) | `embedding`, `prompt-engineering`, `rtccf`, `prompting`, `chain-of-thought`, `vector` |
| 2026-12-22 | [AI Literacy 및 Python 기초 (문자열·반복문)](til/2026-12/2026-12-22.md) | `ai-literacy`, `deep-learning`, `gan`, `llm`, `transformer`, `python` |
| 2026-12-21 | [Git·GitHub 원격 저장소·PR 및 AI Literacy 기초](til/2026-12/2026-12-21.md) | `git`, `github`, `pull-request`, `gitignore`, `ai-literacy`, `llm` |
| 2026-12-18 | [Git 동작 원리, 커밋·브랜치 워크플로우 및 변경 되돌리기](til/2026-12/2026-12-18.md) | `git`, `version-control`, `dvcs`, `workflow`, `branch` |
| 2026-12-17 | [리눅스 기본 커맨드와 Git 버전 관리 기초](til/2026-12/2026-12-17.md) | `linux`, `git`, `github`, `version-control` |
<!-- TIL-INDEX:END -->
