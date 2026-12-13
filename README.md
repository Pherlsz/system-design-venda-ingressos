# System Design: Venda de Ingressos em Alta Concorrência

Proposta de arquitetura para sustentar a venda de ingressos de um megaevento (estilo Rock in Rio), lidando com picos extremos de acessos simultâneos, justiça na ordem de compra e consistência forte de estoque.

![Diagrama de Arquitetura](./system_design.png)

## Requisitos Críticos Atendidos

* **Escalabilidade para picos extremos:** Uso de CDN e WAF na borda para absorver tráfego estático e mitigar bots antes de atingir a aplicação principal, somado ao processamento assíncrono via fila de mensagens para proteger o banco de dados.
* **Justiça para conexões mais lentas (FIFO):** Implementação de uma **Virtual Waiting Room (Fila Virtual)** que emite um *ticket* assinado por ordem de chegada. O cliente aguarda a sua vez via *polling* leve, evitando que usuários com internet mais rápida passem à frente disputando requisições pesadas no checkout.
* **Zero venda sem estoque disponível (*Overselling*):** Controle de saldo em memória com **Redis** utilizando operações atômicas e reserva temporária com **TTL (ex.: 10 minutos)**. A vaga fica travada exclusivamente para o comprador durante o pagamento; caso o tempo expire ou o pagamento falhe, a cota retorna automaticamente ao estoque.
* **Consistência transacional:** Após a aprovação no gateway de pagamento (com *Idempotency Key* para evitar cobranças duplicadas), um *worker* persiste a venda confirmada e a emissão do ingresso num banco relacional **PostgreSQL (ACID)**.

## Arquivos

* `system_design.png`: Diagrama exportado da arquitetura.
* `system_design.mmd`: Código-fonte do diagrama em Mermaid.
