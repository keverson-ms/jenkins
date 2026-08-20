# jenkins

Servidor Jenkins com duas formas de execução: Docker Compose (com Docker-in-Docker) ou Kubernetes (com o plugin Kubernetes para agentes dinâmicos).

## Estrutura

- `Dockerfile` — imagem do Jenkins controller com `docker-cli` instalado (usada apenas no fluxo Docker Compose).
- `docker-compose.yml` — Jenkins + serviço `docker:dind` para executar builds Docker.
- `k8s/` — manifestos para rodar o Jenkins em um cluster Kubernetes.

## Docker Compose

```
docker-compose up -d --build
```

- Jenkins: http://localhost:8080
- Porta 50000: conexão de agentes JNLP
- O serviço `docker` (dind) fornece o daemon Docker acessado via `DOCKER_HOST=tcp://docker:2376`, com TLS.
- Dados persistidos no volume `jenkins_home`.

## Kubernetes

Arquivos em `k8s/`, usa a imagem oficial `jenkins/jenkins:lts` (não precisa do `Dockerfile`).

```
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

- Jenkins: `http://<node-ip>:30080`
- Porta `30050`: agentes JNLP legados
- `serviceaccount.yaml` dá permissão ao Jenkins (via plugin Kubernetes) para criar pods de agente dinamicamente no namespace `jenkins` — não usa Docker-in-Docker.
- Dados persistidos no PVC `jenkins-home` (ajustar `storageClassName` conforme o cluster).
- Após o primeiro acesso: instalar o plugin **Kubernetes** e configurar um "Kubernetes Cloud" apontando para o namespace `jenkins` com pod templates para os agentes de build.
