# Serverless Vending Machine Validation

[English](README.md) | [Português (Brasil)](README.pt-BR.md)

A cloud-native, event-driven system for field validation of offline vending machines, designed to keep operations running when the central system is unavailable. Developed as a Bachelor's thesis in Computer Engineering at UTFPR, using the Crane National 168 as a case study.

**Go · Flutter · Google Cloud Platform · Terraform · Firestore · Pub/Sub**

## Key results

| Experiment | Observed result |
| --- | --- |
| Simulated central system outage | All 12 events consumed after recovery, in per-machine order, without duplicates |
| 100 simulated concurrent operators | **452 ms** p95 latency at the API Gateway; 467 ms p95 at the client |
| Load test throughput (configuration C) | 120.6 requests/s with up to two function instances in steady state |
| First request after inactivity | Median client latency reduced from approximately **6.0 s to 1.21 s** through scheduled gateway warm-up |

These results were obtained in the development environment with a simulated central system; they are not production service-level guarantees. See the [resilience report](docs/avaliacao/resiliencia.md) and [scalability report](docs/avaliacao/escalabilidade.md) for methods, evidence, and limitations.

## Mobile application

Original screenshots from the thesis (Figures 6 and 7), captured on a Motorola Edge 50 Pro on November 3, 2026. The application interface is in Brazilian Portuguese.

### Main validation workflow

| Operator login | QR sticker recognized | Validation and readings | Visit completed |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/app/01-login.png" width="175" alt="Operator login screen"> | <img src="docs/assets/app/02-qr-recognized.png" width="175" alt="Recognized vending machine QR sticker"> | <img src="docs/assets/app/03-validation-result.png" width="175" alt="Validation result and readings form"> | <img src="docs/assets/app/04-visit-completed.png" width="175" alt="Visit completed confirmation"> |

### Error handling and recovery

<details>
<summary>View six exception states</summary>

| Invalid QR code | Expired sticker | No connection |
| :---: | :---: | :---: |
| <img src="docs/assets/app/05-invalid-qr.png" width="175" alt="Unrecognized QR code"> | <img src="docs/assets/app/06-expired-sticker.png" width="175" alt="Expired QR sticker"> | <img src="docs/assets/app/07-no-connection.png" width="175" alt="Connection unavailable with retry option"> |

| Authentication unavailable | Validation in progress (HTTP 409) | Validation expired |
| :---: | :---: | :---: |
| <img src="docs/assets/app/08-authentication-unavailable.png" width="175" alt="Authentication unavailable"> | <img src="docs/assets/app/09-validation-in-progress.png" width="175" alt="Existing validation with resume option"> | <img src="docs/assets/app/10-validation-expired.png" width="175" alt="Validation expired with option to scan another code"> |

</details>

The screens demonstrate the implemented field workflow and how the application presents actionable feedback when validation, authentication, or connectivity problems occur.

## Problem statement

Machines without network connectivity rely on an operator's mobile application and a central system for field validation. Direct dependence on the central system can halt field operations during outages.

This project separates the validation service from central-system availability, persists validation records independently, and delivers events asynchronously. The vending machine itself operates offline; the mobile application still requires connectivity to the validation service for remote operations.

## Architecture

```mermaid
flowchart LR
  OP([Field operator]) --> APP[Flutter Android app]
  APP -->|Email and password| FA[Firebase Authentication]
  FA -->|JWT| APP
  APP -->|HTTPS + JWT| GW[API Gateway]
  GW -->|Service identity| FN[Cloud Run function / Go]
  FN <--> FS[(Firestore)]
  FN --> PS[[Pub/Sub]]
  PS --> SC[Simulated central system]
  PS -. Repeated failures .-> DLQ[[Dead-letter queue]]
  SCH[Cloud Scheduler] -->|Reconciliation| FN
  SCH -->|Health request| GW
  FN --> OBS[Cloud Logging and Monitoring]
```

See the [complete architecture](docs/arquitetura.md), including security boundaries, error flows, component responsibilities, and deployment design.

## Technology stack

| Layer | Technology |
| --- | --- |
| Mobile | Flutter, Dart, Android |
| Backend | Go, Clean Architecture, Cloud Run functions |
| API | REST, OpenAPI 3.0, Google Cloud API Gateway |
| Authentication and security | Firebase Authentication, JWT, Ed25519-signed QR payloads, Secret Manager |
| Persistence and messaging | Firestore, Pub/Sub, dead-letter queues |
| Scheduled operations | Cloud Scheduler |
| Infrastructure | Terraform, GCP |
| Observability | Cloud Logging, Cloud Monitoring |
| Engineering workflow | GitHub Actions, Make, Docker (optional tooling and emulators) |

## Engineering decisions

