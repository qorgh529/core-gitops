# overlays/aws-dev/

AWS 개발 EKS overlay. 네임스페이스 `vetcore-dev`, Argo CD 앱 `vetcore-aws-dev`(자동 Sync(prune + selfHeal)).

| 파일 | 역할 |
|---|---|
| `kustomization.yaml` | base + namespace + ingress, 이미지 치환(ECR + SHA7 태그), 패치 목록 |
| `namespace.yaml` | `vetcore-dev` 네임스페이스(라벨 `env: dev`) |
| `ingress.yaml` | Internal ALB Ingress(AWS LBC). 라이브 Ingress 를 재생성 없이 이어받도록 맞춘 스펙 |
| `replicas-patch.yaml` | web/was 레플리카 각 1 |
| `was-config-patch.yaml` | 메일 활성화 + 실제 도메인 |
| `web-service-patch.yaml` | `vetcore-web` → NLB(LoadBalancer), 443 TLS 종료(ACM) |
| `external-secrets-patch.yaml` | DB/메일 시크릿 키 → Secrets Manager `vetcore/dev/...` |
| `monitoring-external-secrets-patch.yaml` | remote_write / mysqld_exporter 시크릿 키 → `vetcore/dev/...` |

주의
- `ingress.yaml` 의 `load-balancer-name` 은 바꾸지 않는다(바꾸면 ALB 가 새로 생기고 DNS 가 바뀐다).
- `REPLACE-*`, `000000000000` 은 자리표시자. 실제 계정 ID·ARN·서브넷·SG 는 Argo CD Application 패치로 넣는다.
- 검증: `kubectl kustomize overlays/aws-dev`
