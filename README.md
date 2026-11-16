# 🚀 PrevSUS — Previsão de Demanda em UBS de Manaus

<div align="center">

![PrevSUS Banner](https://img.shields.io/badge/PrevSUS-Aten%C3%A7%C3%A3o%20Prim%C3%A1ria%20%C3%A0%20Sa%C3%BAde-0051C3?style=for-the-badge&logo=heart&logoColor=white)

**Sistema Inteligente de Previsão de Demanda em Unidades Básicas de Saúde de Manaus via Machine Learning**

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python Version](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-89.35%25%20Acur%C3%A1cia-EB6440?style=flat-square)](https://xgboost.readthedocs.io/)
[![A11y WCAG 2.1 AA](https://img.shields.io/badge/A11y-WCAG%202.1%20AA%20(98%2F100)-success?style=flat-square)](https://www.w3.org/WAI/standards-guidelines/wcag/)
[![ODS 3](https://img.shields.io/badge/ODS%203-Sa%C3%BAde%20e%20Bem--Estar-4C9F38?style=flat-square)](https://brasil.un.org/pt-br/sdgs/3)

[Repositório Oficial](https://github.com/IcaroMax/manaus-care-predict) · [Documentação de Contexto](contexto.md) · [Escopo da Pré-Banca](ESCOPO_PRE_BANCA.md) · [Reportar Bug](https://github.com/IcaroMax/manaus-care-predict/issues) · [Solicitar Feature](https://github.com/IcaroMax/manaus-care-predict/issues)

</div>

---

## 📋 Sobre o Projeto

Na Atenção Primária à Saúde (APS) de Manaus, usuários enfrentam sobrecargas frequentes de demanda e longas esperas presenciais nas Unidades Básicas de Saúde (UBS). As plataformas governamentais existentes (como o *Meu SUS Digital*) concentram-se no histórico clínico e vacinal do cidadão, enquanto sistemas hospitalares de capacidade (*NHS Demand and Capacity*, *Veradigm*) são voltados exclusivamente a gestores administrativos.

O **PrevSUS** foi concebido para transformar dados históricos de atendimento e sazonalidade em **informação preditiva acessível diretamente ao cidadão**. Utilizando modelos supervisionados de Aprendizado de Máquina (**XGBoost**) integrados a uma API REST assíncrona de alto desempenho (**FastAPI**) e a uma interface web inclusiva (**React + TypeScript + Tailwind CSS**), o sistema traduz estimativas complexas em níveis semafóricos intuitivos (**Baixa**, **Moderada** e **Alta** demanda), permitindo que o munícipe planeje previamente seu deslocamento.

> **Trabalho de Conclusão de Curso (TCC)**  
> Bacharelado em Sistemas de Informação — Centro Universitário Fametro (Manaus/AM)  
> Alinhado ao **Objetivo de Desenvolvimento Sustentável 3 da ONU** (Saúde e Bem-Estar).

---

## ✨ Principais Funcionalidades

* 🎯 **Previsão de Demanda Semafórica (RF02, RF03, RB03):** Estimativa probabilística classificada em três níveis visuais com codificação redundante (badge colorido, texto explícito e ícones semânticos para acessibilidade de usuários daltônicos).
* ⚡ **Validação Operacional e Horário de Manaus (RB02):** Diferenciação entre unidades de **horário padrão** (07h às 17h, segunda a sexta) e **horário ampliado** (até 21h em dias úteis e 08h às 12h aos sábados). Checagem em tempo real sob o fuso oficial `America/Manaus` (UTC-4).
* 🔒 **Privacidade & Geolocalização 100% no Cliente (RNF04 / LGPD):** Cálculo de proximidade física executado diretamente no navegador do cidadão através da **Fórmula de Haversine** (`src/lib/geo.ts`). Nenhuma coordenada é transmitida para a API ou gravada em banco de dados.
* 🛡️ **Trava Amostral e Transparência Metodológica (RB04, RB05):** Quando uma combinação `(ubs, dia, slot)` possui menos de 15 registros históricos, o sistema inibe palpites estatísticos frágeis (`INSUFFICIENT_DATA`) e exibe aviso permanente esclarecendo que se trata de estimativa preditiva, não de contagem de fila em tempo real.
* ♿ **Acessibilidade Universal (WCAG 2.1 AA / Score 98 no Lighthouse):** Relação de contraste rigorosa (> 4,5:1), alvos de toque móveis com no mínimo 44 × 44 pixels (WCAG 2.5.5), anéis de foco visíveis para navegação integral por teclado e regiões dinâmicas assistivas (`aria-live="polite"`).

---

## 🎬 Demonstração

### Screenshots da Aplicação

<div align="center">
  <img src="docs/screenshots/tela-principal.png" alt="Tela Principal - Busca e Apresentação" width="48%">
  <img src="docs/screenshots/tela-secundaria.png" alt="Catálogo de UBS - Filtros por Zona e Unidades" width="48%">
</div>

<br>

A interface do PrevSUS foi desenvolvida sob a filosofia *Mobile-First*, atendendo desde smartphones compactos até monitores desktop de alta resolução:

| Rota | Descrição | Destaques de UX / A11y |
| :--- | :--- | :--- |
| `/` | **Página Inicial (Tela Principal)** | Apresentação institucional, indicador do ODS 3, campo de busca com sugestões rápidas, geolocalização no cliente e atalho para o catálogo. |
| `/ubs` | **Catálogo de Unidades (Tela Secundária)** | Busca textual com debounce de 250ms, filtros por Zonas de Manaus (*Norte*, *Sul*, *Leste*, *Oeste*, *Centro-Sul*), status operacional e ordenação alfabética padrão (A–Z). |
| `/ubs/$id` | **Painel Preditivo Detalhado** | Dados cadastrais (CNES, endereço, horário), status de funcionamento em tempo real e seletores dinâmicos de dia/faixa horária acoplados ao motor de Machine Learning. |

---

## 🛠️ Tecnologias Utilizadas

### Frontend
* **Core:** React 19, TypeScript, Vite
* **Roteamento:** TanStack Router (File-based routing com geração de tipagem estática)
* **Estilização & UI:** Tailwind CSS v4, Radix UI Primitives, shadcn/ui
* **Ícones:** Lucide React
* **Acessibilidade:** Conformidade WCAG 2.1 Nível AA e 10 Heurísticas de Jakob Nielsen

### Backend
* **Linguagem & Runtime:** Python 3.11+
* **Framework REST:** FastAPI (Arquitetura assíncrona com `async`/`await` e ciclo de vida via `lifespan`)
* **ORM & Validação:** SQLAlchemy 2.0 (AsyncIO com driver `asyncpg`), Pydantic v2
* **Servidor ASGI:** Uvicorn
* **Testes:** Pytest, pytest-asyncio, httpx

### Machine Learning & Dados
* **Classificador:** XGBoost Classifier (Multiclasse: Baixa, Moderada, Alta com 89.35% de acurácia)
* **Engenharia de Dados:** Scikit-learn, Pandas, NumPy
* **Inferência:** Modelo serializado em JSON nativo mantido em memória RAM (latência < 15ms)
* **Banco de Dados:** PostgreSQL 15 (Modelagem relacional com dados semiestruturados em JSONB)

### Ferramentas & Infraestrutura
* **Containerização:** Docker e Docker Compose
* **Package Managers:** Bun e npm (Frontend) / pip (Backend)
* **Padronização de Código:** ESLint, Prettier, Ruff

---

## 🚀 Começando

### 📦 Pré-requisitos

Antes de iniciar, certifique-se de ter instalado em sua máquina:

* [Git](https://git-scm.com/)
* [Node.js](https://nodejs.org/) (versão 18 ou superior) ou [Bun](https://bun.sh/)
* [Python](https://www.python.org/) (versão 3.11 ou superior)
* [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/) (recomendado para banco e backend)

---

### 💻 Instalação

#### 1. Clonar o repositório

```bash
git clone https://github.com/IcaroMax/manaus-care-predict.git
cd manaus-care-predict
```

#### 2. Configurar e Executar o Backend

##### Opção A: Via Docker Compose (Recomendado)

Na pasta raiz do projeto:

```bash
cd backend
cp .env.example .env

# Inicia o PostgreSQL 15 e a API FastAPI
docker compose up --build -d

# Executa a carga inicial idempotente das UBS reais de Manaus
docker compose exec api python -m app.scripts.seed_data
```

##### Opção B: Execução Local (Sem Docker)

```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt

cp .env.example .env
# Configure sua DATABASE_URL no .env (ex: postgresql+asyncpg://prevsus:prevsus_password@localhost:5432/prevsus_db)

# Carga inicial do banco
python -m app.scripts.seed_data

# Iniciar servidor FastAPI
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

##### Pipeline Opcional de Machine Learning

Caso deseje regenerar a base estatística sintética de atendimentos e retreinar o classificador XGBoost:

```bash
# Dentro do ambiente do backend:
python -m app.scripts.generate_dataset
python -m app.scripts.train_model
```

A documentação interativa da API estará acessível em:
* Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
* ReDoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)

#### 3. Configurar e Executar o Frontend

Em um novo terminal, a partir da raiz do repositório:

```bash
# Instalar dependências (via Bun ou npm)
bun install
# ou
npm install

# Iniciar servidor de desenvolvimento Vite
bun dev
# ou
npm run dev
```

Acesse a aplicação no navegador em: **[http://localhost:5173](http://localhost:5173)** (ou na porta indicada pelo Vite).

---

## 📖 Como Usar

### Exemplos da API REST

#### 1. Health Check do Sistema
```bash
curl -X GET http://localhost:8000/health
```

**Resposta:**
```json
{
  "status": "healthy",
  "service": "prevsus-backend",
  "database": "connected"
}
```

#### 2. Consulta de Previsão de Demanda (XGBoost)
```bash
curl -X GET "http://localhost:8000/api/v1/ubs/ubs-dr-jose-rayol-dos-santos/predict?day=segunda&slot=08h-10h"
```

**Resposta de Sucesso (Demanda Estimada):**
```json
{
  "ubs_id": "ubs-dr-jose-rayol-dos-santos",
  "ubs_name": "UBS Dr. José Rayol dos Santos",
  "day": "segunda",
  "slot": "08h-10h",
  "status": "OPEN",
  "demand_level": "Alta",
  "confidence": 0.88,
  "sufficient_data": true,
  "reason": null
}
```

#### 3. Tratamento de Unidade Fora do Expediente (Regra RB02)
```bash
curl -X GET "http://localhost:8000/api/v1/ubs/ubs-dr-jose-rayol-dos-santos/predict?day=domingo&slot=08h-10h"
```

**Resposta:**
```json
{
  "ubs_id": "ubs-dr-jose-rayol-dos-santos",
  "ubs_name": "UBS Dr. José Rayol dos Santos",
  "day": "domingo",
  "slot": "08h-10h",
  "status": "CLOSED",
  "demand_level": null,
  "confidence": null,
  "sufficient_data": false,
  "reason": "Unidade fechada aos domingos."
}
```

---

## 🗂️ Estrutura de Pastas

```text
manaus-care-predict/
├── backend/                         # Módulo de backend REST e IA
│   ├── app/
│   │   ├── api/v1/endpoints/        # Rotas da API (health.py, ubs.py)
│   │   ├── core/                    # Configurações de ambiente e banco de dados
│   │   ├── ml/                      # Pipeline e inferência XGBoost
│   │   │   ├── artifacts/           # Modelos persistidos (.json), datasets e métricas
│   │   │   └── predictor.py         # Carregamento em memória e predição < 15ms
│   │   ├── models/                  # Modelos relacionais SQLAlchemy
│   │   ├── schemas/                 # Schemas Pydantic v2 (validação de entrada/saída)
│   │   ├── scripts/                 # Scripts de seed, geração de dataset e treino
│   │   └── services/                # Lógica de negócio e regras RB01 a RB05
│   ├── tests/                       # Suíte automatizada de testes Pytest
│   ├── Dockerfile                   # Build conteinerizado Python 3.11
│   ├── docker-compose.yml           # Orquestração da API e PostgreSQL
│   └── requirements.txt             # Dependências Python
├── src/                             # Aplicação Frontend React 19
│   ├── components/
│   │   ├── prevsus/                 # Componentes de negócio (DemandBadge, PredictivePanel, etc.)
│   │   └── ui/                      # Componentes primitivos shadcn/ui e Radix
│   ├── lib/                         # Cliente HTTP com fallback resiliente, geo e helpers
│   ├── routes/                      # Rotas da aplicação (TanStack Router)
│   └── styles.css                   # Configurações de estilização Tailwind CSS
├── public/                          # Recursos estáticos e favicons
├── contexto.md                      # Documento arquitetural e metodológico completo
├── ESCOPO_PRE_BANCA.md              # Documentação de escopo para apresentação acadêmica
├── CHANGELOG.md                     # Histórico evolutivo de versões
└── README.md                        # Documentação principal do projeto
```

---

## 🧪 Testes

### Testes do Backend (Pytest)
O backend possui suíte abrangente de 22 testes automatizados assíncronos cobrindo rotas, validações de expediente, persistência e predição:

```bash
cd backend
pytest
```

### Validação do Frontend
```bash
# Checagem estática de tipos TypeScript
npm run build

# Validação com linter
npm run lint
```

---

## 🤝 Contribuindo

Contribuições para o aprimoramento da saúde pública digital são bem-vindas:

1. Faça um **Fork** do projeto
2. Crie uma Branch para sua Feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas alterações seguindo o padrão Conventional Commits (`git commit -m 'feat: adiciona nova funcionalidade'`)
4. Envie a Branch para seu repositório remoto (`git push origin feature/MinhaFeature`)
5. Abra um **Pull Request** detalhando as modificações e justificativas técnicas

---

## 📄 Licença

Este projeto é distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para obter mais informações.

---

## 👨‍💻 Equipe e Orientação

### Discentes Pesquisadores
* **Icaro Maximus da Silva Souza** (Matrícula: 2388786)  
  *Desenvolvimento Fullstack & Engenharia de Machine Learning*  
  GitHub: [@IcaroMax](https://github.com/IcaroMax) · Email: [icaromaximus3421@gmail.com](mailto:icaromaximus3421@gmail.com)
* **Cauã Vitor Castro dos Santos** (Matrícula: 2374760)  
  *Pesquisa e Modelagem de Requisitos*

### Orientadora Acadêmica
* **Profa. Luana Magalhães Leal**  
  *Centro Universitário Fametro — Manaus/AM*

---

## 🙏 Agradecimentos

* **Secretaria Municipal de Saúde de Manaus (SEMSA):** Pelas informações e dados abertos referentes à rede de Atenção Primária à Saúde.
* **Centro Universitário Fametro:** Pelo suporte acadêmico e incentivo ao desenvolvimento de soluções voltadas à comunidade amazonense.
* **Lucide React & Equipe Radix UI:** Pela excelência dos componentes acessíveis de interface.
* **Organização das Nações Unidas (ONU):** Pelo direcionamento estratégico através dos Objetivos de Desenvolvimento Sustentável (ODS 3).

---

<div align="center">

⭐ Se este projeto contribuiu para o seu aprendizado ou pesquisa, considere deixar uma estrela no repositório!

**PrevSUS — Tecnologia e Inteligência Artificial a serviço da Saúde Pública de Manaus.**

</div>
