# ansible

Playbooks para provisionar hosts Linux e bootstrapar clusters k3s + ArgoCD isolados por VM.

## Estrutura

```
ansible/
├── inventory/hosts.yml       # hosts do homelab
├── playbooks/
│   ├── setup_linux.yml       # Docker, users, utils; node-exporter + vmagent com monitoring_agent: true
│   ├── setup-k3s.yml         # k3s standalone + ArgoCD + bootstrap GitOps
│   └── get_argocd_pass.yml   # exibe senha inicial do ArgoCD
└── roles/                    # roles usadas pelos playbooks
```

## Pré-requisitos

- Ansible 2.15+
- Acesso SSH com `become` nos hosts
- Para conteúdo cifrado: `--ask-vault-pass` ou `.vault_system_pass`

## Inventário

Hosts ativos em `inventory/hosts.yml`:

```yaml
all:
  hosts:
    core-k3s:
      ansible_host: 192.168.15.92
      ansible_user: homelab
    monitoring:
      ansible_host: 192.168.15.201
      ansible_user: ubuntu
    dev:
      ansible_host: 192.168.15.202
      ansible_user: ubuntu
    homolog:
      ansible_host: 192.168.15.203
      ansible_user: ubuntu
```

> `monitoring`, `dev` e `homolog` são VMs provisionadas via Terraform. O `ansible_user` é `ubuntu` (criado pelo cloud-init).

## Uso

### 1. Verificar conectividade SSH
```bash
ansible -i inventory/hosts.yml all -m ping
```

### 2. Provisionar host Linux (Docker, users, exporters)
```bash
ansible-playbook -i inventory/hosts.yml playbooks/setup_linux.yml \
  -l <host> --ask-become-pass
```

Tags disponíveis: `users`, `utils`, `docker`, `monitoring_agent`, `golang`, `blackbox_exporter`

`monitoring_agent` (node-exporter + vmagent nativos, para VMs sem k3s) só roda em hosts com `monitoring_agent: true` no inventário.

### 3. Bootstrapar k3s + ArgoCD

Cada VM recebe seu próprio cluster k3s isolado. O ArgoCD é apontado para `nodes/<vm>/apps/` no `homelab-gitops`.

`-e target` é **obrigatório** — não há default. Especifique sempre o host alvo:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/setup-k3s.yml \
  -e target=monitoring --ask-vault-pass

ansible-playbook -i inventory/hosts.yml playbooks/setup-k3s.yml \
  -e target=dev --ask-vault-pass

ansible-playbook -i inventory/hosts.yml playbooks/setup-k3s.yml \
  -e target=homolog --ask-vault-pass
```

Após o bootstrap, o ArgoCD da VM lê `nodes/<vm>/apps/` do `homelab-gitops` e sincroniza os serviços automaticamente.

### 4. Obter senha do ArgoCD
```bash
ansible-playbook -i inventory/hosts.yml playbooks/get_argocd_pass.yml -l <host>
```

## Variáveis principais (`setup-k3s.yml`)

| Variável | Descrição |
|----------|-----------|
| `target` | **Obrigatório.** Nome do host no inventário (ex: `monitoring`, `dev`, `homolog`) |
| `k3s_version` | Versão do k3s (padrão: `v1.30.0+k3s1`) |
| `argocd_version` | Versão do ArgoCD (padrão: `v3.3.0`) |
| `homelab_gitops_repo` | Repo GitOps fonte de verdade |
| `cloudflared_tunnel` | Se `true` (padrão), o Service do ingress-nginx é `ClusterIP` (tráfego externo entra via Cloudflare Tunnel, não pelas portas 80/443 do host). Se `false`, cria `LoadBalancer` de verdade via klipper-lb |

## Gotchas de ambiente conhecidos

Achados rodando `playbooks/zuno_gitops_deploy_key.yml` numa máquina com
`ansible-core 2.20.5` (Homebrew, macOS) — podem se repetir em qualquer
playbook que dependa de `host_vars/`, não é específico deste arquivo:

- **`ansible-playbook` não carrega `host_vars/<host>/` automaticamente
  nesse ambiente** (`ansible -m debug` ad-hoc carrega normalmente — só o
  modo playbook falha). Afeta qualquer var vinda de lá, inclusive as já em
  produção (`vault_cloudflare_zunosite_api_token` etc.), não só vars novas.
  Contorno: passar o arquivo de vars explícito via extra-vars —
  `ansible-playbook ... -e "@host_vars/<host>/vault.yml"`. Causa raiz não
  investigada a fundo (suspeita: mudança de comportamento do vars plugin
  `host_group_vars` numa versão recente do ansible-core); se reproduzir em
  outra máquina/versão, some sozinho.
- **`ansible-vault`/`ansible-playbook` recusam rodar com stdio
  não-bloqueante** (`ERROR: Ansible requires blocking IO on stdin/stdout/
  stderr`) — comum em shells não-interativos/wrappers de automação.
  Contorno: limpar a flag `O_NONBLOCK` das fds 0/1/2 antes de chamar
  (`python3 -c "import fcntl,os; [fcntl.fcntl(fd, fcntl.F_SETFL, fcntl.fcntl(fd, fcntl.F_GETFL) & ~os.O_NONBLOCK) for fd in (0,1,2)]"`)
  ou rodar via `script -q /dev/null ansible-playbook ...` pra forçar um pty.
