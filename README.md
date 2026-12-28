# Meu Kit de IA

Repositório criado para o Desafio de Projeto da DIO (**Meu Kit de IA**), reunindo atalhos reutilizáveis, checklist de conferência, skill de revisão financeira e o registro completo de uma tarefa real delegada à IA com supervisão humana.

**Copie → adapte → teste → confira → melhore**

## O Que Tem no Kit

| Pasta | Conteúdo |
| :--- | :--- |
| `01-prompts` | Pedidos prontos para adaptar ao dia a dia |
| `02-templates` | Estruturas de bom pedido, pesquisa/decisão e delegação |
| `03-checklists` | Checklist **Pare, Confira, Use** adaptado para revisão financeira |
| `04-skills` | Skill reutilizável de **Revisão Financeira Semanal** |
| `05-delegacao-e-automacao` | Gatilhos de agendamento semanal, alertas por condição e checkpoints |

## Frameworks Aplicados

- **Bom pedido:** contexto + instrução + objetivo + formato.
- **Segurança:** pare → confira → use (validação de contas, datas e privacidade).
- **Atalhos reutilizáveis:** instruções fixas separadas dos dados que mudam a cada semana.
- **Delegação:** objetivo + contexto + recursos + limites + critério de sucesso.
- **Supervisão:** definir → delegar → acompanhar → validar (nada é alterado ou enviado sem aprovação).

## Minha Entrega

### Minha Tarefa Real

Escolhi a **revisão semanal do meu controle financeiro híbrido** (fluxo diário + vencimento de faturas de cartão). É uma rotina que se repete toda semana, consome tempo quando conferida manualmente e traz risco de esquecer uma fatura ou não perceber o desvio acumulado nos gastos diários. Com IA supervisionada, consigo comparar previsto vs. real rapidamente e decidir ajustes antes que o saldo fique negativo.

Para este repositório público, todos os valores, datas, nomes de cartões e contas são **100% fictícios/anonimizados**. Os testes foram executados exclusivamente em uma cópia de segurança da planilha, mantendo a original intacta.

### Meus Atalhos

Adaptei dois modelos do kit (**Bom pedido** e **Checklist de revisão**) para a minha rotina financeira semanal.

- **O que fica fixo:** estrutura de comparação, separação entre fatos encontrados e sugestões da IA, regras de privacidade e proibição de alterar a planilha original sem aprovação.
- **O que muda a cada uso:** período analisado, saldo inicial, valores de entradas/saídas, gasto variável real e vencimentos das faturas.

#### Atalho 1 — Resumo Semanal Previsto vs. Real

```text
Você é meu assistente de revisão financeira semanal.
Use APENAS os dados anonimizados abaixo (não invente números).

Compare Previsto vs. Real no período [DATA_INICIO] a [DATA_FIM]:
- Saldo inicial: [VALOR]
- Entradas previstas/reais: [VALOR]
- Saídas fixas: [VALOR]
- Gasto diário previsto vs. real: [PREVISTO] vs. [REAL]
- Faturas com vencimento no período: [CARTAO_E_VALOR]

Formato de saída:
1. Tabela compacta (Previsto | Real | Diferença).
2. Seção "Fatos encontrados" (apenas o que está nos números).
3. Seção "Sugestões da IA" (ações possíveis para evitar saldo negativo).
Limite: não execute nenhuma ação externa e não altere a planilha original.
```

#### Atalho 2 — Checklist de Conferência (Pare, Confira, Use)

```text
Revise a análise financeira abaixo antes de eu usar:
[COLE_A_ANALISE_DA_IA]

Verifique e responda item a item:
1. A soma (Saldo Inicial + Entradas - Saídas Fixas - Gasto Diário - Faturas) bate com o Saldo Final?
2. Alguma fatura ou despesa fixa foi contada duas vezes?
3. Há algum dado sensível (e-mail, nome real, conta, empresa) que precisa ser removido antes de compartilhar?
4. O que é fato confirmado pelos números e o que é apenas estimativa/sugestão?
```

### Minha Delegação

