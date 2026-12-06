# Sistema de Registro e Acompanhamento de Chamados de TI

MVP acadêmico desenvolvido com **Python e Flask** para registrar, organizar e acompanhar solicitações de suporte técnico.

O sistema permite cadastrar chamados, consultar solicitações e atualizar informações como prioridade e status, demonstrando a aplicação prática de conceitos de desenvolvimento web e organização de dados.

## Objetivo do projeto

Desenvolver uma aplicação web que facilite o controle de solicitações de suporte de TI, centralizando o registro dos chamados e permitindo acompanhar seu andamento.

## Funcionalidades

- Cadastro de chamados com título, descrição e prioridade de 1 a 5.
- Registro automático da data de criação.
- Definição automática do status inicial como **Aberto**.
- Listagem dos chamados cadastrados.
- Pesquisa e filtragem de chamados.
- Edição da prioridade e do status.
- Armazenamento dos dados utilizando SQLite.
- Interface web responsiva.

## Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
|---|---|
| Python | Linguagem principal |
| Flask | Desenvolvimento da aplicação web |
| SQLite | Armazenamento dos dados |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização da interface |
| Git e GitHub | Versionamento e hospedagem do código |

## Requisitos

- Python 3.11 ou superior.
- Git (opcional, para clonar e versionar o projeto).

## Como executar localmente

### 1. Clonar o repositório

```bash
git clone https://github.com/danielpintorocha10-code/sistema-chamados-ti.git
cd sistema-chamados-ti
```

### 2. Criar um ambiente virtual

No Windows, execute:

```powershell
python -m venv .venv
```

### 3. Ativar o ambiente virtual

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Instalar as dependências

```powershell
python -m pip install -r requirements.txt
```

### 5. Executar a aplicação

```powershell
python app.py
```

### 6. Acessar o sistema

Abra o navegador e acesse:

http://127.0.0.1:5000

O banco de dados SQLite é criado localmente pela aplicação quando necessário. O arquivo do banco não é enviado ao repositório, conforme configuração do `.gitignore`.

## Estrutura do projeto

```text
sistema-chamados-ti/
├── .github/
│   └── workflows/
├── static/
├── templates/
├── tests/
├── .gitignore
├── README.md
├── app.py
└── requirements.txt
```

## Contexto acadêmico

Este projeto foi desenvolvido como um MVP acadêmico, com o objetivo de aplicar conhecimentos de programação em Python, desenvolvimento web, manipulação de banco de dados e controle de versão.

A proposta é representar um cenário de suporte técnico no qual as solicitações precisam ser registradas, organizadas e acompanhadas.

## Repositório

[GitHub - Sistema de Registro e Acompanhamento de Chamados de TI](https://github.com/danielpintorocha10-code/sistema-chamados-ti)
