# TransFlow

Sistema que recebe corridas de motoristas, processa cada uma por uma fila de mensagens e atualiza o saldo do motorista em tempo real. Projeto de avaliação da faculdade (Engenharia de Software, Universidade de Vassouras).

**Python · FastAPI · RabbitMQ · MongoDB · Redis · Docker**

## Como funciona

1. A **API em FastAPI** recebe a corrida, valida os dados com **Pydantic** e salva no **MongoDB**.
2. Em seguida publica um evento `corrida_finalizada` no **RabbitMQ**, sem travar a resposta (assíncrono).
3. Um **consumidor** lê a fila e soma o valor ao saldo do motorista no **Redis**, numa transação com `WATCH`/`MULTI`, para duas corridas ao mesmo tempo não sobrescreverem o saldo.
4. Tudo sobe junto com **Docker Compose**: API, MongoDB, Redis e RabbitMQ.

## Como rodar

```bash
cd banco_de_dados_p2-main
docker compose up -d
```

Documentação da API em `http://localhost:8000/docs` e painel do RabbitMQ em `http://localhost:15672`.

Variáveis do `.env` e exemplos de requisição no [README do projeto](banco_de_dados_p2-main/README.md).
