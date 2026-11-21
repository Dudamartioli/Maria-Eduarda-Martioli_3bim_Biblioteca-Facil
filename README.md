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

## 🚀 Como executar

<details>
<summary><strong>Mostrar instruções de execução</strong></summary>
<br>

**Pré-requisitos:** Node.js, npm e PostgreSQL instalados.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Dudamartioli/Maria-Eduarda-Martioli_3bim_Biblioteca-Facil.git
   ```

2. Abra a pasta **Backend** do projeto (localize a pasta que contém `server.js` e `package.json`).
3. Instale as dependências:

   ```bash
   npm install
   ```

4. Crie um banco PostgreSQL e execute o script SQL do projeto, se disponibilizado no repositório.
5. Configure o arquivo `.env` da pasta Backend com os dados de conexão exigidos pelo código. **Não publique senhas reais no GitHub.**
6. Inicie o servidor:

   ```bash
   node server.js
   ```

7. Na configuração utilizada durante o desenvolvimento, a API funcionava em `http://localhost:3001`. Abra o frontend conforme a organização de arquivos do repositório.

> Os nomes exatos das variáveis do `.env`, a localização do script SQL e o caminho da página inicial precisam ser confirmados na versão final do projeto.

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
