# Gerenciador de Tarefas — SAP Fiori/UI5 e padrão MVC

App Fiori para gerenciar tarefas, com CRUD completo,
seguindo o Fiori Design System e o foco em Clean Core.

> **Nota honesta:** os dados são locais, no JSONModel.
> Este projeto não tem backend CAP/OData. A apresentação
> original, com prints, está em `docs/`.

## O que faz

- CRUD completo de tarefas
- Edição por Dialog
- Exclusão com confirmação (MessageBox)
- Filtros por status e prioridade
- Formatters
- Data binding

## Arquitetura MVC

- **Model:** JSONModel, com os dados locais
- **View:** XML View, com VBox/HBox e FlexBox
- **Controller:** JavaScript, com as ações de CRUD e filtros

## Estrutura

- `webapp/view/` — XML Views
- `webapp/controller/` — controllers JavaScript
- `webapp/manifest.json` — configuração do app
- `docs/` — PDF original, com prints e explicação

## Tecnologias

SAP Fiori, SAPUI5, JavaScript, JSONModel, XML View,
Fiori Design System, MVC
