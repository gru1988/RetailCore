# RetailCore — проектная работа 4

Анализ текущего состояния и план поэтапной трансформации платформы заказов RetailCore.

| Задание | Артефакты |
|---|---|
| [Task1](Task1) — сбор и анализ требований | [requirements.md](Task1/requirements.md) · [stakeholders.md](Task1/stakeholders.md) · [interview-scenarios.md](Task1/interview-scenarios.md) · [interview-analysis.md](Task1/interview-analysis.md) |
| [Task2](Task2) — анализ текущего состояния | [architecture-canvas.md](Task2/architecture-canvas.md) · [as-is-analysis.md](Task2/as-is-analysis.md) · [as-is.drawio](Task2/as-is.drawio) |
| [Task3](Task3) — целевая архитектура | [transformation.md](Task3/transformation.md) · [to-be.drawio](Task3/to-be.drawio) |
| [Task4](Task4) — планирование миграции | [migration-roadmap.md](Task4/migration-roadmap.md) · [cutover-plan.md](Task4/cutover-plan.md) |

Диаграммы `.drawio` открываются в [diagrams.net](https://app.diagrams.net) (File → Open from → Device) или в VS Code с расширением Draw.io Integration. Mermaid-диаграммы внутри `.md` GitHub отображает сам.

**Принцип работы с данными:** числовые требования (SLA/SLO, RTO/RPO, p95/p99, RPS/TPS), которых нет во входных материалах, не придуманы. Они вынесены как пробелы GAP-01…GAP-14 с указанием, у кого их уточнить (`Task1/requirements.md`, раздел 6).
