# DECISION — Como evoluir `pedidos_iceberg` se a TPCH crescer 100×

## Contexto
Atualmente a tabela `pedidos_iceberg` tem cerca de 100K de pedidos e atende bem às consultas no Athena. Mas avaliando um cenário hipotético onde tenha um crescimento de 100 vezes, ou seja: 100K para 10M. A tabela aumentaria exponencialmente o volume de dados lidos em cada consulta, aumentando o custo de processamento.

## O que eu mudaria primeiro
**Adicionaria particionamento por mês da coluna `data_pedido`**

- Solução simples muito utilizada e suportada nativamente pelo Iceberg.
- Redução de volume de dados escaneados, diminuindo tempo e custo de consulta
- A maior parte de análises de vendas possui filtro temporal, permitindo que o Athena leia apenas as partições necessárias.
- OPTIMIZE por partição onde o BIN_PACK passa a compactar arquivo dentro de cada partição  ao invés de sair reescrevendo tudo.


## Alternativas que descartei (nesta primeira iteração)

| Alternativa | Por que não utilizar nesse momento |
|---|---|
| Streaming em tempo real | O cenário atual é batch diário e isso iria adicionar custo e arquitetura desnecessário |
| Clusterização por cliente | Existem milhares de clientes e a distribuição pode ficar desequilibrada o que pode não ser muito eficiente |
| View Materializada | Não criaria uma view materializada porque o problema do crescimento está na tabela principal, além de ser custo de manutenção extra antes de resolver a raiz do problema |

## Como eu validaria a decisão

**Medir redução de scan:**
```sql
-- Baseline: medir bytes lidos sem particionamento
EXPLAIN ANALYZE
SELECT COUNT(DISTINCT(id_cliente))
FROM pedidos_iceberg
WHERE data_pedido BETWEEN DATE '2024-05-01' AND DATE '2024-05-31';
-- Resultado real: Input 100.003 rows (1,24MB), Filtered: 95,81%
-- Physical input: 305,99kB — full scan na tabela inteira
-- Output: 4190 rows (48.46kB)

-- Após particionamento por month(data_pedido):
-- Input: 4190 rows (44.31kB), Physical input: 10.85kB
-- Partitions scanned: 1 of 24 (pruning ativo)
```

**Projeção:**

Com base na quantidade de linha atual do dataset, se a TPCH crescer 100× o comparativo:

- Physical input atual: 10,85kB com 100× de dados: 10,85kB × 100 = 1,085MB por query

- Antes (sem particionamento): Physical input atual: 305,99kB com 100× de dados: 305,99kB × 100 = 30,6MB por query

    **Com 100× de dados, por query:**

    Sem particionamento: 30,6MB lidos.\
    Com particionamento:  1,085MB lidos.\
    Economia: ~96% — mesma proporção do dataset atual

## Pergunta para validar com o stakeholder

**Marina, as consultas sobre pedidos são principalmente ad-hoc (analistas explorando livremente) ou dashboards fixos com filtros previsíveis?**\
**Se forem dashboards, uma view materializada de receita por período pode complementar o particionamento e reduzir ainda mais o custo por acesso.**

Se for somente ad-hoc, particionamento é importante.\
Se dashboard, materializamos view agregada + particionamento (melhor custo)