# ✈️ Agência Magno Viagens — Salesforce CRM App

Aplicação corporativa desenvolvida na plataforma **Salesforce (Lightning Experience)** em arquitetura **SFDX (Salesforce DX)** para gestão completa de clientes, catálogo de destinos, pacotes turísticos, atividades e reservas de viagem.

O projeto foi estruturado seguindo as boas práticas da plataforma (*Declarative First*), priorizando integridade de dados, automação de processos de negócio e versionamento de metadados via CLI.

---

## 🏗️ Arquitetura e Modelo de Dados

A solução combina objetos padrão do CRM com **6 objetos customizados** relacionados entre si para cobrir todo o ciclo operacional da agência:

* **`Account` (Contas):** Gestão de contas corporativas e parceiros comerciais.
* **`Cliente__c` (Clientes):** Cadastro centralizado de viajantes e histórico de relacionamento.
* **`Destino__c` (Destinos):** Catálogo estruturado de destinos nacionais e internacionais categorizados por País e Continente.
* **`Pacote_de_Viagem__c` (Pacotes de Viagem):** Ofertas turísticas vinculadas aos destinos, contendo preço base, duração em dias e controle de disponibilidade (`Ativo`).
* **`Atividade_Turistica__c` (Atividades Turísticas):** Passeios, experiências e atrações disponíveis por localidade.
* **`Pacote_Atividade__c` (Pacote-Atividades):** Objeto de junção (*Junction Object*) para relacionamento N:N entre pacotes e atividades incluídas.
* **`Reserva__c` (Reservas):** Transação principal que vincula o `Cliente__c` ao `Pacote_de_Viagem__c`, controlando valor final, forma de pagamento e status da reserva (`Pendente`, `Confirmada`, etc.).

---

## ⚙️ Recursos e Automações Implementadas

* **Aplicativo Customizado (`Agência Magno Viagens`):** Navegação dedicada no Lightning Experience com acesso rápido a todos os objetos do domínio.
* **Integridade de Dados & Regras de Negócio:** Campos de fórmula, listas de opções (*Picklists*), relacionamentos *Lookup* / *Master-Detail* e regras de validação para impedir inconsistências em datas e valores.
* **Automação Declarativa (Salesforce Flows):** Fluxos automatizados (*Screen Flows* e *Scheduled/Record-Triggered Flows*) para agilizar o processo de reserva, atualização de status e envio de notificações/alertas por e-mail.
* **Versionamento SFDX:** Metadados extraídos da Org via Salesforce CLI (`sf project retrieve start`) e estruturados no padrão `force-app/main/default/`.

---

## 📸 Demonstração da Aplicação (Lightning Experience)

### Visão Geral dos Objetos e Catálogo de Pacotes
Menu de navegação da **Agência Magno Viagens** evidenciando o modelo de dados relacional e os 18 pacotes turísticos ativos no catálogo.

![Catálogo de Pacotes e Menu de Objetos](docs/01-pacotes-menu.png)

### Gestão de Destinos
Cadastro estruturado de destinos nacionais e internacionais organizados por país e continente.

![Lista de Destinos](docs/02-destinos.png)

### Controle de Reservas
Visão consolidada das reservas vinculando clientes aos pacotes selecionados, valores, formas de pagamento e status de confirmação.

![Gestão de Reservas](docs/03-reservas.png)

---

## 📂 Estrutura do Projeto

```text
agencia-magnovgomes-viagens/
├── config/                 # Configurações de Scratch Org
├── docs/                   # Capturas de tela e documentação visual
├── force-app/main/default/ # Metadados Salesforce (Objects, Fields, Flows, Layouts, Tabs, Apps)
├── manifest/               # Arquivo package.xml de controle de metadados
├── scripts/                # Scripts auxiliares (Apex / SOQL)
└── sfdx-project.json       # Configuração do projeto Salesforce DX
