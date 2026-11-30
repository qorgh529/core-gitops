# VetCore GitOps (`bespin-CORE/gitops`)

VetCore Web(Nginx) / WAS(Spring Boot) 분리 배포 및 관측 연동(v4: **AWS = VictoriaMetrics + Grafana / Prometheus Agent / `mysqld_exporter`, GCP = Cloud Monitoring 전용**)을 위한 Kustomize 기반 GitOps 매니페스트 규격입니다.

## 구조

- `argocd/`: Argo CD `AppProject` 및 환경별 `Application`
- `base/`: 환경 공통 리소스 (`vetcore-web`, `vetcore-was`, ConfigMap, Service, 앱/모니터링 `ExternalSecret`)
- `overlays/aws-dev/`: AWS 개발 네임스페이스(`vetcore-dev`) 오버레이
- `overlays/aws-prod/`: AWS 운영 네임스페이스(`vetcore-prod`) 오버레이
- `overlays/proxmox/`: 온프레미스 Proxmox k3s 네임스페이스(`vetcore`) 오버레이 (로컬 레지스트리, 클러스터 로컬 Secret, Traefik Ingress, Prometheus Agent → VictoriaMetrics `remote_write`)
- `overlays/gcp-prod/`: GCP DR 네임스페이스(`vetcore-prod`) 오버레이 (GKE NEG 주석, `VETCORE_SCHEDULING_ENABLED=false`, GCP Cloud Monitoring 전용이므로 모니터링 `ExternalSecret` 은 `$patch: delete` 로 제외)

## 핵심 거버넌스 규칙 반영

- **이미지 불변성:** `latest` 태그를 금지하며, 커밋 SHA 7자리(`newTag`) 및 운영 오버레이의 `digest` 고정을 사용합니다.
- **포트 및 Actuator 분리:** 외부 트래픽은 `443(TLS) -> Nginx(80) -> WAS(8080)` 경로로만 전달되며, 관리 포트 `8081`은 클러스터 내부 프로브 및 Prometheus `/actuator/prometheus` 스크래핑 전용으로 분리합니다.
- **시크릿 동기화 (ESO):**
  - 앱: `vetcore-db-credentials`, `vetcore-mail-secret`
  - 모니터링: `vetcore-monitoring-remote-write` (Prometheus Agent → AWS VictoriaMetrics `remote_write`), `vetcore-mysqld-exporter` (읽기 전용 DB 메트릭 수집) — AWS 오버레이 전용. GCP 는 Cloud Monitoring 만 사용하며 Grafana 는 AWS 에서 운영
- **민감값 비포함:** 실제 계정 ID, 프로젝트 ID, ACM ARN, 운영 도메인은 플레이스홀더로 표기합니다.

## Argo CD (`argocd/`)

- `argocd/project-vetcore.yaml`: `AppProject vetcore` (허용 저장소: `bespin-CORE/gitops`, `qorgh529/core-gitops` / 대상 네임스페이스: `vetcore`, `vetcore-dev`, `vetcore-prod` / 클러스터 리소스: `Namespace`, `ClusterRole`, `ClusterRoleBinding`)
- `argocd/apps/vetcore-aws-dev.yaml`: `overlays/aws-dev`, 자동 Sync (`prune` + `selfHeal`)
- `argocd/apps/vetcore-aws-prod.yaml`: `overlays/aws-prod`, 자동 Sync (`selfHeal` 만, `prune: false` — 삭제는 리뷰 후 수동)
- `argocd/apps/vetcore-gcp-prod.yaml`: `overlays/gcp-prod`, **수동 Sync** (Pilot Light DR: 평시 replicas 0, DR 페일오버 시에만 수동 Sync)
- `argocd/apps/vetcore-proxmox.yaml`: `overlays/proxmox`, 라이브 `vetcore-k3s` 앱과 동일 (`git@github.com:qorgh529/core-gitops.git`, `project: default`)

`aws-*`/`gcp-prod` 앱의 `repoURL` 은 `https://github.com/bespin-CORE/gitops.git` 입니다. 개인 저장소로 테스트할 때는 `https://github.com/qorgh529/core-gitops.git` 로 교체합니다.

온보딩 (해당 클러스터 컨텍스트에서):

```sh
kubectl apply -f argocd/project-vetcore.yaml -f argocd/apps/vetcore-aws-dev.yaml
kubectl apply -f argocd/project-vetcore.yaml -f argocd/apps/vetcore-aws-prod.yaml
kubectl apply -f argocd/project-vetcore.yaml -f argocd/apps/vetcore-gcp-prod.yaml
kubectl apply -f argocd/project-vetcore.yaml -f argocd/apps/vetcore-proxmox.yaml
```

## 로컬 렌더링 검증

```sh
kubectl kustomize base
kubectl kustomize overlays/aws-dev
kubectl kustomize overlays/aws-prod
kubectl kustomize overlays/gcp-prod
kubectl kustomize overlays/proxmox
```
