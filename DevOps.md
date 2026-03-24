## 0. 접속
`sshp` 로 접속 가능
- `ssh basic@192.168.201.98 -p 10003`
- password: `homeless`


## 1. 인프라 설정
- **Kubernetes (k3s):** 경량화된 k3s 클러스터 위에 모든 서비스를 파드(Pod) 형태로 배포.
- **GitOps (ArgoCD):** GitHub 저장소의 원격 매니페스트와 실시간 동기화하여 배포 자동화.

## 2. 개발 효율화 팁
지루한 SSH 접속과 포워딩을 단축하기 위한 별칭(Alias) 설정입니다.

### SSH Alias 설정 (`~/.zshrc`)
```bash
# 단순 접속
alias sshp='ssh basic@192.168.201.98 -p 10003'

# 프로메테우스 포트포워딩 포함 접속
alias mon='ssh -L 9090:localhost:9090 basic@192.168.201.98 -p 10003'
```
