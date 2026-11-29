# Sistema de Gestão Financeira Pessoal CLI

Sistema de controle financeiro pessoal desenvolvido em Python, executado pelo terminal.

## O que o sistema faz?

O usuário pode cadastrar e gerenciar suas transações financeiras, tanto receitas quanto despesas, informando dados como:

- ID
- Valor
- Categoria
- Data

As informações são organizadas e armazenadas para que possam ser consultadas posteriormente.

## Por que ele existe?

O sistema foi criado com o objetivo de ajudar o usuário a acompanhar com clareza suas receitas e despesas ao longo do tempo, facilitando o controle financeiro pessoal.

Além disso, permite gerar e exportar relatórios financeiros em PDF, que são salvos na pasta de downloads do dispositivo.

## Funcionalidades

- Cadastro e gerenciamento de receitas e despesas.
- Validação dos dados informados.
- Armazenamento de transações em arquivos JSON.
- Geração e exportação de relatórios financeiros em PDF.

## Como executar?

Certifique-se de ter o Python instalado e execute os seguintes comandos na pasta principal do projeto:

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute o programa:

```bash
python -m src.__main__
```

## Estrutura do projeto

```text
src/
├── services/
│   ├── gerenciador_transacoes.py
│   ├── relatorio.py
│   └── transacoes.py
├── ui/
│   └── terminal.py
└── utils/
    ├── entradas.py
    └── validacoes.py
```

## Lista de tarefas

- [x] Cadastro e gerenciamento de receitas e despesas.
- [x] Validação de dados.
- [x] Criação e gerenciamento de dados em JSON.
- [x] Geração e exportação de relatórios em PDF.
- [ ] Refatoração e otimização do código.
- [ ] Melhorias na interface do usuário (HUD).
