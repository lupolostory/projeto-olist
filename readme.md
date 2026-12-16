# Projeto Olist — Ciência de Dados na prática

## Objetivo
Responder perguntas de negócio sobre e-commerce usando Python, SQL, Power BI e ML.

## Estrutura
- data/raw — dados originais (nunca editar)
- data/processed — dados limpos (parquet)
- notebooks — análises numeradas por módulo
- sql — queries .sql
- dashboards — arquivos .pbix
- src — funções reutilizáveis

## Decisões e aprendizados
- Somente pedidos "deliverd" - Pedidos pedidos cancelados/em trânsito não representam receita realizada.