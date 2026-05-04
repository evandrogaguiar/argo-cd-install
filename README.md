# Argo CD - Instalação em Produção (HA com Autoscaling + AWS ALB)

Guia completo para instalação do Argo CD em modo **High Availability com Autoscaling**, utilizando **AWS Application Load Balancer (ALB)** como ingress controller.

## Índice

- [Pré-requisitos](#pré-requisitos)
- [Arquitetura](#arquitetura)
- [Instalação](#instalação)
  - [1. Adicionar o repositório Helm](#1-adicionar-o-repositório-helm)
  - [2. Criar o namespace](#2-criar-o-namespace)
  - [3. Personalizar o values.yaml](#3-personalizar-o-valuesyaml)
  - [4. Instalar o chart](#4-instalar-o-chart)
- [Validação da instalação](#validação-da-instalação)
- [Acesso inicial](#acesso-inicial)
- [Upgrade](#upgrade)
- [Rollback](#rollback)
- [Desinstalação](#desinstalação)
- [Configurações importantes](#configurações-importantes)
- [Troubleshooting](#troubleshooting)

---

## Pré-requisitos

| Componente | Versão mínima |
|---|---|
| Kubernetes | >= 1.25 |
| Helm | >= 3.0 |
| AWS Load Balancer Controller | >= 2.4 |
| Worker Nodes | >= 3 (exigido pelo redis-ha) |

Antes de iniciar, certifique-se de que:

1. **AWS Load Balancer Controller** está instalado e configurado no cluster EKS.
   ```bash
   # Verificar se o controller está rodando
   kubectl get deployment -n kube-system aws-load-balancer-controller
   ```

2. **Certificado ACM** criado para o domínio do ArgoCD (ex: `argocd.example.com`).

3. **DNS** configurado (Route53 ou outro) para apontar para o ALB após a criação.

4. **Metrics Server** instalado (necessário para HPA/autoscaling).
   ```bash
   kubectl get deployment -n kube-system metrics-server
   ```

5. **Pelo menos 3 worker nodes** disponíveis (requisito do Redis HA com anti-afinidade).

---

## Arquitetura

O modo HA com autoscaling implanta os seguintes componentes:

| Componente | Réplicas | Autoscaling |
|---|---|---|
| Application Controller | 1 (StatefulSet) | Não |
| Server (API/UI) | 2-5 | Sim (HPA) |
| Repo Server | 2-5 | Sim (HPA) |
| ApplicationSet Controller | 2 | Não |
| Redis HA (3 nodes + HAProxy) | 3+3 | Não |
| Dex (SSO) | 1 | Não |
| Notifications Controller | 1 | Não |

**Fluxo de rede:**

```
Usuário → ALB (HTTPS/443) → ArgoCD Server (HTTP/8080)
                                    ↓
                              Repo Server ← Git Repos
                                    ↓
                          Application Controller → Kubernetes API
```

---

## Instalação

### 1. Adicionar o repositório Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

Verificar a versão mais recente disponível:

```bash
helm search repo argo/argo-cd --versions | head -5
```

### 2. Criar o namespace

```bash
kubectl create namespace argocd
```

### 3. Personalizar o values.yaml

Edite o arquivo `values.yaml` deste repositório e ajuste os seguintes valores obrigatórios:

| Parâmetro | Descrição | Exemplo |
|---|---|---|
| `global.domain` | Domínio do ArgoCD | `argocd.meudominio.com` |
| `configs.cm.url` | URL completa do ArgoCD | `https://argocd.meudominio.com` |
| `server.ingress.annotations.alb.ingress.kubernetes.io/certificate-arn` | ARN do certificado ACM | `arn:aws:acm:...` |
| `server.ingress.annotations.alb.ingress.kubernetes.io/scheme` | `internal` ou `internet-facing` | `internal` |

Opcionalmente ajuste:

- **Resources** (CPU/memória) conforme a carga esperada
- **Autoscaling** (min/max réplicas) conforme o número de aplicações
- **RBAC** policies para controle de acesso
- **Notifications** para integração com Slack, Teams, etc.

### 4. Instalar o chart

```bash
helm install argocd argo/argo-cd \
  --namespace argocd \
  --values values.yaml \
  --version <VERSÃO_DESEJADA> \
  --wait \
  --timeout 10m
```

Exemplo com versão específica:

```bash
helm install argocd argo/argo-cd \
  --namespace argocd \
  --values values.yaml \
  --version 7.9.0 \
  --wait \
  --timeout 10m
```

> **Nota:** O flag `--wait` garante que o Helm aguarde todos os pods ficarem prontos antes de retornar sucesso. O `--timeout 10m` é recomendado pois o Redis HA pode demorar para inicializar.

---

## Validação da instalação

### Verificar pods

```bash
kubectl get pods -n argocd
```

Saída esperada (todos os pods em `Running`):

```
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          5m
argocd-applicationset-controller-xxx-yyy           1/1     Running   0          5m
argocd-applicationset-controller-xxx-zzz           1/1     Running   0          5m
argocd-dex-server-xxx-yyy                          1/1     Running   0          5m
argocd-notifications-controller-xxx-yyy            1/1     Running   0          5m
argocd-redis-ha-haproxy-xxx-yyy                    1/1     Running   0          5m
argocd-redis-ha-haproxy-xxx-zzz                    1/1     Running   0          5m
argocd-redis-ha-haproxy-xxx-www                    1/1     Running   0          5m
argocd-redis-ha-server-0                           2/2     Running   0          5m
argocd-redis-ha-server-1                           2/2     Running   0          5m
argocd-redis-ha-server-2                           2/2     Running   0          5m
argocd-repo-server-xxx-yyy                         1/1     Running   0          5m
argocd-repo-server-xxx-zzz                         1/1     Running   0          5m
argocd-server-xxx-yyy                              1/1     Running   0          5m
argocd-server-xxx-zzz                              1/1     Running   0          5m
```

### Verificar o Ingress e ALB

```bash
kubectl get ingress -n argocd
```

```bash
# Obter o endereço do ALB
kubectl get ingress argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### Verificar HPAs

```bash
kubectl get hpa -n argocd
```

### Verificar PDBs

```bash
kubectl get pdb -n argocd
```

---

## Acesso inicial

### Obter a senha do admin

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### Login via CLI

```bash
# Instalar o CLI do ArgoCD
# https://argo-cd.readthedocs.io/en/stable/cli_installation/

argocd login argocd.example.com --username admin --password <SENHA> --grpc-web
```

### Login via UI

Acesse `https://argocd.example.com` no navegador.

- **Usuário:** `admin`
- **Senha:** obtida no passo anterior

> **Importante:** Altere a senha do admin imediatamente após o primeiro login e configure SSO (OIDC/SAML) para produção.

---

## Upgrade

Para atualizar o ArgoCD para uma nova versão:

```bash
# Atualizar o repositório
helm repo update

# Verificar as notas de release da nova versão
# https://github.com/argoproj/argo-helm/blob/main/charts/argo-cd/CHANGELOG.md

# Executar o upgrade
helm upgrade argocd argo/argo-cd \
  --namespace argocd \
  --values values.yaml \
  --version <NOVA_VERSÃO> \
  --wait \
  --timeout 10m
```

> **Atenção:** Sempre leia o CHANGELOG entre versões. Versões major podem conter breaking changes que exigem ajustes no `values.yaml`.

### Diff antes do upgrade

Para visualizar as mudanças antes de aplicar:

```bash
helm diff upgrade argocd argo/argo-cd \
  --namespace argocd \
  --values values.yaml \
  --version <NOVA_VERSÃO>
```

> Requer o plugin `helm-diff`: `helm plugin install https://github.com/databus23/helm-diff`

---

## Rollback

Em caso de problemas após um upgrade:

```bash
# Listar histórico de releases
helm history argocd -n argocd

# Rollback para a revisão anterior
helm rollback argocd <REVISÃO> -n argocd --wait
```

---

## Desinstalação

```bash
# Remover o release (mantém CRDs por padrão)
helm uninstall argocd -n argocd

# Remover o namespace
kubectl delete namespace argocd

# (Opcional) Remover CRDs manualmente
kubectl delete crd applications.argoproj.io
kubectl delete crd applicationsets.argoproj.io
kubectl delete crd appprojects.argoproj.io
```

---

## Configurações importantes

### Configurar SSO (exemplo com OIDC)

Adicione ao `values.yaml`:

```yaml
configs:
  cm:
    admin.enabled: "false"  # Desabilitar admin local após configurar SSO
    url: "https://argocd.example.com"
    dex.config: |
      connectors:
        - type: oidc
          id: okta
          name: Okta
          config:
            issuer: https://your-org.okta.com
            clientID: $dex.okta.clientID
            clientSecret: $dex.okta.clientSecret
            requestedScopes:
              - openid
              - profile
              - email
              - groups
```

### Configurar Notifications (Slack)

```yaml
notifications:
  notifiers:
    service.slack: |
      token: $slack-token
  templates:
    template.app-sync-succeeded: |
      message: |
        Application {{.app.metadata.name}} sync succeeded.
  triggers:
    trigger.on-sync-succeeded: |
      - when: app.status.operationState.phase in ['Succeeded']
        send: [app-sync-succeeded]
```

### Configurar repositórios privados

```yaml
configs:
  repositories:
    my-private-repo:
      url: https://github.com/my-org/my-repo.git
      type: git
      passwordSecret:
        name: repo-credentials
        key: password
      usernameSecret:
        name: repo-credentials
        key: username
```

### ALB internet-facing (acesso público)

Se precisar expor o ArgoCD publicamente, altere:

```yaml
server:
  ingress:
    annotations:
      alb.ingress.kubernetes.io/scheme: internet-facing
      # Restringir acesso por IP (recomendado)
      alb.ingress.kubernetes.io/inbound-cidrs: "10.0.0.0/8,172.16.0.0/12"
```

---

## Troubleshooting

### Pods do Redis HA não iniciam

**Causa:** Menos de 3 worker nodes disponíveis.

```bash
kubectl get nodes
kubectl describe pod -n argocd -l app=redis-ha
```

**Solução:** Garanta pelo menos 3 nodes ou relaxe a anti-afinidade:

```yaml
redis-ha:
  hardAntiAffinity: false
```

### ALB não é criado

**Causa:** AWS Load Balancer Controller não está instalado ou sem permissões.

```bash
# Verificar logs do controller
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller

# Verificar eventos do ingress
kubectl describe ingress -n argocd argocd-server
```

### HPA não escala

**Causa:** Metrics Server não instalado ou não reportando métricas.

```bash
kubectl top pods -n argocd
kubectl describe hpa -n argocd
```

### Erro de conexão gRPC

**Causa:** O ALB precisa suportar gRPC. A configuração `controller: aws` no ingress cria automaticamente um service separado para gRPC.

Verifique se o `backendProtocolVersion: GRPC` está configurado:

```bash
kubectl get ingress -n argocd -o yaml
```

### Rotação do secret do Redis

```bash
# Deletar o secret atual
kubectl delete secret argocd-redis -n argocd

# Executar upgrade para regenerar
helm upgrade argocd argo/argo-cd --namespace argocd --values values.yaml --wait

# Reiniciar componentes
kubectl rollout restart statefulset argocd-redis-ha-server -n argocd
kubectl rollout restart deployment argocd-redis-ha-haproxy -n argocd
kubectl rollout restart deployment argocd-server argocd-repo-server -n argocd
```

---

## Referências

- [Argo CD Helm Chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)
- [Argo CD Operator Manual - HA](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [Argo CD Operator Manual - Ingress](https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [Argo CD CLI Installation](https://argo-cd.readthedocs.io/en/stable/cli_installation/)
