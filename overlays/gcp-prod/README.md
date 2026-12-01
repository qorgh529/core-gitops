# overlays/gcp-prod/

GCP DR(GKE) overlay, Pilot Light 방식. 네임스페이스 `vetcore-prod`, Argo CD 앱 `vetcore-gcp-prod`(**수동 Sync 전용**).

| 파일 | 역할 |
|---|---|
| `kustomization.yaml` | base + namespace, 이미지 → GCP Artifact Registry + SHA7 + digest, 패치 목록 |
| `namespace.yaml` | `vetcore-prod`(라벨 `cloud: gcp`) |
| `replicas-patch.yaml` | web/was 레플리카 0(평시 대기) |
| `was-config-patch.yaml` | `mysql,dr` 프로파일, 스케줄링·메일 비활성(AWS 와 중복 실행 방지) |
| `web-service-patch.yaml` | ClusterIP 80 + 독립형 NEG(`vetcore-gcp-prod-pri-app-neg-web`) 어노테이션 |
| `external-secrets-patch.yaml` | 시크릿 키 → GCP Secret Manager `vetcore-prod-*`(하이픈 이름) |
| `delete-monitoring-external-secrets.yaml` | AWS 전용 모니터링 ExternalSecret 2개 삭제(GCP 는 Cloud Monitoring 만 사용) |

주의
- 페일오버 시 Argo CD 에서 수동 Sync 후 레플리카를 올린다. AWS 운영과 같은 커밋(이미지 SHA)인지 먼저 확인한다.
- NEG 이름은 인프라(Terraform) LB 백엔드 설정과 같아야 한다.
- `external-secrets-patch.yaml` 의 모니터링 패치 2개는 delete 패치로 결국 제거되어 렌더 결과에 나오지 않는다.
- 검증: `kubectl kustomize overlays/gcp-prod`
