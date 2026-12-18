<div align="center">

# 📨 Lemos MS · Kafka on Kubernetes

**Microsserviços .NET conversando por Kafka, com Clean Architecture e deploy em Kubernetes.**

![.NET](https://img.shields.io/badge/.NET_9-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 💡 O que mostra

- 📤 **Produtor e consumidor separados**: quem envia não sabe quem recebe, e cada lado escala sozinho
- 🧱 **Clean Architecture**: domínio, infraestrutura e apresentação em camadas
- ☸️ **Pronto para cluster**: manifests Kubernetes em `k8s/` e Kafka local via Docker Compose

## 🔄 Fluxo

```mermaid
flowchart LR
    F[🖥️ Frontend] -->|mensagem| S[SendApi]
    S -->|publica no tópico| K{{Kafka}}
    K -->|consome| R[ReceiveApi]
    R -->|grava| DB[(SQLite)]
```

## 📂 Estrutura

| Pasta | Papel |
|---|---|
| `src/Domain` | 🧩 Entidades (`Message`) |
| `src/Application` | Casos de uso |
| `src/Infrastructure` | 🔌 `KafkaProducer` e `KafkaConsumer` |
| `src/Presentation` | 🌐 `SendApi` e `ReceiveApi` |
| `k8s/` | ☸️ Manifests de deploy |
| `docker-compose.yml` | Kafka + Zookeeper locais |

## 🚀 Rodar

```bash
docker-compose up          # Kafka + Zookeeper
```

Suba a `SendApi` e a `ReceiveApi` e teste com o arquivo `api-requests.http`. Para o cluster, aplique os arquivos de `k8s/`.

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>
