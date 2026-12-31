# TIL Tag Registry (`TAGS.md`)

이 문서는 **KANT Private LLM Engineer TIL** 저장소의 **단일 태그 표준(Single Source of Truth)**이다.
태그가 중구난방으로 늘어나는 것을 방지하고, 추후 **포트폴리오 작성 시 핵심 태그만으로 관련 TIL을 일괄 추출**할 수 있도록 표준 태그 체계와 운영 규칙을 정의한다.

---

## 1. 태그 운영 원칙

1. **표준 태그만 사용 (Controlled Vocabulary)**
   - 모든 TIL의 frontmatter `tags`는 반드시 아래 **표준 태그(Canonical Tag)** 목록에서만 선택한다.
2. **적정 개수 유지 (2~4개 권장, 최대 5개)**
   - 하루 학습의 핵심 도메인·기술 축을 대표하는 **2~4개** 태그를 선택한다. (최대 5개 초과 금지)
3. **명명 규칙**
   - 영문 소문자 `kebab-case` 사용 (예: `prompt-engineering`, `linear-algebra`).
   - 단수형 우선, 약어는 업계 표준일 때만 사용 (`llm`, `rag`, `mcp`, `gpu-infra`, `mlops`).
4. **태그 vs 본문 키워드 구분 기준**
   - **태그로 등록 O**: 포트폴리오의 **역량 축·프로젝트 주제·핵심 기술 스택**으로 묶어 검색할 가치가 있는 주제 (예: `rag`, `fine-tuning`, `llm-serving`, `linear-algebra`, `numpy`, `git`).
   - **태그로 등록 X (본문/`summary`에 기재)**: 단일 함수·메서드, 개별 수식·정리, 일회성 프레임워크 약어, 세부 옵션 (예: `transpose`, `rank`, `rtccf`, `gitignore`, `scalar-multiplication`, `mse`, `broadcasting`).
5. **신규 태그 추가 기준**
   - 기존 표준 태그로 표현할 수 없고, 앞으로 **2개 이상의 TIL** 또는 **포트폴리오 독립 항목**으로 재사용될 주제일 때만 추가한다.
   - TIL 작성 중 미등록 태그가 필요하면 임의로 추가하지 않고, ① 기존 표준 태그 매핑을 우선 검토하고 ② 꼭 필요할 때만 사용자 확인 후 이 문서에 먼저 등록한다.

---

## 2. 표준 태그 체계 (포트폴리오 역량 축별)

### A. 개발 환경 & 협업 (Dev Environment)
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `linux` | 리눅스 CLI, 쉘, 파일·디렉터리·권한 관리, 프로세스 |
| `git` | Git 버전 관리, 커밋·브랜치 워크플로우, GitHub 원격 저장소·PR·`.gitignore` |
| `python` | Python 문법, 자료구조, 표준 라이브러리, 가상환경·패키징 |
| `docker` | 컨테이너, Dockerfile, 이미지 빌드, Docker Compose |

### B. 수학 & 데이터 기초 (Math & Data Foundations)
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `linear-algebra` | 벡터, 내적, 노름, 코사인 유사도, 행렬 연산, 전치·역행렬·Rank |
| `calculus` | 미분, 편미분, 연쇄법칙, 지수·로그·삼각함수 미분, 수치/해석적 미분 |
| `probability-statistics` | 확률, 분포, 통계, 정보이론(엔트로피, KL Divergence 등) |
| `numpy` | NumPy 배열, shape 변환(`reshape`, `transpose`), 브로드캐스팅, 벡터화 연산 |
| `pandas` | DataFrame 조작, 정형 데이터 전처리·집계 |

### C. 머신러닝 & 딥러닝 (ML & Deep Learning)
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `machine-learning` | 지도/비지도 학습, 손실함수, 일반화, 정규화, 모델 검증 |
| `deep-learning` | 신경망 구조, 오차역전파, 경사하강법, 활성화·최적화, 과적합 방지, 생성 모델 기초 |
| `pytorch` | PyTorch 텐서, Autograd, Dataset/DataLoader, 학습·추론 루프 |
| `transformer` | Attention, Self-Attention, Encoder/Decoder, Positional Encoding, Transformer 구조 |

### D. LLM 기초 & 프롬프트/임베딩 (LLM Core)
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `llm` | LLM 개요, 생성형 AI/AI Literacy, 토크나이저, 컨텍스트 윈도우, 모델 아키텍처 동향 |
| `prompt-engineering` | 프롬프트 설계, RTCCF, Zero/Few-shot, CoT, 구조화 출력, 시스템 프롬프트 |
| `embedding` | Word2Vec/GloVe/FastText, 문맥 임베딩, 임베딩 모델, 의미 기반 유사도 |

### E. RAG & 데이터 파이프라인 (RAG & Data Pipeline) — *포트폴리오 핵심*
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `rag` | RAG 아키텍처, 청킹(Chunking), 리트리버, 리랭킹(Reranking), 하이브리드 검색 |
| `vector-db` | 벡터 DB(FAISS, Chroma, Qdrant, Milvus 등) 인덱싱, ANN 검색, 메타데이터 필터링 |
| `data-engineering` | 문서 파싱(PDF/OCR/표 추출), 데이터 정제·전처리 파이프라인 |

