# overlays/proxmox/

온프레미스 Proxmox k3s(`vetcore-k3s`) overlay. 네임스페이스 `vetcore`, Argo CD 앱 `vetcore-proxmox`(자동 Sync, **라이브 운영 중**).

| 파일 | 역할 |
|---|---|
| `kustomization.yaml` | base + namespace + Ingress + 모니터링 스택, 이미지 → 로컬 레지스트리 `192.168.10.150:5000`, 패치 목록 |
| `namespace.yaml` | `vetcore`(라벨 `env: proxmox`) |
| `delete-external-secrets.yaml` | base ExternalSecret 4개 삭제(ESO 미사용, 같은 이름의 Secret 은 클러스터에 수동 생성) |
| `replicas-patch.yaml` | web/was 각 1 |
| `was-config-patch.yaml` | 메일 활성화, 도메인 `petclinix.cloud` |
| `was-deployment-patch.yaml` | 직원 계정 env(`vetcore-staff-secret`, optional) 추가 |
| `was-service-patch.yaml` | `vetcore-was` 에 관리 포트 8081 추가(Prometheus 스크래핑용) |
| `web-config-patch.yaml` | Nginx 설정 교체: 리다이렉트 서버 없음, `/oups` 차단, `petclinix.cloud` 는 `X-Forwarded-Proto=https` 고정 |
| `web-service-patch.yaml` | `vetcore-web` ClusterIP 80 단일 포트 |
| `ingress.yaml` | Traefik Ingress(`web` 엔트리포인트): `petclinix.cloud` + 호스트 무관 규칙 |
| `prometheus-agent.yaml` | Prometheus Agent + 스크래핑 설정, VictoriaMetrics `192.168.10.152:8428` 로 remote_write |
| `prometheus-agent-rbac.yaml` | Agent SA + ClusterRole/Binding(노드 탐색, cAdvisor 프록시) |
| `node-exporter.yaml` | node-exporter DaemonSet + Service(전 노드) |
| `kube-state-metrics.yaml` | kube-state-metrics Deployment + 읽기 전용 RBAC + Service |

주의
- `main` 에 머지하면 라이브 클러스터에 곧바로 반영된다.
- ClusterRole/Binding 은 AppProject 의 `clusterResourceWhitelist` 에 허용돼 있어야 Sync 된다.
- 검증: `kubectl kustomize overlays/proxmox`
