# Docker: microsserviços na prática

Projeto do desafio da DIO "Docker: Utilização Prática no Cenário de Microsserviços".
Baseado no repositório [toshiro-shibakita](https://github.com/denilsonbonatti/toshiro-shibakita), de Denilson Bonatti.

## Como funciona

```
Navegador -> NGINX (porta 4500) -> 3 cópias da aplicação PHP -> MySQL
```

1. O NGINX recebe o acesso e escolhe uma das 3 cópias da aplicação.
2. A cópia escolhida grava um registro no MySQL com o nome do seu container.
3. A página mostra quem respondeu e quantos registros cada container gravou.

## Como rodar

Pré-requisito: Docker Desktop (ou Docker Engine com Compose).

1. Copie `.env.example` para `.env` e troque as senhas.
2. Execute `docker compose up -d --build`
3. Abra http://localhost:4500 e atualize a página algumas vezes.

Para parar: `docker compose down`
Para parar e apagar os dados: `docker compose down -v`

## O que mudou em relação ao original

| Original | Este projeto |
|---|---|
| Senha e IP do banco escritos no código | Variáveis de ambiente no arquivo `.env`, fora do Git |
| IPs fixos dos servidores no NGINX | Nome do serviço, resolvido pelo Docker |
| Containers criados um a um | Tudo sobe com um comando, via Docker Compose |
| Aplicação acessa o banco como `root` | Usuário próprio para a aplicação |
| Valores colocados direto no SQL | Prepared statements, que evitam SQL Injection |
| Servidores na AWS com Docker Swarm | Roda em um computador só, com 3 réplicas |
