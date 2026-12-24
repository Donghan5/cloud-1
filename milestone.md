# Cloud-1 마일스톤: AWS 이전, Terraform·Vagrant 도입

## 목표

- 서버 생성부터 서비스 배포까지 코드로 재현한다: `terraform apply` → `ansible-playbook`.
- AWS에 올리기 전에 같은 playbook을 Vagrant VM에서 검증한다.
- 기존 Ansible role과 Docker Compose 스택은 유지하고 필요한 부분만 고친다.

## 목표 구조

```
              ┌─ Vagrant (VirtualBox, Ubuntu 24.04) ─┐
로컬 PC ──────┤                                      ├─► Ansible ─► Docker Compose
              └─ Terraform (AWS EC2, Ubuntu 24.04) ──┘   (동일한 playbook)
```

| 도구 | 담당 | 담당하지 않음 |
| --- | --- | --- |
| Terraform | VPC, Security Group, EC2, EIP, SSH 키 등록, inventory 생성 | 패키지 설치, 앱 배포 |
| Vagrant | 로컬 테스트 VM | 운영 환경 |
| Ansible | Docker 설치, TLS, 앱 배포 | 클라우드 리소스 생성 |

```
cloud-1/
├── Makefile
├── Vagrantfile
├── terraform/
│   ├── bootstrap/          # state용 S3 버킷 (선택)
│   ├── versions.tf  variables.tf  main.tf  outputs.tf
│   ├── templates/hosts.ini.tftpl
│   └── terraform.tfvars.example
├── ansible/                # 기존 role + ansible.cfg, group_vars
└── srcs/                   # 기존 Compose 스택
```

## 현재 상태

- 저장소에 Scaleway 전용 코드는 없다. 서버를 수동으로 만들고 IP를 inventory에 적는 방식이므로, 이전 작업의 핵심은 **서버 생성의 코드화**다.
- 최근 커밋 `feat: change to AWS`는 role과 Compose를 개선했지만 AWS 리소스를 정의하지는 않는다.
- Terraform, Vagrant, Makefile, CI, lint 설정이 없다.

### 먼저 고칠 문제

| # | 문제 | 영향 | 단계 |
| --- | --- | --- | --- |
| 1 | `requirements.yml`은 `community.docker <5.0.0`인데 로컬에는 5.0.4가 설치됨 | 문서와 실제 실행 환경이 다름 | M1 |
| 2 | Ubuntu 검사가 apt 작업 뒤에 있음 | 다른 OS에서 일부 변경 후 실패 | M1 |
| 3 | 모든 서버가 같은 `.env`를 받아 `GRAFANA_DOMAIN`도 같음 | 다중 서버에서 Grafana 리다이렉트 오류 | M1 |
| 4 | Prometheus·Grafana 설정 파일만 바뀌면 컨테이너가 재생성되지 않음 | 재배포해도 새 설정이 적용되지 않음 | M1 |
| 5 | Grafana·Prometheus에 named volume이 없음 | 컨테이너 재생성 시 데이터 유실 | M1 |

## 마일스톤

순서: M0 → M1 → M2 → M3 → M4 → M5 → M6. M3은 M2와 병행할 수 있다.

### M0. 준비

