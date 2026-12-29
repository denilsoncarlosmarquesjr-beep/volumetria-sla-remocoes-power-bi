# Volumetria, SLA e Remoções em Regulação em Saúde — Power BI

Projeto de estudo que demonstra, com **dados 100% fictícios e propositalmente escrachados**, as análises que faço no meu dia a dia com dados em regulação em saúde: **volumetria de solicitações, acompanhamento de SLA e auditoria de indicadores de remoções**, usando Power BI e medidas DAX.

> ⚠️ Nenhum dado real é usado aqui. Os pacientes são personagens inventados — como **Robô Marques** e **Florzinha Nunes** — e os hospitais também — como **Hospital das Casas**, **Santa Rosa da Silva** e **UPA Nilvare**. Qualquer semelhança com pessoas ou instituições reais é mera coincidência (e bem improvável).

## As três análises

### 1. Volumetria
Quantas solicitações chegam, de que tipo e com qual status, ao longo do tempo. É a análise que mostra onde está o volume e como ele se move mês a mês.

### 2. SLA
Cada solicitação tem um prazo máximo de resposta. Aqui acompanho o percentual respondido dentro do prazo e o tempo médio de resposta, com recorte por tipo de solicitação.

### 3. Remoções
Recorte específico das solicitações de remoção: volume, tempo de resposta e percentual dentro do prazo — a auditoria desse indicador em separado.

## A base de dados

Arquivo: [`dados/solicitacoes_ficticias.csv`](dados/solicitacoes_ficticias.csv)

- 300 solicitações fictícias, de janeiro a março de 2026
- Colunas: `id_solicitacao`, `paciente_ficticio`, `hospital_origem`, `hospital_destino`, `data_abertura`, `data_conclusao`, `tipo_solicitacao`, `status`, `sla_horas`, `tempo_resposta_horas`, `dentro_sla`
- Tipos de solicitação: Internação, UTI, Cirurgia eletiva, Exame de alta complexidade e Remoção
- Status: Autorizado, Negado, Pendente e Cancelado
- Resultado da base de exemplo: **88,7% das solicitações dentro do SLA** (266 de 300)

## As medidas DAX

Arquivo: [`medidas/medidas_sla.dax`](medidas/medidas_sla.dax)

A ideia central é usar **medidas** (e não colunas calculadas) para o percentual dentro do SLA, porque a medida recalcula conforme os filtros do dashboard:

```dax
% Dentro do SLA =
DIVIDE ( [Dentro do SLA], [Total de Solicitações], 0 )
```

Assim, ao filtrar por tipo de solicitação ou por mês, o percentual se ajusta automaticamente — sem precisar criar uma coluna nova para cada recorte.

## Como reproduzir

1. Abra o Power BI Desktop e importe `dados/solicitacoes_ficticias.csv`
2. Crie as medidas do arquivo `medidas/medidas_sla.dax`
3. Monte os visuais: cartão com `% Dentro do SLA`, volumetria por mês, barras por `tipo_solicitacao` e segmentações por período, tipo e status

## Ferramentas

- Power BI Desktop
- DAX
- Excel (conferência da base)

## Autor

**Denilson Marques Jr.** — Ciência de Dados | Power BI e Excel Avançado

[LinkedIn](https://www.linkedin.com/in/denilson-marques-jr)
