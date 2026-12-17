<div align="center">

![Banner Biblioteca Fácil](https://capsule-render.vercel.app/api?type=waving&color=0:2E6470,50:539E9C,100:A9D8CC&height=210&section=header&text=Biblioteca%20F%C3%A1cil&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Desenvolvimento%20Web%201%20%E2%80%A2%203%C2%BA%20Bimestre&descAlignY=59&descSize=18)

### 📚 Sistema de Biblioteca — Projeto Acadêmico

![HTML5](https://img.shields.io/badge/HTML5-2E6470?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-539E9C?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-2E6470?style=for-the-badge&logo=javascript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-539E9C?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-2E6470?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-539E9C?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

## ✨ Sobre o projeto

O **Biblioteca Fácil** foi desenvolvido no **3º bimestre da disciplina Desenvolvimento Web 1**, no curso Técnico em Informática da **UTFPR**.

O projeto explora a construção de uma aplicação web conectada a um banco de dados relacional, integrando uma interface em HTML, CSS e JavaScript a um servidor em Node.js e Express e ao PostgreSQL.

Mais do que trabalhar a aparência de um sistema de biblioteca, a atividade permitiu praticar **operações CRUD, requisições HTTP, rotas de API e relacionamentos entre tabelas**.

## 🧩 Funcionalidades e conceitos trabalhados

- **CRUD de pessoas:** inclusão, consulta, alteração e exclusão de registros.
- **Cadastro de funcionários e clientes:** associação de informações específicas a uma pessoa.
- **Dados de biblioteca:** modelagem de livros, autores, editoras e cargos no banco de dados.
- **Integração frontend e backend:** requisições com `fetch()` e troca de dados em JSON.
- **Imagens de livros:** código de upload e processamento de imagens associado ao cadastro de livros.

> **Nota:** esta descrição reúne recursos identificados no desenvolvimento do projeto. A disponibilidade de cada tela e operação na versão publicada deve ser conferida no código final.

<details>
<summary><strong>📖 O que é CRUD?</strong></summary>
<br>

CRUD é a sigla para as quatro operações básicas de gerenciamento de registros:

| Operação | Significado | Exemplo |
|---|---|---|
| **Create** | Criar | Cadastrar uma pessoa |
| **Read** | Ler | Consultar um cadastro |
| **Update** | Atualizar | Alterar informações |
| **Delete** | Excluir | Remover um registro |

</details>

## 🗄️ Banco de dados

O projeto utiliza **PostgreSQL**, com entidades trabalhadas durante a disciplina:

| Entidade | Finalidade |
|---|---|
| Pessoa | Informações gerais de pessoas cadastradas |
| Cliente | Informações específicas de clientes |
| Funcionário | Dados profissionais associados a pessoas |
| Cargo | Identificação dos cargos dos funcionários |
| Livro | Informações sobre obras do acervo |
| Autor | Autoria dos livros |
| Editora | Editoras relacionadas às obras |

A modelagem inclui relacionamentos entre **pessoas e clientes/funcionários** e entre **livros, autores e editoras**.

## 🔄 Como funciona a integração

```text
Navegador (HTML + CSS + JavaScript)
                 │
                 │ fetch() / HTTP
                 ▼
       API (Node.js + Express)
                 │
                 │ Consultas SQL (pg)
                 ▼
           PostgreSQL
                 │
                 ▼
         Resposta em JSON
                 │
                 ▼
       Atualização da interface
```

## 🚀 Como executar o projeto

<details>
<summary><b>Clique para visualizar as instruções de instalação e execução</b></summary>

<br>

### 1. Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- Node.js
- npm
- PostgreSQL
- pgAdmin 4
- Git

### 2. Clonar o repositório

```bash
git clone https://github.com/Dudamartioli/Maria-Eduarda-Martioli_3bim_Biblioteca-Facil.git
```

Acesse a pasta do projeto:

```bash
cd Maria-Eduarda-Martioli_3bim_Biblioteca-Facil
```

### 3. Instalar as dependências

Na raiz do repositório, execute:

```bash
npm install
```

### 4. Configurar o banco de dados

1. Abra o pgAdmin 4.
2. Crie um banco de dados chamado `biblioteca`.
3. Selecione o banco criado e abra o Query Tool.
4. Abra o arquivo SQL localizado em:

   `Biblioteca fácil/BancoDeDados.sql`

5. Execute o script para criar as tabelas, os relacionamentos
   e os registros iniciais do sistema.

> Atenção: o script recria as tabelas. Utilize um banco de
> dados novo para evitar a perda de registros existentes.

### 5. Configurar as variáveis de ambiente

Crie um arquivo chamado `.env` dentro da pasta `Backend`,
no seguinte caminho:

```text
Biblioteca fácil/
└── Backend/
    ├── .env
    ├── database.js
    └── server.js
```

Adicione o seguinte conteúdo ao arquivo:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=biblioteca
DB_USER=postgres
DB_PASSWORD=sua_senha_do_postgresql
PORT=3001
```

Substitua `sua_senha_do_postgresql` pela senha configurada
em sua instalação do PostgreSQL.

Caso utilize outro nome de banco de dados, usuário ou porta,
ajuste os respectivos valores.

> Por segurança, o arquivo `.env` não deve ser enviado ao GitHub.

</details>

### 6. Iniciar o servidor

No terminal, acesse a pasta do backend:

```bash
cd "Biblioteca fácil/Backend"
```

Execute:

```bash
node server.js
```

Se todas as configurações estiverem corretas, o terminal
informará que o servidor foi iniciado e que a conexão
com o banco de dados foi realizada com sucesso.

### 7. Acessar o sistema

Com o servidor em execução, abra o navegador e acesse:

[http://localhost:3001](http://localhost:3001)

Não é necessário utilizar a extensão Live Server.
O próprio servidor Express disponibiliza a interface
e as rotas da API.

</details>

## 🌱 Aprendizados

Este projeto representou uma etapa importante da minha evolução em **Desenvolvimento Web 1**, aprofundando a prática de:

- Organização de código entre interface, rotas e lógica de servidor;
- Comunicação entre frontend e backend;
- Manipulação de dados em um banco relacional;
- Implementação de operações de cadastro e consulta;
- Desenvolvimento e depuração de uma aplicação web com múltiplas entidades.

## 👩‍💻 Autoria

**Maria Eduarda Brito Lucheti Martioli**  
Técnico em Informática — UTFPR  
Desenvolvimento Web 1 • 3º bimestre • 2026

<div align="center">

[![Ver repositório](https://img.shields.io/badge/Ver%20reposit%C3%B3rio-2E6470?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dudamartioli/Maria-Eduarda-Martioli_3bim_Biblioteca-Facil)

![Rodapé](https://capsule-render.vercel.app/api?type=waving&color=0:A9D8CC,50:539E9C,100:2E6470&height=105&section=footer)

</div>
