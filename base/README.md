# base/

모든 환경이 공유하는 공통 리소스. 환경 차이는 `overlays/*` 의 패치로만 표현하고 여기에는 네임스페이스를 지정하지 않는다.

| 파일 | 역할 |
|---|---|
| `kustomization.yaml` | 리소스 목록 + 공통 라벨(`app.kubernetes.io/part-of`, `managed_by`, selector 미변경) |
| `web-configmap.yaml` | Nginx `default.conf`: `:80` → WAS `:8080` 프록시, `/actuator` 차단, `:8081` HTTP→HTTPS 301 |
| `web-deployment.yaml` | `vetcore-web`(nginx:1.27-alpine), `/healthz` 프로브 |
| `web-service.yaml` | `vetcore-web` ClusterIP: 443→80(http), 80→8081(redirect) |
| `was-configmap.yaml` | WAS 비민감 환경변수 기본값(도메인은 자리표시자) |
| `was-deployment.yaml` | `vetcore-was`(Spring Boot): 앱 8080 / Actuator 8081 분리, DB·메일 Secret 주입, startup/readiness/liveness 프로브 |
| `was-service.yaml` | `vetcore-was` ClusterIP 8080(내부 전용) |
| `external-secrets.yaml` | ESO `vetcore-db-credentials`, `vetcore-mail-secret` |
| `monitoring-external-secrets.yaml` | ESO `vetcore-monitoring-remote-write`, `vetcore-mysqld-exporter`(`.my.cnf` 템플릿). AWS 전용 |

주의
- WAS 이미지 `vetcore/was:0000000` 은 자리표시자. 각 overlay 의 `images:` 가 실제 이미지로 바꾼다.
- `default.conf` 블록 안에는 YAML 주석을 넣지 않는다(Nginx 설정 내용이 된다).
- 검증: `kubectl kustomize base`
