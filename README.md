# Mentoria DevOps - Apostila
Bem-vindo à Mentoria DevOps!
Aqui você encontrará o conteúdo completo dividido em capítulos que abordam desde fundamentos de Linux e Redes até Kubernetes, Observabilidade, CI/CD com GitHub Actions e GitOps com ArgoCD.

---

## whoami
Sou DevOps Engineer com mais de 10 anos de experiência em ambientes críticos, focado em automação, confiabilidade e eficiência operacional. 

Atuo como Consultor e Instrutor, ajudando empresas e profissionais a adotarem a cultura DevOps com tecnologias Open Source. Tenho sólida vivência em Linux, Cloud, IaC, CI/CD e sou instrutor de cursos de Containers, Infra Ágil e DevOps, sempre engajado com comunidades e apaixonado por compartilhar conhecimento.

## Contato
- Email: araujo.emerson28@gmail.com 
- GitHub: [https://github.com/silvemerson](https://github.com/silvemerson)  

---

## Sumário
- [Capítulo 1 - Cultura DevOps e Fundamentos](capitulos/01-cultura-devops.md)
- [Capítulo 2 - Git e Controle de Versão](capitulos/02-git.md)
- [Capítulo 3 - Linux e Fundamentos de Redes](capitulos/03-linux-redes.md)
- [Capítulo 4 - Docker — Contêineres na Prática](capitulos/04-docker.md)
- [Capítulo 5 - Kubernetes — Orquestração de Contêineres](capitulos/05-kubernetes.md)
- [Capítulo 6 - Helm Charts — Gerenciamento de Aplicações](capitulos/06-helm.md)
- [Capítulo 7 - Observabilidade: Prometheus, Grafana e Loki](capitulos/07-observabilidade.md)
- [Capítulo 8 - CI/CD com GitHub Actions](capitulos/08-github-actions.md)
- [Capítulo 9 - GitOps e Continuous Delivery com ArgoCD](capitulos/09-argocd.md)
- [Capítulo 10 - Introdução ao Terraform](capitulos/10-terraform.md)
- [Capítulo 11 - Introdução ao Ansible](capitulos/11-ansible.md)
- [Capítulo 12 - Encerramento e Boas Práticas](capitulos/12-encerramento.md)

---

## 1. Cultura DevOps e Fundamentos

### O que é DevOps
- Definição e origem do movimento DevOps
- DevOps não é uma ferramenta, é uma cultura
- Problemas que o DevOps resolve
- Diferença entre DevOps, SRE e Platform Engineering

### Princípios Fundamentais
- Colaboração entre Development e Operations
- Automação de processos repetitivos
- Medição e monitoramento contínuos
- Compartilhamento de responsabilidades
- Feedback rápido e contínuo

### Os Três Caminhos do DevOps
- **Primeiro Caminho**: Flow (fluxo de trabalho otimizado)
- **Segundo Caminho**: Feedback (loops de feedback rápidos)
- **Terceiro Caminho**: Experimentação e Aprendizado Contínuo

### Práticas Essenciais
- Integração Contínua (CI)
- Entrega Contínua (CD)
- Deployment Contínuo
- Infrastructure as Code (IaC)
- Monitoramento e Observabilidade
- Testes automatizados

### Cultura e Mindset
- Blameless postmortems (retrospectivas sem culpa)
- Fail fast, learn faster
- You build it, you run it
- Colaboração sobre silos
- Automação sobre processos manuais
- Empatia entre times

### Métricas DevOps (DORA Metrics)
- Deployment Frequency (frequência de deploy)
- Lead Time for Changes (tempo de mudança)
- Time to Restore Service (tempo de recuperação)
- Change Failure Rate (taxa de falha)

### Benefícios do DevOps
- Entregas mais rápidas e frequentes
- Maior estabilidade e confiabilidade
- Melhor colaboração entre equipes
- Redução de custos operacionais
- Maior satisfação do cliente

---

## 2. Git e Controle de Versão

### Fundamentos de Controle de Versão
- O que é controle de versão e por que usar
- Sistemas centralizados vs distribuídos
- História e evolução do Git

### Conceitos Básicos do Git
- Repositórios locais e remotos
- Working directory, staging area e repository
- Commits e histórico
- Branches e merges
- HEAD, tags e referencias

### Comandos Essenciais
- Configuração inicial: `git config`
- Iniciando repositórios: `git init`, `git clone`
- Trabalhando com arquivos: `git add`, `git commit`, `git status`
- Histórico: `git log`, `git diff`, `git show`
- Navegação: `git checkout`, `git switch`
- Desfazendo mudanças: `git reset`, `git revert`, `git restore`

### Trabalhando com Branches
- Criando e alternando branches
- Estratégias de branching: Git Flow, GitHub Flow, Trunk-Based
- Merge vs Rebase: quando usar cada um
- Resolvendo conflitos
- Branch protection rules

### Trabalhando com Repositórios Remotos
- Adicionando remotes: `git remote`
- Sincronizando: `git fetch`, `git pull`, `git push`
- Forks e upstream
- Pull Requests / Merge Requests
- Code review e colaboração

### Boas Práticas
- Commits atômicos e mensagens descritivas
- Conventional Commits
- Não commitar secrets ou credenciais
- .gitignore e arquivos sensíveis
- Uso de tags para versionamento semântico
- Mantendo histórico limpo

### Git Avançado
- Cherry-pick para commits seletivos
- Stash para trabalho temporário
- Bisect para debug
- Submodules e subtrees
- Hooks para automação
- Git LFS para arquivos grandes

### GitHub/GitLab
- Issues e project management
- GitHub Actions / GitLab CI
- Wikis e documentação
- GitHub Pages
- Organizações e permissões
- Protected branches e CODEOWNERS

### Estratégias de Versionamento
- Semantic Versioning (SemVer)
- CalVer (Calendar Versioning)
- Releases e changelog
- Tagging e release notes

---

## 3. Linux e Fundamentos de Redes

### Linux Essencial para DevOps
- Comandos fundamentais e navegação no sistema de arquivos
- Gerenciamento de processos e serviços (systemd)
- Permissões, usuários e grupos
- Logs do sistema e troubleshooting
- Shell scripting para automação básica
- Gerenciamento de pacotes (apt, yum, dnf)

### Redes e Protocolos TCP/IP
- Modelo OSI e TCP/IP: camadas e funcionamento
- Endereçamento IP, sub-redes e CIDR
- Protocolos fundamentais: TCP, UDP, ICMP
- DNS: resolução de nomes e configuração
- HTTP/HTTPS: funcionamento e headers
- Portas, sockets e conexões de rede
- Ferramentas de diagnóstico: ping, traceroute, netstat, ss, tcpdump
- Firewall básico com iptables/nftables
- Conceitos de load balancing e proxy reverso

---

## 4. Docker — Contêineres na Prática

### Fundamentos de Contêineres
- O que são contêineres e por que usar
- Docker vs máquinas virtuais
- Arquitetura do Docker: daemon, cliente, registry

### Trabalhando com Docker
- Instalação e configuração do Docker
- Comandos essenciais: run, build, pull, push, exec
- Criando imagens eficientes com Dockerfile
- Multi-stage builds para otimização
- Gerenciamento de volumes e persistência de dados
- Redes no Docker: bridge, host, overlay
- Docker Compose para ambientes multi-contêiner

### Boas Práticas
- Segurança em contêineres
- Estratégias de versionamento de imagens
- Redução do tamanho de imagens
- Scan de vulnerabilidades

---

## 5. Kubernetes — Orquestração de Contêineres

### Fundamentos do Kubernetes
- Arquitetura e componentes principais (control plane, nodes)
- Conceitos: Pods, ReplicaSets, Deployments, Services
- Namespaces para organização e isolamento

### Configuração e Gerenciamento
- Criando um cluster local (kind, minikube, k3s)
- kubectl: comandos essenciais
- Manifestos YAML: estrutura e boas práticas
- ConfigMaps e Secrets para configuração
- Volumes e PersistentVolumes

### Recursos Avançados
- DaemonSets, StatefulSets e Jobs
- Estratégias de deployment: RollingUpdate, Recreate
- Health checks: liveness, readiness e startup probes
- HorizontalPodAutoscaler (HPA)
- Ingress Controllers para exposição de serviços
- RBAC: controle de acesso e permissões
- Network Policies para segurança

### Troubleshooting
- Debugging de pods e containers
- Análise de logs com kubectl logs
- Eventos do cluster
- Comandos úteis para diagnóstico

---

## 6. Helm Charts — Gerenciamento de Aplicações

### Introdução ao Helm
- O que é Helm e por que usar
- Arquitetura: charts, releases, repositories
- Instalação e configuração do Helm

### Trabalhando com Charts
- Estrutura de um Helm Chart
- Templates e funções do Helm
- Values.yaml: parametrização e customização
- Instalando e gerenciando releases
- Helm repositories públicos e privados

### Criação de Charts
- Criando seu próprio chart do zero
- Helpers e funções reutilizáveis
- Dependências entre charts
- Hooks para ciclo de vida
- Versionamento e empacotamento

### Boas Práticas
- Organização de values por ambiente
- Testes de charts
- Documentação e README
- Chart Museum para repositórios privados

---

## 7. Observabilidade: Prometheus, Grafana e Loki

### Fundamentos de Observabilidade
- Os três pilares: métricas, logs e traces
- Diferença entre monitoramento e observabilidade
- SLIs, SLOs e SLAs

### Prometheus
- Arquitetura e modelo de dados
- PromQL: linguagem de consulta
- Configuração de scraping e service discovery
- Exporters: node_exporter, kube-state-metrics
- Recording rules e alerting rules
- Alertmanager: configuração e roteamento
- Prometheus Operator no Kubernetes

### Grafana
- Instalação e configuração
- Data sources e integração com Prometheus
- Criando dashboards eficientes
- Variáveis e templating
- Painéis e visualizações
- Alertas no Grafana
- Dashboards públicos e importação

### Grafana Loki
- Arquitetura e componentes
- Agregação de logs no Kubernetes
- LogQL: consulta de logs
- Promtail: coleta e envio de logs
- Integração Loki + Grafana
- Correlação entre métricas e logs

### Monitoramento de Kubernetes
- Métricas nativas do cluster
- Monitoramento de pods e containers
- Recursos e limites
- Alertas essenciais para produção

---

## 8. CI/CD com GitHub Actions

### Introdução ao GitHub Actions
- O que é CI/CD e seus benefícios
- Arquitetura do GitHub Actions
- Workflows, jobs, steps e actions
- GitHub-hosted vs self-hosted runners

### Configuração de Pipelines
- Estrutura do arquivo `.github/workflows/*.yml`
- Eventos e triggers (push, pull_request, schedule)
- Contexts e variáveis de ambiente
- Secrets e configurações sensíveis

### Pipelines para DevOps
- Build e teste de aplicações
- Build de imagens Docker
- Push para registries (Docker Hub, GHCR, GCR)
- Análise de código e linting
- Testes automatizados
- Scan de segurança em imagens

### Estratégias Avançadas
- Matrix builds para múltiplas versões
- Artifacts e cache para otimização
- Actions reutilizáveis e composite actions
- Deploy automatizado para Kubernetes
- Integração com ArgoCD
- Aprovações e ambientes protegidos

### Boas Práticas
- Segurança em pipelines
- Otimização de tempo de execução
- Logs e debugging
- Versionamento de workflows

---

## 9. GitOps e Continuous Delivery com ArgoCD

### Fundamentos de GitOps
- O que é GitOps e seus princípios
- Git como source of truth
- Declarative infrastructure
- Benefícios do GitOps no Kubernetes

### ArgoCD: Instalação e Configuração
- Arquitetura do ArgoCD
- Instalação no cluster Kubernetes
- Interface Web e CLI
- Configuração de repositórios

### Gerenciamento de Aplicações
- Criando Applications no ArgoCD
- Sync policies: manual vs automático
- Self-healing e auto-sync
- Health status e sync status
- Prune resources

### Estratégias de Deploy
- App of Apps pattern
- Multi-cluster deployment
- Promoção entre ambientes (dev, staging, prod)
- Rollback e histórico de versões
- Sync waves e hooks

### Integração com Helm
- Helm charts no ArgoCD
- Value files por ambiente
- Helm parameters e overrides

### Boas Práticas
- Organização de repositórios Git
- Estrutura de diretórios para múltiplos ambientes
- RBAC e controle de acesso
- Notificações e alertas
- Backup e disaster recovery

---

## 10. Introdução ao Terraform

### O que é Infrastructure as Code (IaC)
- Conceito de infraestrutura como código
- Benefícios do IaC: versionamento, reprodutibilidade, documentação
- Ferramentas de IaC: Terraform, Pulumi, CloudFormation
- Declarativo vs Imperativo

### Fundamentos do Terraform
- O que é Terraform e por que usar
- HashiCorp Configuration Language (HCL)
- Arquitetura do Terraform
- Providers: AWS, GCP, Azure, Kubernetes, etc.
- Recursos (resources) e fontes de dados (data sources)

### Instalação e Configuração
- Instalando o Terraform
- Estrutura básica de um projeto
- Arquivo de configuração: `main.tf`, `variables.tf`, `outputs.tf`
- Inicialização: `terraform init`

### Comandos Essenciais
- `terraform plan`: visualizar mudanças
- `terraform apply`: aplicar mudanças
- `terraform destroy`: destruir recursos
- `terraform validate`: validar sintaxe
- `terraform fmt`: formatar código
- `terraform show` e `terraform state`: inspecionar estado

### Gerenciamento de Estado
- O que é o arquivo de estado (terraform.tfstate)
- Estado local vs estado remoto
- Backend remoto: S3, GCS, Terraform Cloud
- State locking para evitar conflitos
- Comandos de estado: `terraform state list`, `terraform state show`

### Variáveis e Outputs
- Declarando variáveis de entrada
- Tipos de variáveis: string, number, bool, list, map, object
- Valores padrão e validação
- Variáveis de ambiente e arquivos .tfvars
- Outputs para expor informações

### Módulos Terraform
- O que são módulos e por que usar
- Criando módulos reutilizáveis
- Módulos locais vs módulos remotos
- Terraform Registry e módulos públicos
- Versionamento de módulos
- Composição de módulos

### Recursos Avançados
- Count e for_each para múltiplos recursos
- Condicionais e expressões
- Functions built-in do Terraform
- Dynamic blocks
- Provisioners (com cautela)
- Workspaces para múltiplos ambientes

### Exemplo Prático
- Provisionando VMs na nuvem
- Criando redes e sub-redes
- Configurando load balancers
- Deploy de cluster Kubernetes
- Gerenciamento de recursos no Kubernetes via Terraform

### Boas Práticas
- Estrutura de diretórios e organização
- Versionamento de código e estado
- Uso de módulos para reuso
- Separação por ambientes (dev, staging, prod)
- Documentação com README
- Code review e validação
- Testes de infraestrutura (Terratest)
- Segurança: não commitar secrets, usar variables sensíveis

### Integração com CI/CD
- Terraform em pipelines do GitHub Actions
- Validação automatizada
- Plan e Apply automatizado
- Aprovação manual para produção
- Drift detection

---

## 11. Introdução ao Ansible

### O que é Ansible
- Gerenciamento de configuração e automação
- Ansible vs outras ferramentas (Puppet, Chef, Salt)
- Arquitetura agentless (sem agente)
- Push vs Pull model

### Conceitos Fundamentais
- Control node e managed nodes
- Inventory: definindo hosts
- Playbooks: automação em YAML
- Tasks, plays e roles
- Módulos do Ansible
- Idempotência: executar múltiplas vezes com mesmo resultado

### Instalação e Configuração
- Instalando Ansible
- Configuração do arquivo `ansible.cfg`
- Configuração de SSH e autenticação
- Teste de conectividade: `ansible all -m ping`

### Inventory
- Arquivo de inventory: INI vs YAML
- Grupos de hosts
- Variáveis de inventory
- Inventory dinâmico (cloud providers)
- Patterns para selecionar hosts

### Playbooks
- Estrutura de um playbook
- Tasks e handlers
- Ordem de execução
- Variables e facts
- Loops e condicionais
- Tags para execução seletiva
- Includes e imports

### Módulos Essenciais
- **Sistema**: `command`, `shell`, `script`
- **Arquivos**: `copy`, `template`, `file`, `lineinfile`
- **Pacotes**: `apt`, `yum`, `dnf`, `package`
- **Serviços**: `service`, `systemd`
- **Usuários**: `user`, `group`
- **Cloud**: módulos AWS, GCP, Azure
- **Containers**: `docker_container`, `docker_image`

### Roles
- Estrutura de roles
- Criando roles reutilizáveis
- Ansible Galaxy: repositório de roles
- Dependências entre roles
- Variáveis de roles

### Templates com Jinja2
- Criando templates dinâmicos
- Variáveis e filtros
- Condicionais e loops em templates
- Facts do sistema

### Ansible Vault
- Criptografando dados sensíveis
- Criando e editando arquivos vault
- Usando secrets em playbooks
- Boas práticas de segurança

### Exemplo Prático
- Configurando servidores web (Nginx/Apache)
- Deploy de aplicações
- Configuração de usuários e permissões
- Instalação e configuração de Docker
- Setup de clusters Kubernetes
- Backup e restore automatizado

### Ansible para Kubernetes
- Módulo `kubernetes.core`
- Deploy de aplicações no K8s
- Gerenciamento de namespaces e recursos
- Integração com Helm

### Boas Práticas
- Estrutura de projetos Ansible
- Organização de inventories por ambiente
- Uso de roles para modularização
- Versionamento com Git
- Testes de playbooks (Molecule)
- Documentação clara
- Handlers para ações reativas
- Check mode para dry-run

### Integração com CI/CD
- Ansible em pipelines
- Testes automatizados
- Deploy com Ansible
- Integração com Terraform (provisioning + configuration)
- AWX/Ansible Tower para interface web

### Terraform + Ansible: Melhor dos Dois Mundos
- Terraform para provisioning de infraestrutura
- Ansible para configuração e gerenciamento
- Workflow integrado
- Passando outputs do Terraform para Ansible
- Exemplo prático de integração

---

## 12. Encerramento e Boas Práticas

### Revisão dos Conceitos-Chave
- Jornada completa: do código ao deploy
- Integração entre as ferramentas
- Pipeline end-to-end de DevOps

### Ferramentas Complementares
- Recursos para aprofundamento
- Comunidades e fóruns
- Certificações relevantes

### Cultura DevOps
- Colaboração entre times
- Automação contínua
- Melhoria contínua (Kaizen)
- Postmortem e aprendizado com incidentes


### Dicas Finais
- Mantenha-se atualizado
- Contribua com projetos open source
- Documente tudo
- Automatize processos repetitivos
- Priorize segurança desde o início

---

**Boa jornada na sua evolução DevOps! 🚀**
