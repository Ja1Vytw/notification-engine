# Notification Engine

Motor de notificações e alertas em tempo real, orientado a eventos, para entregar mensagens multi-canal sem bloquear quem disparou o evento.

## Objetivo

Receber eventos de sistemas internos, consultar preferências e regras de canal, encaminhar para workers isolados e registrar o status de entrega para auditoria e reprocessamento.

## Stack prevista

- Backend: .NET 10 LTS
- Frontend: Angular 22
- Redis (deduplicação e rate limiting)
- PostgreSQL (preferências e histórico)
- AWS: SQS, SES, SNS, ElastiCache, RDS, CloudWatch

## Status

não iniciado

## Ordem de implementação

1. `distributed-rate-limiter`
2. `notification-engine` (este projeto)
3. `payment-saga-ledger`
4. `reconciliation-system`
