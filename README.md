# Projeto Escola - Sistema de Gestão Acadêmica (PHP/MySQL)

Este é um sistema web básico de gestão escolar desenvolvido em PHP puro e MySQL, utilizando PDO para acesso ao banco de dados e Tailwind CSS para estilização (via CDN). O sistema oferece três perfis de usuário com funcionalidades específicas: Diretor, Professor e Aluno.

## Funcionalidades

O sistema é dividido em três módulos principais de usuário:

### 1. Diretor (Administração Completa)
* **Gestão de Usuários:** Criação, listagem e edição de contas (Aluno, Professor, Diretor).
* **Gestão de Turmas:** Criação de novas turmas (Nome, Disciplina, Ano).
* **Atribuição/Desvinculação de Professor:** Associa professores às turmas existentes.
* **Matrícula de Alunos:** Matrícula e desmatrícula de alunos em turmas.
* **Relatórios:** Visão consolidada do desempenho geral da escola (Média de Notas e Total de Faltas por Turma).

### 2. Professor
* **Gestão de Turmas:** Visualização das turmas atribuídas.
* **Lançamento de Notas:** Cadastro de notas para os alunos em suas turmas.
* **Chamada (Registro de Faltas):** Marcação de presença e lançamento de faltas por data de aula.

### 3. Aluno
* **Visualização de Desempenho:** Acesso às suas notas e ao total de faltas por disciplina.

## Pré-requisitos

Para rodar este projeto, você precisará de um ambiente de desenvolvimento local (servidor web e banco de dados).
* **Servidor Web:** Apache ou Nginx.
* **PHP:** Versão 7.4 ou superior.
* **Banco de Dados:** MySQL ou MariaDB.
* **Ferramenta de Banco de Dados:** phpMyAdmin, TablePlus ou DBeaver para gerenciar o banco.

**Recomendado:** Utilizar um pacote como XAMPP, WAMP ou MAMP.

## Instalação e Configuração

Siga os passos abaixo para configurar o projeto no seu ambiente local.

### 1. Configuração do Servidor Web

1.  Clone este repositório para a pasta `htdocs` (XAMPP/WAMP) ou a pasta raiz do seu servidor web.
    ```bash
    git clone [LINK DO SEU REPOSITÓRIO] projeto-escola
    ```
2.  Certifique-se de que a pasta `projeto-escola` esteja acessível pelo seu navegador (ex: `http://localhost/projeto-escola`).

### 2. Configuração do Banco de Dados (MySQL)

1.  Crie um novo banco de dados vazio (ex: `projeto_escola`).
2.  Execute o script `db/init.sql` no seu novo banco de dados. Este script cria as tabelas essenciais (`usuarios`, `turmas`, `notas`, `chamadas`, `turma_aluno`, etc.) e insere alguns dados iniciais de teste (incluindo a conta do Diretor).

### 3. Configuração da Conexão PHP

1.  Abra o arquivo `app/config/conexao.php`.
2.  Atualize as variáveis de conexão (host, nome do banco, usuário e senha) para corresponderem às suas credenciais do MySQL.

```php
// app/config/conexao.php (Exemplo de Configuração)
<?php
define('DB_SERVER', 'localhost');
define('DB_USERNAME', 'root'); // Seu usuário do MySQL
define('DB_PASSWORD', ''); // Sua senha do MySQL
define('DB_NAME', 'projeto_escola'); // O nome do banco de dados que você criou
// ...
