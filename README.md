# backend_aula09_eventos_climaticos_desafio

## Tecnologias
- VS Code
- Mysql
- Node.js
- Express

## Passo a passo para testar o projeto
### 1. Pré-requisitos
Certifique-se de ter instalado em sua máquina:
* Node.js
* XAMPP
* Insomnia

### 2. Configurar o Banco de Dados
1. Inicie o módulo MySQL no painel do XAMPP.
2. Acesse o phpMyAdmin (`http://localhost/phpmyadmin`).
3. Abra o arquivo `docs/script.sql` deste repositório, copie o conteúdo e execute na aba SQL para criar o banco `gestao_residuos` e popular as tabelas iniciais.

### 3. Instalar Dependências e Rodar o Servidor
1. Clone este repositório ou baixe os arquivos:
   ```bash
   git clone https://github.com
   ```
2. Acesse a pasta do projeto pelo terminal e instale os pacotes:
   ```bash
   npm install
   ```
3. Verifique as credenciais do banco no arquivo `src/config/db.js` (`host`, `user`, `password` e `database`).
4. Inicie o servidor:
   ```bash
   node server.js
   ```
5. Acesse a interface web no navegador em `http://localhost:3000`.

# Descrição 

![mer_der_conceitual](./docs/mer_der_conceitual.png)
![uml_dc.png](./docs/uml_dc.png)

## Testes eventos
- Listar evento
![eventos-listar](./eventos-listar.png)

- Cadastrar evento
![eventos-cadastrar](./eventos-cadastrar.png)

- Alterar evento
![eventos-alterar](./eventos-alterar.png)

- Excluir evento 
![eventos-excluir](./eventos-excluir.png)

## Testes usuários
- Listar usuários
![usuario-listar](./usuario-listar.png)

- Cadastrar usuários
![usuarios-cadastrar](./usuario-cadastrar.png)

- Alterar usuário
![usuario-alterar](./usuario-alterar.png)

- Excluir usuário
![usuario-excluir](./usuario-excluir.png)

