# fastapi-ml-serving-argocd

FastAPI 기반 텍스트 감정 분류 ML 서빙 애플리케이션.
GitHub Actions CI + ArgoCD GitOps를 통해 Harbor 레지스트리에 이미지를 빌드·푸시하고 EKS에 자동 배포합니다.

---

## 📁 프로젝트 구조

```
fastapi-ml-serving-argocd/
├── app/
│   ├── main.py                  # FastAPI 엔드포인트
│   ├── schemas.py               # Pydantic 요청/응답 모델
│   └── model.py                 # 감정 분류 모델 (Mock)
├── manifests/
│   ├── deployment.yaml          # Deployment (앱 + Fluentd 사이드카)
│   ├── service.yaml             # Service (ClusterIP)
│   ├── ingress.yaml             # Ingress (Nginx, 호스트 기반)
│   ├── configmap-fluentd.yaml   # Fluentd 설정
│   ├── pvc.yaml                 # PVC (Fluentd 로그 영구 저장)
│   └── argocd-app.yaml          # ArgoCD Application 정의
├── .github/workflows/
│   └── ci.yml                   # GitHub Actions CI 파이프라인
├── Dockerfile                   # Multi-stage 빌드
├── requirements.txt
└── README.md
```

---

## 🚀 API 엔드포인트

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/health` | 서버 및 모델 상태 확인 |
| `GET` | `/model/info` | 모델 메타데이터 조회 |
| `POST` | `/predict` | 단일 텍스트 감정 분류 |
| `POST` | `/predict/batch` | 최대 16개 텍스트 일괄 분류 |
| `DELETE` | `/model/reset` | 모델 재로딩 |

지원 감정 레이블: `joy` · `sadness` · `anger` · `fear` · `surprise` · `neutral`

Swagger UI: `http://ingress.sk009.project.skala-ai.com/docs`

---

## 🛠️ 로컬 실행

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
# → http://localhost:8000/docs
```

```bash
# Docker로 실행
docker build -t fastapi-ml-serving .
docker run -p 8000:8000 fastapi-ml-serving
```

---

## 🔄 CI/CD — GitHub Actions + ArgoCD GitOps

### 전체 흐름

```
Push to main
    │
    ├─ [ci job]
    │    이미지 빌드 → Harbor Push (short SHA 태그 + latest)
    │    └─ PR이면 push: false (빌드 검증만)
    │
    └─ [update-manifest job]
         deployment.yaml 이미지 태그 sed 치환
         → Git 커밋 & Push
         → ArgoCD 감지 (3분 polling)
         → EKS skala3-ai1 자동 배포
```

### 이미지 태그 치환 방식

`deployment.yaml`에 `FULL_IMAGE_PLACEHOLDER`를 자리표시자로 작성해두고, CI에서 `sed`로 실제 이미지 태그로 교체 후 Git에 커밋합니다.

```bash
# 최초 실행
sed -i "s|FULL_IMAGE_PLACEHOLDER|${FULL_IMAGE}|g" manifests/deployment.yaml

# 2회차 이후 (기존 태그 교체)
sed -i "s|.../sk009-fastapi-ml-serving-argocd:.*|${FULL_IMAGE}|g" manifests/deployment.yaml
```

### GitHub Settings 등록 항목

**Variables** (`Settings > Secrets and variables > Actions > Variables`)

| 키 | 예시 값 |
|---|---|
| `HARBOR_REGISTRY` | `harbor.example.com` |
| `HARBOR_PROJECT` | `skala26a-ai1` |
| `IMAGE_NAME` | `sk009-fastapi-ml-serving-argocd` |

**Secrets** (`Settings > Secrets and variables > Actions > Secrets`)

| 키 | 설명 |
|---|---|
| `HARBOR_USERNAME` | Harbor Robot Account (`robot$이름`) |
| `HARBOR_PASSWORD` | Harbor Robot Account 토큰 |

---

## ☸️ Kubernetes 구성

### Pod 구조

```
Pod (sk009-fastapi-ml-serving)
├── [컨테이너] sk009-fastapi-ml-serving   ← 앱 서버 :8000
│       └── /var/log/app/ 로그 write (emptyDir 공유)
└── [사이드카]  sk009-fluentd             ← /var/log/app/*.log tail → stdout
        └── /var/log/fluentd/ (PVC 마운트 — 로그 영구 저장)
```

### 주요 설정

| 항목 | 값 |
|---|---|
| Namespace | `skala3-ai1` |
| Replicas | `1` |
| Service | ClusterIP (80 → 8000) |
| Ingress | `ingress.sk009.project.skala-ai.com` |
| Deploy Strategy | `Recreate` (EBS RWO 충돌 방지) |
| PVC StorageClass | `gp3` (1Gi) |
| fsGroup | `1000` (Fluentd 쓰기 권한) |

### ArgoCD Application

```yaml
spec:
  source:
    repoURL: https://github.com/Paralies/fastapi-ml-serving-argocd.git
    targetRevision: main
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: skala3-ai1
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

ArgoCD Application 등록:

```bash
kubectl apply -f manifests/argocd-app.yaml
```

---

## 💡 실제 모델로 교체하기

현재 `app/model.py`는 Mock 추론 로직입니다.
HuggingFace 모델로 교체하려면 `load()`와 `_mock_inference()` 두 메서드만 수정하면 됩니다.

```python
# load()
self.tokenizer = AutoTokenizer.from_pretrained("model-name")
self.model = AutoModelForSequenceClassification.from_pretrained("model-name")

# _mock_inference() → 실제 추론으로 교체
inputs = self.tokenizer(text, return_tensors="pt", truncation=True)
outputs = self.model(**inputs)
scores = torch.softmax(outputs.logits, dim=-1)
```

`requirements.txt`에 `transformers`, `torch` 추가 후 재빌드하면 됩니다.