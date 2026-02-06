# estudodirigido-007-analise-requisitos-patri-tech
Esse estudo dirigido está voltado para o projeto Patri-tech, aqui tem a estrutura e a formatação do projeto.
 📚 Estudo Dirigido 007 – Análise de Requisitos e Modelagem do Sistema PATRI-TECH

## 📌 Sobre o Projeto
Este repositório apresenta a análise de requisitos, modelagem conceitual e planejamento arquitetural do sistema **PATRI-TECH**, uma solução voltada ao controle patrimonial utilizando tecnologia RFID.

O estudo simula a etapa inicial do ciclo de desenvolvimento de software, envolvendo interpretação de briefing, levantamento de requisitos, modelagem de fluxos e definição de decisões técnicas para implementação backend.

---

## 🎯 Objetivos do Estudo

- Interpretar problemas reais de negócio
- Levantar requisitos funcionais e não funcionais
- Identificar atores do sistema
- Modelar fluxos e casos de uso
- Aplicar priorização MoSCoW
- Definir arquitetura inicial do sistema
- Justificar escolha tecnológica

---

## 🏛️ Contexto do Sistema

O **PATRI-TECH** é um sistema destinado ao controle e rastreamento de bens patrimoniais da Secretaria Municipal de Educação, permitindo:

- Cadastro de equipamentos
- Controle de movimentação patrimonial
- Monitoramento de localização de bens
- Registro de manutenção
- Gestão de usuários e permissões
- Geração de relatórios gerenciais
- Integração com tecnologia RFID

---

## 👥 Atores do Sistema

### 👨‍💼 Administrador
Responsável pelo gerenciamento completo do sistema.

- Cadastro de usuários
- Cadastro de equipamentos
- Gerenciamento de inventário
- Geração de relatórios
- Controle de permissões

---

### 👩‍🏫 Servidor / Professor
Responsável pela utilização dos equipamentos.

- Solicitação de equipamentos
- Retirada e devolução de bens
- Consulta de histórico de utilização

---

### 🔧 Técnico de Manutenção
Responsável pela conservação dos equipamentos.

- Registro de manutenção
- Atualização de status
- Relatórios técnicos

---

### 📡 Sistema RFID
Responsável pela leitura automática das etiquetas e registro das movimentações.

---

## 📊 Requisitos do Sistema

### ✔ Requisitos Funcionais

- Cadastro de usuários
- Cadastro de equipamentos
- Registro de movimentações
- Controle de manutenção
- Consulta de equipamentos
- Autenticação de usuários
- Geração de relatórios
- Integração com RFID

---

### ⚙ Requisitos Não Funcionais

- Segurança e controle de acesso
- Desempenho nas consultas
- Escalabilidade do sistema
- Usabilidade da interface
- Alta disponibilidade

---

## 🔥 Priorização MoSCoW

### Must Have
- Cadastro de equipamentos
- Controle de movimentações
- Autenticação de usuários
- Leitura RFID

### Should Have
- Relatórios detalhados
- Histórico completo
- Controle de manutenção

### Could Have
- Dashboard gerencial
- Notificações automáticas

### Won’t Have
- Aplicativo mobile
- Integração com sistemas externos

---

## 🧩 Modelagem do Sistema

Foram desenvolvidos:

- Casos de uso
- Fluxos de autenticação
- Fluxos de movimentação patrimonial
- Fluxos de manutenção
- Estrutura arquitetural em camadas

---

## 🏗️ Arquitetura Proposta

O sistema foi estruturado utilizando arquitetura em camadas:

- Camada de Apresentação
- Camada de Aplicação
- Camada de Persistência
- Camada de Integração RFID

---

## ⚙️ Escolha Tecnológica

O framework **Django** foi selecionado para desenvolvimento backend devido:

- Estrutura robusta e completa
- Sistema de autenticação integrado
- Facilidade de integração com banco de dados
- Alta produtividade no desenvolvimento
- Forte comunidade e documentação

---

## 📂 Estrutura do Repositório

docs/
diagramas/
README.md


---

## 📊 Diagramas Desenvolvidos

- Casos de Uso
- Fluxo de Autenticação
- Fluxo de Movimentação de Equipamentos
- Fluxo de Manutenção
- Arquitetura do Sistema

---

## 🧠 Aprendizados Obtidos

- Levantamento e análise de requisitos
- Modelagem de sistemas
- Planejamento arquitetural
- Priorização de funcionalidades
- Tomada de decisão tecnológica
- Documentação técnica de software

---

## 🚀 Possíveis Evoluções do Projeto

Este estudo pode servir como base para:

- Desenvolvimento de API backend com Django
- Sistema completo de controle patrimonial
- Integração com dispositivos RFID reais
- Desenvolvimento de interface web
- Implementação de dashboards gerenciais

---

## 👤 Autor

**Charles Alves**  
Desenvolvedor Backend | Python & Django  

🔗 LinkedIn:  
https://www.linkedin.com/in/charles-alves-dev