### F. 파인튜닝 & 모델 최적화 (Fine-tuning & Optimization) — *포트폴리오 핵심*
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `fine-tuning` | SFT, PEFT(LoRA/QLoRA), DPO/RLHF, 파인튜닝 데이터셋 구축 및 학습 |
| `quantization` | PTQ/QAT, AWQ, GPTQ, GGUF, bitsandbytes 등 모델 경량화·압축 |
| `model-evaluation` | LLM/RAG 평가 지표(RAGAS 등), 벤치마크, LLM-as-a-Judge, 환각·품질 검증 |

### G. Private LLM 서빙 & 인프라 (Serving & Infra) — *포트폴리오 핵심*
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `llm-serving` | 추론 엔진(vLLM, Ollama, TGI, llama.cpp), KV Cache, PagedAttention, 배칭 최적화 |
| `gpu-infra` | CUDA, VRAM 관리, 멀티 GPU, 하드웨어 사이징 및 성능 프로파일링 |
| `mlops` | 모델 레지스트리, 배포 파이프라인, 모니터링, 로깅, CI/CD |
| `security-privacy` | Private LLM 보안, 온프레미스 격리, PII 마스킹, 접근 제어, 프롬프트 인젝션 방어 |

### H. AI Agent & 애플리케이션 (Agent & App) — *포트폴리오 핵심*
| 표준 태그 | 설명 및 포함 범위 |
| --- | --- |
| `ai-agent` | Tool Calling, ReAct, 멀티 에이전트, LangGraph/워크플로우 오케스트레이션 |
| `mcp` | Model Context Protocol(MCP) 서버·클라이언트 구현 및 연동 |
| `backend-api` | FastAPI 등 서빙 API, 스트리밍(SSE/WebSocket), 비동기 처리 |

### I. 포트폴리오 강조용 메타 태그 (Portfolio Meta — 선택)
포트폴리오에서 **설계·문제 해결·정량 검증(STAR)** 소재를 빠르게 추출하기 위해 필요 시 1개 이상 함께 부여한다.

| 표준 태그 | 사용 기준 |
| --- | --- |
| `project` | 미니 프로젝트·캡스톤의 아키텍처 설계, 구현, 통합 기록 |
| `troubleshooting` | 의미 있는 오류·병목 해결 기록 (`문제 → 원인 → 해결 → 결과` 포함 시) |
| `benchmark` | 모델·양자화·서빙 엔진·검색 전략 간 정량 비교 실험 기록 |

---

## 3. 별칭 / 통합 매핑표 (Alias → Canonical)

아래와 같은 세부 키워드나 중복 표현은 독립 태그로 만들지 않고 지정된 표준 태그로 통합한다.

| 비표준 / 세부 태그 (사용 금지) | 통합할 표준 태그 | 비고 |
| --- | --- | --- |
| `github`, `version-control`, `dvcs`, `workflow`, `branch`, `pull-request`, `gitignore` | `git` | 세부 개념은 본문/`summary`에 기록 |
| `vector`, `matrix`, `transpose`, `rank`, `scalar-multiplication`, `dot-product`, `norm`, `cosine-similarity` | `linear-algebra` | 선형대수 세부 연산 |
| `derivative`, `chain-rule`, `numerical-differentiation`, `gradient-check` | `calculus` | 미분 세부 개념 |
| `backpropagation`, `gradient-descent`, `neural-network`, `mse`, `gan` | `deep-learning` | 딥러닝 학습 원리·모델 세부 개념 |
| `broadcasting` | `numpy` | NumPy 세부 기능 |
| `ai-literacy` | `llm` | AI/LLM 기초 개론 |
| `rtccf`, `prompting`, `chain-of-thought`, `few-shot` | `prompt-engineering` | 프롬프팅 세부 패턴 |
| `vllm`, `ollama`, `tgi`, `kv-cache`, `paged-attention` | `llm-serving` | 추후 독립 프로젝트 비중이 커지면 승격 가능 |
| `lora`, `qlora`, `peft`, `sft`, `dpo` | `fine-tuning` | 파인튜닝 세부 기법 |
| `private-llm` | *(생략 또는 도메인 태그 사용)* | 저장소 전체 주제이므로 중복 부여 지양 |

---

## 4. 포트폴리오 추출 가이드

포트폴리오 작성 시 아래 조합으로 관련 TIL을 모아 프로젝트·역량 항목의 원천 자료로 활용한다.

- **RAG 시스템 구축 역량**: `rag`, `vector-db`, `embedding`, `data-engineering`, `model-evaluation`
- **Private LLM 경량화·서빙 역량**: `llm-serving`, `quantization`, `gpu-infra`, `security-privacy`, `benchmark`
- **도메인 특화 파인튜닝 역량**: `fine-tuning`, `model-evaluation`, `pytorch`, `benchmark`
- **AI Agent·서비스 구현 역량**: `ai-agent`, `mcp`, `prompt-engineering`, `backend-api`, `project`
- **문제 해결 사례(STAR) 집중 추출**: `troubleshooting` 또는 `benchmark` 태그가 붙은 TIL 우선 수집

> 태그 감사, 기존 TIL 태그 정규화, 신규 태그 등록/병합, 포트폴리오용 TIL 추출은 **`til-tags` 스킬**을 사용한다.
