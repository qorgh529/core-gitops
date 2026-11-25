# VetCore GitOps (`bespin-CORE/gitops`)

VetCore Web(Nginx) / WAS(Spring Boot) 분리 배포 및 **Grafana + VictoriaMetrics(GCP 중앙) / Prometheus Agent / `mysqld_exporter`** 관측 연동을 위한 Kustomize 기반 GitOps 매니페스트 규격입니다.

## 구조

- `base/`: 환경 공통 리소스 (`vetcore-web`, `vetcore-was`, ConfigMap, Service, 앱/모니터링 `ExternalSecret`)
- `overlays/aws-dev/`: AWS 개발 네임스페이스(`vetcore-dev`) 오버레이
- `overlays/aws-prod/`: AWS 운영 네임스페이스(`vetcore-prod`) 오버레이
- `overlays/gcp-prod/`: GCP DR 네임스페이스(`vetcore-prod`) 오버레이 (GKE NEG 주석, `VETCORE_SCHEDULING_ENABLED=false`, 중앙 Grafana `ExternalSecret`)
- `overlays/proxmox/`: 온프레미스 Proxmox k3s 네임스페이스(`vetcore`) 오버레이 (로컬 레지스트리, 클러스터 로컬 Secret, Traefik Ingress, Prometheus Agent → VictoriaMetrics `remote_write`)

## 핵심 거버넌스 규칙 반영

- **이미지 불변성:** `latest` 태그를 금지하며, 커밋 SHA 7자리(`newTag`) 및 운영 오버레이의 `digest` 고정을 사용합니다.
- **포트 및 Actuator 분리:** 외부 트래픽은 `443(TLS) -> Nginx(80) -> WAS(8080)` 경로로만 전달되며, 관리 포트 `8081`은 클러스터 내부 프로브 및 Prometheus `/actuator/prometheus` 스크래핑 전용으로 분리합니다.
- **시크릿 동기화 (ESO):**
  - 앱: `vetcore-db-credentials`, `vetcore-mail-secret`
  - 모니터링: `vetcore-monitoring-remote-write` (Prometheus Agent → GCP VictoriaMetrics 사설 VPN `remote_write`), `vetcore-mysqld-exporter` (읽기 전용 DB 메트릭 수집), `vetcore-monitoring-grafana` (GCP 중앙 Grafana)
- **민감값 비포함:** 실제 계정 ID, 프로젝트 ID, ACM ARN, 운영 도메인은 플레이스홀더로 표기합니다.

## 로컬 렌더링 검증

```sh
kubectl kustomize base
kubectl kustomize overlays/aws-dev
kubectl kustomize overlays/aws-prod
kubectl kustomize overlays/gcp-prod
kubectl kustomize overlays/proxmox
```
