# Cluster Kubernetes Multi-Master com Alta Disponibilidade (HA)


## 📋 Sobre o Projeto

Este projeto implementa um cluster Kubernetes de produção com alta disponibilidade (HA), utilizando múltiplos control planes (masters) e um load balancer HAProxy para distribuição de carga e tolerância a falhas.

A arquitetura foi projetada para suportar falhas de até 2 masters simultaneamente, garantindo continuidade operacional do cluster.

## 🏗️ Arquitetura

```
                    ┌─────────────────┐
                    │    HAProxy      │
                    │  Load Balancer  │
                    │   (Port 6443)   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
         ┌────▼────┐    ┌────▼────┐   ┌────▼────┐
         │ Master1 │    │ Master2 │   │ Master3 │
         │  (etcd) │◄───┤  (etcd) │◄──┤  (etcd) │
         │ Control │    │ Control │   │ Control │
         │  Plane  │    │  Plane  │   │  Plane  │
         └────┬────┘    └────┬────┘   └────┬────┘
              │              │              │
       ┌──────┼──────────────┼──────────────┼──────┐
       │      │              │              │      │
   ┌───▼───┐ ┌▼──────┐  ┌───▼───┐     ┌────▼────┐
   │Worker1│ │Worker2│  │Worker3│     │  Pods   │
   │       │ │       │  │       │     │ Running │
   └───────┘ └───────┘  └───────┘     └─────────┘
```

## 🚀 Componentes do Cluster

### Infraestrutura

| Componente | Quantidade | Especificação | Função |
|------------|------------|---------------|--------|
| **HAProxy** | 1 | t3.small (2 vCPU, 2GB RAM) | Load Balancer para API Server |
| **Masters** | 3 | t3.medium (2 vCPU, 4GB RAM) | Control Plane + etcd |
| **Workers** | 3 | t3.medium+ (2 vCPU, 4GB RAM+) | Execução de workloads |

### Stack Tecnológica

- **Sistema Operacional**: Ubuntu Server 24.04 LTS (AMD64)
- **Kubernetes**: v1.31.x
- **Container Runtime**: containerd v1.7.28
- **CNI (Network Plugin)**: Calico v3.27.0
- **Load Balancer**: HAProxy 2.x
- **Cloud Provider**: AWS (EC2)

## ✨ Características

- ✅ **Alta Disponibilidade**: 3 control planes com etcd distribuído
- ✅ **Tolerância a Falhas**: Suporta falha de até 2 masters
- ✅ **Load Balancing**: HAProxy distribui requisições entre os masters
- ✅ **Rede Overlay**: Calico com encapsulamento VXLAN
- ✅ **Escalabilidade**: Fácil adição de novos workers
- ✅ **Segurança**: Comunicação TLS entre componentes
- ✅ **Produção-Ready**: Configuração enterprise-grade

## 📦 Pré-requisitos

### AWS

- Conta AWS ativa
- 7 instâncias EC2 (Ubuntu 24.04)
- Security Groups configurados
- VPC com sub-rede privada

### Portas Necessárias

#### HAProxy
- `6443` - Kubernetes API Server
- `8080` - Stats/Monitoring (opcional)

#### Masters (Control Plane)
- `6443` - Kubernetes API Server
- `2379-2380` - etcd server client API
- `10250` - Kubelet API
- `10251` - kube-scheduler
- `10252` - kube-controller-manager

#### Workers
- `10250` - Kubelet API
- `30000-32767` - NodePort Services

#### Todos os Nodes
- `22` - SSH

## 🛠️ Instalação

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/k8s-ha-cluster.git
cd k8s-ha-cluster
```

### 2. Configuração dos IPs

Edite o arquivo `inventory.ini` com os IPs das suas instâncias EC2:

```ini
[haproxy]
haproxy ansible_host=<IP_HAPROXY>

[masters]
master1 ansible_host=<IP_MASTER1>
master2 ansible_host=<IP_MASTER2>
master3 ansible_host=<IP_MASTER3>

[workers]
worker1 ansible_host=<IP_WORKER1>
worker2 ansible_host=<IP_WORKER2>
worker3 ansible_host=<IP_WORKER3>
```

### 3. Siga o Guia de Instalação

Consulte o arquivo [INSTALL.md](INSTALL.md) para instruções detalhadas passo a passo.

**Resumo das etapas:**
1. Preparação de todas as máquinas
2. Configuração do HAProxy
3. Inicialização do primeiro master
4. Adição dos demais masters
5. Adição dos workers
6. Validação do cluster

## 🔐 Configuração de Segurança

### Security Group (AWS)

```hcl
# HAProxy
ingress {
  from_port   = 6443
  to_port     = 6443
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}

