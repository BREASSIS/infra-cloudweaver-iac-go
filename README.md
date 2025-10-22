# ☁️ CloudWeaver

[![Build Status](https://img.shields.io/github/actions/workflow/status/<usuario>/infra-cloudweaver-iac-go/build.yml?branch=main)](https://github.com/<usuario>/infra-cloudweaver-iac-go/actions)
[![Coverage](https://img.shields.io/codecov/c/github/<usuario>/infra-cloudweaver-iac-go)](https://codecov.io/gh/<usuario>/infra-cloudweaver-iac-go)
[![License](https://img.shields.io/github/license/<usuario>/infra-cloudweaver-iac-go)](LICENSE)
[![Go](https://img.shields.io/badge/Go-1.21-blue)](https://golang.org/)

---

## 🚀 Overview

**CloudWeaver** é um **orquestrador de infraestrutura multi-cloud** implementado em **Go**, projetado para:

- **Provisionar e gerenciar recursos** em AWS, Azure e GCP de forma programática  
- **Automatizar pipelines de CI/CD** para ambientes de cloud  
- **Gerenciar infraestrutura como código (IaC)** utilizando módulos reutilizáveis  
- **Garantir consistência, versionamento e observabilidade** na infraestrutura

Este projeto serve como **fundamento para ecossistemas cloud-native**, integrando segurança, automação e boas práticas DevOps.

---

## 🏗 Architecture

```mermaid
graph TD
    CLI[CLI / API] -->|Executes| Core[Core Engine]
    Core -->|Calls| Providers[Cloud Providers]
    Providers --> AWS[AWS]
    Providers --> Azure[Azure]
    Providers --> GCP[GCP]
    Core -->|Maintains| State[Infrastructure State DB]