- **Decoupling:** independent persistence and asynchronous delivery allow field validation to continue during central-system outages.
- **Reliability:** idempotent requests, duplicate detection at the consumer, retries, dead-letter handling, and scheduled reconciliation address common distributed-system failure modes.
- **Security:** signed QR payloads, authenticated API requests, service identities, and managed secrets establish separate trust boundaries.
- **Scalability:** experiments compare function concurrency, CPU allocation, and instance limits rather than assuming serverless scaling is sufficient by default.
- **Cold-start mitigation:** scheduled lightweight requests reduce gateway initialization overhead, as documented in [ADR-0017](docs/adr/0017-aquecimento-do-gateway-por-trafego-periodico.md).

All architecture decisions are available in the [ADR directory](docs/adr).

## Testing and performance evaluation

The project includes automated tests and end-to-end scenarios, device-side and service-side fault injection, and load tests with 10, 50, and 100 virtual operators. The mobile workflow was also exercised on a physical Android device.

| Load configuration | Gateway p95 at 100 operators | Throughput | Instances |
| --- | --- | --- | --- |
| A — concurrency 1, 1/6 vCPU | 1,834 ms | 78.3 req/s (saturated) | 10 |
| C — concurrency 80, 1 vCPU | 452 ms | 120.6 req/s | 2 in steady state |

The comparison illustrates how instance limits and request concurrency affect queuing latency. The warm-up experiment reduced median first-request latency, but the maximum remained approximately 2.19 s. These observations are specific to the tested environment and workload.

- [Resilience and independence evaluation](docs/avaliacao/resiliencia.md)
- [Scalability and cold-start evaluation](docs/avaliacao/escalabilidade.md)
- [Comparative analysis](docs/avaliacao/analise-comparativa.md)

## Repository structure

```text
api/                       OpenAPI contract and payload examples
servico/                   Go validation service
aplicativo/                Flutter mobile application
sistema-central-simulado/  Simulated central system and E2E suite
ferramentas/               Emulator, fault injection and load-test tools
infra/
  bootstrap/               Cloud project bootstrap
  modulos/                 Reusable Terraform modules
  ambientes/dev/           Development environment composition
docs/
  requisitos.md            Functional and non-functional requirements
  payload-qr.md            Signed QR payload specification
  modelo-dados.md          Data and event models
  arquitetura.md           Architecture and exception flows
  diagramas/               Mermaid diagram sources
  avaliacao/               Experimental reports and evidence
  adr/                     Architecture decision records
  operacao/                Environment setup and conventions
  referencias/             Academic references
```

## Getting started

### Prerequisites

- Linux or macOS with Git, curl and Make; Docker is optional for alternative tooling.
- [mise](https://mise.jdx.dev), [FVM](https://fvm.app), and the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install). Toolchain versions are pinned in `.mise.toml` and `aplicativo/.fvmrc`.
- A Google Cloud account with billing enabled for cloud deployment.
- A physical Android device with USB debugging for camera-based QR validation.

```bash
git clone https://github.com/ThiagoCristovao/serverless-vending-validation.git
cd serverless-vending-validation
make configurar
gcloud auth login
gcloud auth application-default login
```

Follow the [environment setup guide](docs/operacao/configuracao-ambiente.md) to configure the GCP project, billing, bootstrap resources, and Terraform backend. Review costs and resource plans before applying infrastructure changes.

### Common commands

| Command | Purpose |
| --- | --- |
| `make ajuda` | List available targets |
| `make configurar` | Install the pinned toolchain |
| `make verificar` | Run Terraform, OpenAPI, Go and Flutter checks used by CI |
| `make infra-bootstrap-apply` | Apply cloud bootstrap resources |
| `make infra-dev-init` | Initialize the development environment |
| `make api-lint` | Validate the API contract |
| `make central-executar` | Run the simulated central system against dev |
| `make e2e` | Run end-to-end tests against dev |
| `make experimento CENARIO=…` | Run a fault-injection scenario |
| `make carga OPERADORES=… CONFIGURACAO=…` | Run a load experiment |
| `make carga-frio CONFIGURACAO=…` | Measure cold-start latency |

The detailed setup and experiment reports remain in Portuguese. The original development conventions and sprint history are preserved in [README.pt-BR.md](README.pt-BR.md), the [sprint plan](docs/planejamento-sprints.md), and the [conventions guide](docs/operacao/convencoes.md).

## Academic context

**Thesis:** Mobile Application with Serverless Architecture for Vending Machine Validation  
**Author:** Thiago Cristovão de Souza  
**Advisor:** Prof. Muriel de Souza Godoi  
**Institution:** Federal University of Technology – Paraná (UTFPR), Apucarana campus  
**Program:** Computer Engineering

The implementation and experimental evaluation were completed in the academic development environment. The central system is simulated.

## License

[GPL-3.0](LICENSE).
