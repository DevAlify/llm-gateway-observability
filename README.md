# llm-gateway-observability — Gateway de LLM com observabilidade e orçamento

Proxy que roteia por modelo, faz cache semântico, impõe orçamento de tokens por cliente
e registra tudo com OpenTelemetry — com evals no CI barrando deploy em queda.

## Problema
Sem controle de custo e tracing, LLM em produção vira conta surpresa e caixa-preta.
Falta no portfólio: prova de que dá para operar modelo com orçamento, fallback e observabilidade.

## Arquitetura
- Proxy: roteamento por modelo + fallback
- Orçamento: tokens por tenant, bloqueio ao estourar o limite
- Cache semântico (Redis): evita pagar duas vezes pela mesma pergunta
- Tracing (OpenTelemetry): token, custo e latência por tenant
- CI: eval roda a cada PR; deploy é barrado se a eval cair

## Stack
TypeScript, Node.js, Postgres, Redis.

## Como rodar
```bash
docker compose up
```

## Prova no README (a preencher com prints)
- Dashboard: token, custo e latência por tenant
- Teste de CI que barra deploy com eval em queda

## Milestone 1
- [ ] Proxy roteia 2 modelos
- [ ] Orçamento por tenant bloqueia acima do limite
- [ ] Um request aparece no tracing com tokens, custo e latência
