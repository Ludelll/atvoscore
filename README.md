# AtvosCore

Sistema web para a Atvos, empresa de bioenergia, cadastrar parceiros e fornecedores agrícolas e guardar o histórico de conversas com cada um. Projeto do Inteli feito com a Atvos em 2026.

![Tela de login do AtvosCore](assets/atvos.jpg)

[Vídeo da demo no YouTube](https://youtu.be/hVVM8P4mts8) · [Mais no meu portfólio](https://lucas-delmirio-cyber.vercel.app/)

## O problema

Os dados de parceiros e fornecedores ficavam espalhados entre sistemas, planilhas e documentos. Era difícil saber qual versão de um cadastro estava certa, quem tinha mudado o quê e o que já tinha sido conversado com cada parceiro.

## O que o sistema faz

- Cadastro, busca, edição e desativação de parceiros, fornecedores, empresas e propriedades
- Histórico de interações com cada parceiro
- Importação e exportação de dados
- Login com permissões por perfil de usuário e registro de auditoria
- Notificações por e-mail

## Stack

TypeScript, Node.js, Express 5, EJS, PostgreSQL no Supabase, Jest, Supertest e ESLint. O código é dividido em camadas: rotas, controllers, services e repositories.

## O que eu fiz

Trabalhei no back-end em TypeScript, nos testes e em parte do front, e levantei as regras de negócio junto com o cliente. Em detalhe:

- Escrevi os testes unitários de todos os services com Jest: autenticação, usuários, parceiros, fornecedores, empresas, propriedades, interações, importação, exportação, histórico, auditoria e e-mail. Cada caso de teste indica a regra de negócio que cobre.
- Refatorei o código dos testes para baixar a complexidade e corrigi a configuração do ESLint.
- Reorganizei as pastas do `src` e consertei os caminhos que quebraram com a mudança.
- Escrevi a documentação da entrega final (README e WAD).

## Onde está o código

O projeto foi feito com uma empresa parceira, então o código fica num repositório privado no GitLab do Inteli. Aqui fica só a descrição, e o vídeo mostra o sistema funcionando.

Para quem tem acesso, o projeto roda com Node.js e um banco PostgreSQL (o grupo usou o Supabase):

```bash
cd src
npm install
cp ../.env.example .env   # preencher DATABASE_URL, PORT e SESSION_SECRET
npm run migrate
npm run dev               # http://localhost:3000
npm test
```

## Equipe

Grupo 05 (Blackout): Bruno Calenda Abreu, Fabianne Jesus Silva Leite, Laura Fontoura Tosar, Luca do Val Scolfaro, Lucas Delmirio da Silva, Luiza Chaccur de Cresci, Nicolas Brosse Dely e Vinícius da Silva Alves. Orientação do professor Fábio Cassio Souza.