- [ ] 과제 subject를 저장소와 대조해 아래 [요구사항 체크리스트](#요구사항-체크리스트) 확정
- [ ] AWS 루트 계정에 MFA 설정, Terraform용 IAM 자격 증명 준비
- [ ] AWS CLI 설치 후 프로필 설정 (현재 미설치)
- [ ] AWS Budgets 알림 설정
- [ ] 리전 결정
- [ ] `.gitignore`에 `.terraform/`, `*.tfstate*`, `*.tfvars`, `*.tfplan`, `.vagrant/` 추가. `.terraform.lock.hcl`은 커밋

**완료 기준**: `aws sts get-caller-identity` 성공, 예산 알림 등록 완료.

### M1. Ansible·Compose 정비

- [ ] 위 표의 1~5번 수정
- [ ] `ansible/ansible.cfg` 추가 (inventory 경로, 원격 유저 등)
- [ ] 배포 경로, 도메인, 인증서 값을 `group_vars` 또는 role `defaults`로 분리
- [ ] 서버별 값은 inventory 변수로 받고 `.env`는 Vault로 암호화
- [ ] `ansible-lint` 도입

**완료 기준**: `ansible-lint`와 `--syntax-check` 통과. 실제 실행 검증은 M2에서 한다.

### M2. Vagrant 로컬 환경

- [ ] Ubuntu 24.04 box로 `Vagrantfile` 작성 (메모리 2GB 이상, private network)
- [ ] `ansible` provisioner로 기존 `playbook.yml`을 그대로 실행
- [ ] VM 수를 변수로 두고 2대 동시 배포 확인
- [ ] 재부팅 후 자동 복구와 데이터 유지 확인
- [ ] 브라우저에서 WordPress, `/admin/`, `/grafana/`의 로그인과 리다이렉트 확인

**완료 기준**
- `vagrant destroy -f && vagrant up`만으로 전체 서비스가 동작한다.
- 두 번째 `vagrant provision` 결과가 `changed=0`이다.
- `vagrant reload` 후 WordPress 글이 남아 있다.

> 주의: 현재 PC에는 `kvm_intel`과 `vboxdrv` 모듈이 함께 로드되어 있다. VM 시작 시 VT-x 관련 오류가 나면 KVM 모듈을 내리거나 `vagrant-libvirt`로 전환한다.

### M3. Terraform으로 AWS 인프라 구성

- [ ] `versions.tf`: Terraform과 AWS provider 버전 고정
- [ ] VPC, public subnet, Internet Gateway, route table
- [ ] Security Group: 80/443은 전체 공개, 22는 `admin_cidr`만 허용
- [ ] EC2: Canonical의 Ubuntu 24.04 AMI를 data source로 조회, 암호화된 gp3 볼륨, IMDSv2 강제
- [ ] SSH **공개키**만 등록 (개인키를 Terraform으로 만들면 state에 저장됨)
- [ ] Elastic IP 연결: IP가 바뀌면 WordPress에 저장된 사이트 URL이 깨진다
- [ ] 서버 목록을 변수와 `for_each`로 관리
- [ ] 모든 리소스에 공통 태그 적용

**인스턴스 크기**: 컨테이너 7개(MySQL, Grafana, Prometheus 포함)를 한 대에서 실행하므로 2GB(`t3.small`)로 시작하고 M2에서 측정한 메모리로 조정한다. 1GB는 부족할 가능성이 크다.

**완료 기준**: `fmt -check`와 `validate` 통과, `apply` 후 SSH 접속 성공, 재실행한 `plan`에 변경 없음, `destroy`로 전부 삭제.

### M4. Terraform과 Ansible 연결, AWS 배포

- [ ] Terraform이 `ansible/inventory/hosts.ini`를 템플릿으로 생성 (이미 gitignore 대상)
- [ ] EC2 유저 `ubuntu`와 서버별 공개 주소를 inventory에 전달
- [ ] playbook 시작 시 `wait_for_connection`과 cloud-init 완료 대기
- [ ] Makefile: `local-up`, `local-down`, `infra-up`, `deploy`, `verify`, `infra-down`
- [ ] `verify`에서 HTTPS 응답, `/admin/`의 401, 3306·9090·3000 포트 차단 자동 확인

**완료 기준**: 리소스가 없는 상태에서 `make infra-up deploy verify`가 수동 수정 없이 성공한다. 서버 2대에서도 성공한다.

### M5. 완성도 향상

우선순위 순서이며, 앞의 두 항목을 권장한다.

- [ ] **CI**: GitHub Actions에서 `terraform fmt/validate`, `ansible-lint`, `docker compose config` 실행 (AWS 자격 증명 불필요)
- [ ] **신뢰할 수 있는 TLS**: 도메인 연결 후 Let's Encrypt 적용. 도메인이 없으면 자체서명 유지
- [ ] **백업**: MySQL dump와 `wp-content`를 S3에 저장하고 복원까지 시험
- [ ] **원격 state**: S3 backend와 `use_lockfile`. 혼자 작업한다면 로컬 state로도 충분

### M6. 문서화와 평가 준비

- [ ] README를 Vagrant, Terraform, Ansible 흐름으로 갱신
- [ ] `structure.png`를 AWS 구조로 교체
- [ ] 비용 정리 절차(`terraform destroy`)와 문제 해결 방법 작성
- [ ] 새로 clone한 디렉터리에서 README만 보고 전체 과정 재현
- [ ] 데모 연습: 배포 → 글 작성 → 재부팅 → 데이터 유지 → 재배포 → 삭제

**완료 기준**: README만으로 처음부터 끝까지 재현된다.

## 요구사항 체크리스트

저장소에 subject 파일이 없어 일반적으로 알려진 cloud-1 요구사항을 적었다. **M0에서 실제 subject와 대조해야 한다.**

| 항목 | 현재 | 검증 |
| --- | --- | --- |
| 배포 자동화 | 서버 생성만 수동 | M4 |
| 프로세스별 컨테이너 분리 | 구현됨 | M2 |
| 재부팅 후 자동 재시작 | `unless-stopped` 설정됨, 미검증 | M2 |
| 데이터 영속성 | MySQL·WordPress volume 있음, 미검증 | M2 |
| DB 외부 비공개 | Compose에서 포트 미공개 | M4 |
| TLS | 자체서명 | M5 |
| 여러 서버 동시 배포 | 부분 지원 (`.env` 공유 문제) | M1, M2 |

## 범위에서 제외

- **RDS, ECS, EKS**: 컨테이너를 직접 구성하는 과제 취지와 거리가 있고 비용이 늘어난다.
- **ALB, Auto Scaling**: DB와 파일이 각 서버에 있어 그대로는 수평 확장할 수 없다.
- **NAT Gateway**: public subnet만 쓰므로 필요 없고 시간당 요금이 발생한다.

## 위험 관리

| 위험 | 대응 |
| --- | --- |
| 예상치 못한 요금 (EC2, EBS, public IPv4) | 예산 알림, 작업 후 `destroy`, 삭제 후 콘솔에서 잔여 리소스 확인 |
| `destroy` 시 DB 데이터 유실 | 보존할 데이터는 삭제 전에 백업 |
| tfstate를 통한 정보 노출 | Git 제외, 비밀번호는 Terraform이 아닌 Ansible Vault로 관리 |
| 관리자 IP 변경으로 SSH 차단 | `admin_cidr` 수정 후 `terraform apply` |

## 학습 가이드

코드는 직접 작성하고, AI는 리뷰와 질문 상대로 활용한다.

### 단계마다 반복할 순서

1. **예측**: 공식 문서를 읽고 무엇이 만들어질지 먼저 적는다.
2. **작성**: 튜토리얼을 복사하지 않고 최소 코드부터 직접 쓴다.
3. **비교**: `terraform plan`이나 `ansible-playbook --check --diff` 결과를 예측과 비교한다.
4. **고장 내기**: 일부러 망가뜨리고 원인을 찾는다.
5. **설명**: 왜 이렇게 했는지 3줄로 적는다. 막히는 부분이 아직 모르는 부분이다.

### 마일스톤별 공부 포인트

| 단계 | 핵심 개념 | 해볼 실험 | 답할 수 있어야 할 질문 |
| --- | --- | --- | --- |
| M1 | 멱등성, 변수 우선순위, handler | playbook을 두 번 실행해 `changed` 비교 | `command`는 왜 멱등하지 않은가? |
| M2 | VM과 컨테이너, provisioning | 글 작성 후 `vagrant reload`, 이어서 `down`과 `down -v` 비교 | 데이터는 실제로 어디에 저장되는가? |
| M3 | VPC, subnet, routing, state | 콘솔에서 태그를 바꾼 뒤 `plan` 실행 | Internet Gateway나 route가 없으면 어떻게 되는가? |
| M4 | inventory, SSH, 도구별 역할 | 22번 규칙을 지우고 접속 실패 확인 | Terraform으로 앱까지 배포하지 않는 이유는? |

M3은 콘솔에서 EC2를 한 번 직접 만들어 본 뒤 Terraform으로 옮긴다. 실험이 끝나면 콘솔에서 만든 것은 직접 삭제하고, Terraform 리소스는 `destroy`한다.

### AI 활용 방법

- **힌트**: "답은 말하지 말고 힌트만 줘"
- **리뷰**: "고치지 말고 문제점만 질문으로 알려줘"
- **디버깅**: "내 가설은 이건데, 확인할 방법을 알려줘"
- **모의 평가**: "평가자처럼 M3에 대해 질문해줘"

에러가 나면 메시지를 읽고 가설을 하나 세운 뒤 질문한다.

### 첫 과제

M1의 2번 문제부터 시작한다. `ansible/roles/docker/tasks/main.yml`을 열고 생각해 본다.

1. Ubuntu가 아닌 서버에서 실행하면 어느 task까지 진행된 뒤 실패하는가?
2. 검사는 어디로 옮겨야 하는가? role의 맨 앞과 playbook의 `pre_tasks`는 무엇이 다른가?
