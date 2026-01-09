# Controle de Ponto – Loja

Sistema de registro de horários de entrada e saída de funcionários voltado para lojas e pequenos negócios, com arquitetura moderna, separação clara de responsabilidades e suporte a aplicação mobile.

O projeto foi concebido com foco em organização, escalabilidade e aprendizado prático, utilizando tecnologias amplamente adotadas pelo mercado.

Visão Geral

O Controle de Ponto – Loja permite:

Autenticação de usuários (administrador e funcionário)

Registro de entrada e saída de funcionários

Visualização de jornadas de trabalho

Base sólida para relatórios e gestão de ponto

Integração entre API backend e aplicativo mobile

O sistema está dividido em backend e mobile, mantendo responsabilidades bem definidas.

Estrutura do Projeto
controlepontoloja/
│
├── backend/
│ ├── ControlePontoLoja.Domain
│ ├── ControlePontoLoja.Application
│ ├── ControlePontoLoja.Infrastructure
│ └── ControlePontoLoja.Api
│
├── mobile/
│ └── ControlePontoLoja.Mobile (MAUI)
│
└── README.md

# Backend

# Tecnologias Utilizadas

C# / .NET

ASP.NET Core Web API

Clean Architecture

Entity Framework Core

PostgreSQL

Postman (testes de endpoints)

Arquitetura (Clean Architecture)

Domain
Contém as entidades, enums e regras de negócio puras.

Application
Casos de uso, DTOs, serviços de aplicação e regras de orquestração.

Infrastructure
Acesso a dados, implementação de repositórios e integrações externas.

API
Camada de exposição via HTTP (controllers, middlewares e configuração).

Essa separação garante:

Baixo acoplamento

Alta testabilidade

Facilidade de manutenção e evolução

# Mobile

# Tecnologias Utilizadas

.NET MAUI

XAML

MVVM (Model–View–ViewModel)

Objetivo do App

Autenticação do usuário

Registro de ponto (entrada/saída)

Consumo da API backend

Base visual para evolução futura (relatórios, histórico, notificações)

O aplicativo é multiplataforma, com foco inicial em Android, podendo ser estendido para iOS.

Fluxo Básico do Sistema

Usuário realiza login no aplicativo

App consome a API para autenticação

Usuário registra entrada ou saída

Dados são persistidos no banco PostgreSQL

Administrador pode futuramente consultar relatórios e jornadas

Banco de Dados

PostgreSQL

Mapeamento via Entity Framework Core

Controle de versão do banco por migrations

Testes de API

Os endpoints do backend são testados utilizando Postman, garantindo:

Validação de regras de negócio

Testes independentes do front-end

Facilidade de depuração

# Como Executar o Projeto

# Backend

dotnet restore
dotnet build
dotnet run --project ControlePontoLoja.Api

A API ficará disponível conforme configurado no launchSettings.json.

# Mobile

Abrir o projeto MAUI no Visual Studio

Selecionar o emulador ou dispositivo físico

Executar o projeto

Objetivo do Projeto

Este projeto tem como finalidade:

Criar uma base realista de sistema de ponto

Aplicar boas práticas de arquitetura

Servir como projeto de estudo e portfólio

Facilitar evolução para funcionalidades mais avançadas

Status do Projeto

# 🟡 Em desenvolvimento

Funcionalidades estão sendo implementadas de forma incremental, com foco em qualidade e aprendizado.

# Autor

Cassio S. Nascimento
Desenvolvedor Full Stack
Stack principal: C# / .NET / MAUI / PostgreSQL