# Masters - API Server
ingress {
  from_port   = 6443
  to_port     = 6443
  protocol    = "tcp"
  cidr_blocks = ["10.0.0.0/16"]
}

# Masters - etcd
ingress {
  from_port   = 2379
  to_port     = 2380
  protocol    = "tcp"
  cidr_blocks = ["10.0.0.0/16"]
}
```

### Certificados TLS

Os certificados são gerados automaticamente pelo kubeadm durante a inicialização. Validade padrão: **1 ano**.

Para renovar:
```bash
sudo kubeadm certs renew all
```

## 📊 Monitoramento

### Verificar Status do Cluster

```bash
# Status dos nodes
kubectl get nodes -o wide

# Pods do sistema
kubectl get pods -A

# Status dos componentes
kubectl get cs

# Logs do HAProxy
ssh haproxy
sudo tail -f /var/log/haproxy.log
```

### HAProxy Stats Dashboard

Acesse: `http://<IP_HAPROXY>:8080/stats`
- **Usuário**: admin
- **Senha**: senha123

## 🧪 Testes de Alta Disponibilidade

### Teste 1: Failover do Master

```bash
# Simular falha de um master
ssh master2
sudo systemctl stop kubelet

# Verificar que o cluster continua funcionando
kubectl get nodes
kubectl create deployment test --image=nginx
```

### Teste 2: Load Balancing

```bash
# Monitorar distribuição de requisições
watch -n 1 'curl -k https://<IP_HAPROXY>:6443/livez -I 2>/dev/null | head -n 1'
```

### Teste 3: Deploy de Aplicação

```bash
# Deploy de teste
kubectl create deployment nginx --image=nginx --replicas=6
kubectl expose deployment nginx --port=80 --type=NodePort

# Verificar distribuição dos pods
kubectl get pods -o wide
```

## 🔧 Manutenção

### Adicionar Novo Worker

```bash
# No master1, gerar novo token
kubeadm token create --print-join-command

# No novo worker, executar o comando gerado
sudo kubeadm join haproxy:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>
```

### Remover Node

```bash
# Drenar o node
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Remover do cluster
kubectl delete node <node-name>

# No próprio node
sudo kubeadm reset
sudo rm -rf /etc/cni /etc/kubernetes /var/lib/kubelet /var/lib/etcd
```

### Atualizar Kubernetes

```bash
# Atualizar masters (um por vez)
sudo apt update
sudo apt-mark unhold kubeadm
sudo apt install -y kubeadm=1.31.x-*
sudo apt-mark hold kubeadm

sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.31.x

# Atualizar kubelet e kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt install -y kubelet=1.31.x-* kubectl=1.31.x-*
sudo apt-mark hold kubelet kubectl

sudo systemctl restart kubelet
```

## 📈 Escalabilidade

### Adicionar Mais Masters (5, 7, etc.)

Para aumentar ainda mais a disponibilidade:

1. Configure novos servers no HAProxy
2. Use `kubeadm join` com flag `--control-plane`
3. Sempre use **números ímpares** de masters (etcd quorum)

### Adicionar Mais Workers

Sem limite! Adicione quantos workers forem necessários para sua carga de trabalho.

## 🐛 Troubleshooting

### Nodes NotReady

```bash
# Verificar logs do kubelet
sudo journalctl -u kubelet -f

# Verificar CNI
kubectl get pods -n calico-system
kubectl get pods -n kube-system
```

### CoreDNS Pending

```bash
# Reinstalar CNI
kubectl delete -f calico.yaml
kubectl apply -f calico.yaml
```

### HAProxy Não Responde

```bash
# Verificar status
sudo systemctl status haproxy

# Testar configuração
sudo haproxy -c -f /etc/haproxy/haproxy.cfg

# Ver logs
sudo journalctl -u haproxy -f
```












---

⭐ **Se este projeto te ajudou, considere dar uma estrela no GitHub!** ⭐

**Status do Projeto**: ✅ Em Produção | 🔄 Manutenção Ativa | 📈 Escalável

**Última Atualização**: Novembro 2025
