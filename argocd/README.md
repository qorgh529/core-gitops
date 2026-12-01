# argocd/

Argo CD 등록용 매니페스트. 클러스터 컨텍스트에서 `kubectl apply -f` 로 한 번 적용하면 이후 배포는 Git `main` 을 따라간다.

| 파일 | 역할 |
|---|---|
| `project-vetcore.yaml` | `AppProject vetcore`: 허용 저장소, 대상 네임스페이스(`vetcore`/`vetcore-dev`/`vetcore-prod`), 허용 클러스터 리소스(Namespace, ClusterRole, ClusterRoleBinding) |
| `apps/vetcore-aws-dev.yaml` | `overlays/aws-dev` → `vetcore-dev`, 자동 Sync(prune + selfHeal) |
| `apps/vetcore-aws-prod.yaml` | `overlays/aws-prod` → `vetcore-prod`, 자동 Sync(selfHeal만, `prune: false`, 삭제는 리뷰 후 수동) |
| `apps/vetcore-gcp-prod.yaml` | `overlays/gcp-prod` → `vetcore-prod`, **수동 Sync 전용**(Pilot Light DR) |
| `apps/vetcore-proxmox.yaml` | `overlays/proxmox` → `vetcore`, 라이브 `vetcore-k3s` 앱과 1:1(`project: default`, SSH repoURL) |

주의
- `aws-*`/`gcp-prod` 앱의 `repoURL` 은 팀 저장소 `bespin-CORE/gitops`. 개인 저장소로 검증할 때만 `qorgh529/core-gitops` 로 바꾼다.
- 새 overlay나 네임스페이스를 추가하면 `project-vetcore.yaml` 의 `destinations` 도 함께 추가한다.
