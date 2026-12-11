# GLPI-IA-Sexta-Feira

Assistente de Inteligência Artificial para **auxílio técnico** e **implementação assistida** no GLPI.

## Arquitetura
- **Treinamento e preparação (`colab/`):** Limpeza, anonimização de dados, testes de prompt e fine-tuning no Google Colab.
- **Hospedagem e inferência (`api/`):** API local rodando em Máquina Virtual (VM) no servidor físico interno, mantendo os dados na rede corporativa.
- **Integração (`glpi/`):** Webhooks, scripts e payloads para comunicação segura entre GLPI e a API da IA.

## Estrutura do Repositório
- `api/` — Serviço de inferência e endpoints da IA na VM
- `colab/` — Notebooks de preparação de datasets e avaliação
- `glpi/` — Integração e exemplos de payload com o GLPI
- `prompts/` — Prompts de sistema versionados