```text
Objetivo:
Realizar a revisão semanal do fluxo de caixa em uma cópia de teste da planilha de controle financeiro híbrido, identificando desvios de gasto variável e risco de saldo negativo antes do vencimento das faturas.

Contexto:
Toda semana preciso acompanhar o fluxo diário (entradas, saídas fixas, gasto diário previsto vs. real e vencimento de cartões). Para proteger os dados reais, este registro usa apenas a cópia de teste e valores fictícios.

Recursos:
- Cópia de teste da planilha (abas 01_Config_e_Metas e 02_Fluxo_Diario).
- Atalhos adaptados acima (Resumo Semanal e Checklist Pare, Confira, Use).
- Skill de apoio em 04-skills/skill-revisao-financeira-semanal.md.

Limites (exigem minha aprovação antes de acontecer):
- Não modificar a planilha original.
- Não realizar pagamentos, transferências nem enviar mensagens ou e-mails externos.
- Não reclassificar categorias nem apagar linhas sem confirmação prévia.

Critério de sucesso:
1. Plano apresentado e aprovado antes da execução.
2. Cálculos de saldo acumulado conferidos sem duplicidade.
3. Fatos encontrados separados claramente das sugestões da IA.
4. Nenhum dado pessoal, financeiro real ou corporativo exposto.
```

### O Plano da IA

*(Cole aqui com Ctrl+V o print do plano apresentado pela IA antes da execução.)*

Resumo do plano aprovado:
1. Ler os parâmetros em `01_Config_e_Metas` (saldo inicial, meta de gasto diário, folga mínima e vencimentos dos cartões).
2. Cruzar os lançamentos fictícios da semana em `02_Fluxo_Diario`.
3. Recalcular saldo diário e saldo acumulado.
4. Listar alertas de saldo negativo e desvios acima de R$ 20,00 no gasto variável.
5. Entregar o relatório separando **fatos encontrados** e **sugestões da IA**.

Ajustes feitos antes de liberar a execução: reforcei que a IA trabalhasse apenas na cópia de teste, não reclassificasse categorias sozinha e não enviasse nenhum alerta externo sem aprovação.

### O Resultado

*(Cole aqui com Ctrl+V o print da tabela e da análise final conferida.)*

| Indicador (semana fictícia 04/01 a 10/01) | Previsto | Real / Projetado | Diferença |
| :--- | :---: | :---: | :---: |
| Saldo inicial (04/01) | R$ 850,00 | R$ 850,00 | R$ 0,00 |
| Entradas da semana (Renda extra exemplo) | +R$ 600,00 | +R$ 600,00 | R$ 0,00 |
| Saídas fixas (Conta fixa exemplo — 06/01) | -R$ 280,00 | -R$ 280,00 | R$ 0,00 |
| Gasto diário variável (7 dias × R$ 20,00) | -R$ 140,00 | -R$ 195,00 | -R$ 55,00 |
| Fatura `Cartão A` (vencimento 10/01) | -R$ 1.150,00 | -R$ 1.150,00 | R$ 0,00 |
| **Saldo final projetado (10/01)** | **-R$ 120,00** | **-R$ 175,00** | **-R$ 55,00** |

**Fatos encontrados:**
- O gasto variável da semana ficou **R$ 55,00 acima** do previsto (R$ 195,00 vs. R$ 140,00).
- No vencimento do `Cartão A` (10/01), o saldo acumulado fica negativo em **-R$ 175,00**.

**Sugestões da IA (decisão final é sua):**
- Cobrir pelo menos **R$ 175,00** antes de 10/01 para não fechar no vermelho (ou **R$ 375,00** para manter uma folga mínima fictícia de R$ 200,00).
- Reduzir gastos variáveis na semana seguinte em cerca de R$ 55,00 para compensar o desvio.

Como conferi antes de usar (**Pare → Confira → Use**): validei manualmente a soma (`850 + 600 - 280 - 195 - 1.150 = -175`), confirmei que a diferença de `-R$ 55,00` corresponde exatamente ao excesso nos variáveis (`195 - 140`) e revisei o texto para garantir ausência total de dados reais, e-mails ou nomes de empresas.

### Evolução do Kit

- **Skill criada:** `04-skills/skill-revisao-financeira-semanal.md` (padroniza a execução semanal).
- **Checklist pronto:** `03-checklists/checklist-pare-confira-use.md` (validação rápida de números e privacidade).
- **Automação e checkpoints:** `05-delegacao-e-automacao/automacao-e-checkpoints.md` (agenda semanal + gatilho por condição).

### Como Foi para Você

Separar o processo em **plano → execução → conferência** deixou minha revisão financeira semanal muito mais rápida, clara e segura. Em vez de improvisar um pedido diferente toda semana, agora tenho um fluxo repetível em que a IA organiza os números e aponta desvios, mas a decisão final e qualquer ação real continuam comigo.
