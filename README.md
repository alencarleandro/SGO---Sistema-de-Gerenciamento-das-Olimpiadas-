# 🏅 SGO - Sistema de Gestão das Olimpíadas

<div align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow" alt="Status do Projeto">
  <img src="https://img.shields.io/badge/Disciplina-Projeto%20de%20Software-blue" alt="Disciplina">
  <img src="https://img.shields.io/badge/Curso-Engenharia%20de%20Software-green" alt="Curso">
  <img src="https://img.shields.io/badge/Professor-João%20Paulo%20Carneiro%20Aramuni-orange" alt="Professor">
</div>

## 📋 Sobre o Projeto

O **Sistema de Gestão das Olimpíadas (SGO)** é uma aplicação desenvolvida para coordenar os diferentes aspectos dos Jogos Olímpicos, permitindo o gerenciamento completo de competições, inscrições de atletas, alocação de locais e controle de resultados.

### 🎯 Objetivos do Sistema

- ✅ Cadastro e gerenciamento de competições
- 👥 Inscrição de atletas de diferentes países
- 🏟️ Alocação inteligente de locais para as provas
- 🏆 Controle e registro de resultados
- 📊 Geração de relatórios de medalhas por país

## 🏗️ Arquitetura do Sistema

O SGO foi projetado seguindo uma arquitetura de microserviços com os seguintes componentes principais:

- **🌐 Interface Web**: Frontend responsivo para interação dos usuários
- **🔌 API Gateway**: Ponto de entrada único para todas as requisições
- **⚡ Serviços Especializados**: Microserviços para competições, inscrições e relatórios
- **📨 Message Queue**: Sistema de filas (SQS) para comunicação assíncrona
- **🗄️ Banco de Dados**: Persistência de dados com múltiplas instâncias

## 📚 Histórias de Usuário

### US01 - Cadastro de Competições
**Como** um organizador das Olimpíadas  
**Eu quero** cadastrar competições com modalidade, data, horário e local  
**Para que** possa organizar o cronograma dos jogos

**Critérios de Aceitação:**
- Deve permitir cadastrar nome da modalidade
- Deve definir data e horário da competição
- Deve associar um local específico
- Deve manter lista de atletas inscritos

### US02 - Inscrição de Atletas
**Como** um atleta  
**Eu quero** me inscrever em competições específicas  
**Para que** possa participar dos jogos olímpicos

**Critérios de Aceitação:**
- Atleta deve pertencer a um país específico
- Pode participar de múltiplas competições
- Só pode representar um país por modalidade
- Deve ter dados pessoais completos

### US03 - Alocação de Locais
**Como** um organizador  
**Eu quero** alocar locais para competições  
**Para que** evite conflitos de horário e maximize o uso dos espaços

**Critérios de Aceitação:**
- Um local só pode abrigar uma competição por vez
- Deve verificar disponibilidade antes da alocação
- Deve considerar capacidade do local
- Deve evitar conflitos de horário

### US04 - Registro de Resultados
**Como** um juiz/árbitro  
**Eu quero** registrar os resultados das competições  
**Para que** seja possível determinar os vencedores e classificados

**Critérios de Aceitação:**
- Deve registrar posição do atleta (1º, 2º, 3º lugar)
- Deve registrar marca/tempo do atleta
- Deve determinar automaticamente o tipo de medalha
- Deve atualizar quadro de medalhas do país

### US05 - Relatórios de Medalhas
**Como** um organizador ou espectador  
**Eu quero** visualizar relatórios de medalhas por país  
**Para que** possa acompanhar o desempenho das nações

**Critérios de Aceitação:**
- Deve mostrar total de medalhas por país
- Deve separar por tipo (ouro, prata, bronze)
- Deve permitir ordenação por quantidade
- Deve ser atualizado em tempo real

## 📊 Diagramas UML

### 🎭 Diagrama de Classes
<img width="800px" height="600px" src="./Diagramas/DiagramaDeClasses.PNG" alt="Diagrama de Classes"/>

O diagrama de classes apresenta a estrutura principal do sistema com as entidades: **Competição**, **Atleta**, **Local**, **Resultado**, **País** e **Inscrição**, mostrando seus atributos, métodos e relacionamentos.

### 🧩 Diagrama de Componentes
<img width="800px" height="600px" src="./Diagramas/DiagramaDeComponentes.PNG" alt="Diagrama de Componentes"/>

Este diagrama ilustra a arquitetura de microserviços do sistema, mostrando como a interface web se comunica com a API REST, que utiliza filas SQS para distribuir tarefas entre os serviços especializados.

### 🚀 Diagrama de Implantação
<img width="800px" height="600px" src="./Diagramas/DiagramaDeImplantacao.PNG" alt="Diagrama de Implantação"/>

O diagrama de implantação mostra a arquitetura física do sistema, incluindo o dispositivo cliente, servidor de aplicação em nuvem com os microserviços, e o servidor de banco de dados.

### 📦 Diagrama de Pacotes
<img width="800px" height="600px" src="./Diagramas/DiagramaDePacotes.PNG" alt="Diagrama de Pacotes"/>

Este diagrama organiza o sistema em pacotes lógicos (controller, service, repository, model, DTO, mapper, exception, config), mostrando as dependências entre as camadas da aplicação.

## 🛠️ Tecnologias Utilizadas

### Backend
- ☕ **Java** - Linguagem principal
- 🍃 **Spring Boot** - Framework para microserviços
- 🗄️ **JPA/Hibernate** - Persistência de dados
- 📨 **Amazon SQS** - Sistema de mensageria
- 🔌 **REST API** - Comunicação entre serviços

### Frontend
- 🌐 **Web Interface** - Interface responsiva
- 📱 **HTML/CSS/JavaScript** - Tecnologias web

### Infraestrutura
- ☁️ **Cloud Computing** - Servidor de aplicação
- 🐳 **Docker** - Containerização
- 🗄️ **Database Server** - Servidor de banco de dados
- 🔒 **HTTPS** - Comunicação segura

## 📁 Estrutura do Projeto

```
SGO---Sistema-de-Gerenciamento-das-Olimpiadas/
├── 📄 README.md
├── 📁 Diagramas/
│   ├── 🎭 DiagramaDeClasses.PNG
│   ├── 🧩 DiagramaDeComponentes.PNG
│   ├── 🚀 DiagramaDeImplantacao.PNG
│   └── 📦 DiagramaDePacotes.PNG
└── 📁 modelagens/
    ├── diagrama-de-caso-de-uso.drawio
    ├── diagrama-de-classes.drawio
    ├── diagrama-de-pacotes.drawio
    ├── diagrama-de-componentes.drawio
    └── diagrama-de-implantação.drawio
```

<div align="center">
  <p>🏅 <strong>Sistema de Gestão das Olimpíadas</strong> 🏅</p>
  <p>Desenvolvido com ❤️ para a disciplina de Projeto de Software</p>
</div>
