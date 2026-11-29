<div align="center">
  <img src="./docs/logooAgencia.png" alt="Logo Agência Magno Viagens" width="180" />
  <h1>✈️ Agência Magno Viagens — Salesforce App</h1>
  <p>Aplicação desenvolvida na plataforma Salesforce aplicando arquitetura Salesforce DX, automações e desenvolvimento Back-end/Front-end.</p>
</div>

---

## 📋 Sobre o Projeto

O **Agência Magno Viagens** é um projeto prático desenvolvido para gerenciar operações de turismo, pacotes de viagens, clientes e oportunidades comerciais dentro do ecossistema **Salesforce CRM**.

O repositório segue a estrutura padrão **Salesforce DX (SFDX)**, permitindo o controle de versão dos metadados, deploy automatizado e organização modular do código-fonte.

---

## 🛠️ Tecnologias e Recursos Implementados

* **Plataforma:** Salesforce CRM (Lightning Experience & App Builder)
* **Modelagem de Dados:** 6 Objetos Personalizados (`Cliente__c`, `Destino__c`, `Pacote_de_Viagem__c`, `Atividade_Turistica__c`, `Pacote_Atividade__c` e `Reserva__c`) com relacionamentos *Master-Detail* e *Lookup*
* **Regras de Negócio & Integridade:** Campos de Fórmula, *Roll-Up Summary* (controle automático de vagas e reservas), *Validation Rules* e *Record Types* (`Perenne` e `Sazonal`) com layouts dedicados
* **Automação Declarativa:** *Screen Flow* (`Reserva_de_Pacote_Sazonal`) e *Scheduled-Triggered Flow* (`Envio_de_Alerta_de_Viagem_Agendado`) integrados a *Email Templates*
* **Ferramentas de Desenvolvimento:** Salesforce CLI (`sf`), Visual Studio Code (SFDX) e Git/GitHub
* **Roadmap (Próxima Fase — Desenvolvimento):** Classes Apex, Triggers, SOQL/DML e componentes Lightning Web Components (LWC)

## 📁 Estrutura do Projeto

```text
agencia-magnovgomes-viagens/
├── config/                         # Configurações de Scratch Orgs
├── docs/                           # Documentação e ativos visuais do projeto
├── force-app/main/default/         # Metadados completos da aplicação (SFDX)
│   ├── applications/               # Aplicativo Lightning (Agencia_Magno_Viagens)
│   ├── email/                      # Templates de comunicação e alertas de viagem
│   ├── flows/                      # Automações de tela e agendadas
│   ├── layouts/                    # Layouts de página por tipo de registro
│   ├── objects/                    # Objetos, campos, fórmulas, record types e regras
│   └── tabs/                       # Guias personalizadas de navegação
├── manifest/                       # Arquivo package.xml para deploy e retrieve
├── scripts/                        # Scripts Apex anônimos e consultas SOQL
└── sfdx-project.json               # Configuração raiz do projeto Salesforce DX
