# Trabalho de Homem

App de gestão do serviço de marido de aluguel: orçamentos, serviços, agenda,
prestadores (terceirizados) e clientes. É instalável no celular como app.

Publicado pelo GitHub Pages a partir da branch `main`, na raiz.

## Onde ficam os dados

O app usa o mesmo projeto Supabase do Diligências (`ggyngtqknonwnohbzkyj`),
mas **só em tabelas próprias, com prefixo `tdh_`**.

O motivo é o comportamento dos outros apps:

- o Diligências lê a tabela `demandas` inteira, sem filtro;
- o Fullfin importa toda demanda com status `pago`.

Gravar serviço de marido de aluguel ali misturaria os dois negócios.

A estrutura do banco, comentada, está em `previmater-ops/_sql/tdh_01_estrutura.sql`.

### Acesso

As tabelas só abrem para um login: a função `is_tdh()` no banco confere o
usuário. Qualquer outro login entra e vê as tabelas vazias, e o app avisa
"sem acesso".

### Contato com o Diligências

O contato acontece só em dois pontos:

- **Bloqueios:** cada dia de serviço cria um bloqueio no seu nome, com 1h de
  folga antes e 1h depois. Quem cria é um trigger no banco, então o bloqueio
  nunca fica desatualizado. O motivo aparece só como "Trabalho de Homem",
  sem cliente nem endereço.
- **Leitura:** a agenda deste app mostra as suas diligências e os seus
  bloqueios, para avisar de conflito. Ela só lê, e pega apenas data, hora,
  descrição e local.

## Retornos (acompanhamento de contatos)

Todo cliente é também um contato que pode ser chamado de volta: status
(novo, conversando, orçamento enviado, fechado, perdido, adormecido),
origem, próximo contato e "não quer mais contato". Nome deixou de ser
obrigatório: basta nome **ou** WhatsApp.

As regras automáticas ficam no banco (`previmater-ops/_sql/tdh_02_followup.sql`),
não no app, para valerem igual de qualquer tela:

- orçamento enviado → retorno em 2 dias; aprovado → limpa o retorno;
- recusado, perdido ou adormecido → volta para a fila em 150 dias;
- serviço executado → pós-venda em 75 dias;
- data escolhida à mão ganha da automática.

Os prazos se mudam em Configurações. Todo dia às 07:30 a function
`tdh-followup` manda por e-mail os atrasados e os de hoje (sem ninguém,
não manda).

## Regras de dinheiro

- **Preço sugerido de cada item:** material × (1 + margem) + mão de obra,
  arredondado de 5 em 5. É a conta que fechou o orçamento 653.
- **Custo interno** (ajudante, alimentação): não aparece para o cliente e
  não soma no total. Entra só no cálculo do lucro.
- **Lucro do serviço:** valor cobrado − gastos da obra − repasses. Enquanto
  nenhum gasto for lançado, usa o material previsto (o `custo_material` do
  serviço, que vem do orçamento) e a tela mostra "lucro previsto". Com gasto
  lançado, vira "lucro real" e mostra a diferença para o previsto.
- **Numeração dos orçamentos:** sequência no banco, a partir do 654. O
  rascunho não consome número; o número sai na emissão e nunca se repete.

## Financeiro (v1.3.0)

Estrutura comentada em `previmater-ops/_sql/tdh_03_financeiro.sql`.

- **Gastos** (`tdh_gastos`): com obra = custo da obra; sem obra = custo fixo
  do mês (anúncio, DAS, ferramenta). Lança pelo serviço, pelo atalho
  "+ Gasto" do Painel ou pela tela Financeiro.
- **Conta PJ / PF** em recebimento, gasto e repasse. A conta deveria ser só
  da PJ, mas às vezes o dinheiro passa pela PF; sem marcar, o saldo não fecha.
- **Acerto caso a caso** do que passou pela PF: recebimento "ficou comigo"
  (retirada) ou "passei para a PJ"; gasto/repasse "a PJ me reembolsou" ou
  "aporte meu". Sem acerto, fica em "Acertar com a PF". A transferência de
  um acerto é criada e apagada pelo banco (trigger), nunca pelo app.
- **Transferências** (`tdh_transferencias`): PJ → você (retirada) e
  você → PJ (aporte). Saldo inicial da conta = transferência "Você → PJ".
- **Tela Financeiro (Mais → Financeiro):** resultado do mês pelo dia em que
  o dinheiro andou (regime de caixa, bate com o extrato), saldo da conta PJ
  pelo app, custos fixos, gastos por categoria e transferências.

## Pagamento parcial (v1.16.0)

- **"Recebi" tem o campo Valor recebido.** Menos que o previsto: o
  lançamento fica com o que entrou (recebido) e o resto vira um "Saldo"
  pendente, com a mesma previsão. Mais que o previsto: a sobra abate as
  próximas parcelas.
- **"+ Lançar" já recebido** abate do pendente o que passar do valor do
  serviço (a parcela mais antiga primeiro; zerada, é apagada).
- **"Abater do pendente"** no aviso "Lançado X, mas o serviço vale Y"
  corrige o que já tinha sido lançado a mais.
- Recebido nunca é mexido. Pela voz, valor diferente do previsto agora
  é baixa parcial (antes sobrescrevia o previsto).

## Extras dentro do serviço (v1.17.0)

- **"+ Extra"** na tela do serviço: o que o cliente pediu a mais na mesma
  obra (ex.: motor da cobertura retrátil do Jhonatan, R$ 600), com valor e
  material previsto.
- Quem soma no `valor_cobrado` e no `custo_material` do serviço é o banco
  (trigger, por diferença), não o app. Assim lucro, finalizar, Fullfin e o
  aviso "Lançado X, mas vale Y" continuam iguais. Antes a saída era editar
  o valor cobrado na mão e o histórico do que foi pedido se perdia.
- Extra é da mesma obra e sai na mesma nota. Pedido com cobrança ou nota
  próprias (ex.: Setup) é serviço novo.
- Repasse não sobe sozinho: se o extra usa Jeier ou ajudante, lance em
  "+ Prestador".
- Serviço finalizado trava valor e exclusão dos extras.

SQL: `previmater-ops/_sql/tdh_12_extras.sql`.

## Finalizar serviço e Fullfin (v1.4.0)

- **Finalizar serviço** abre a tela "Revisar e finalizar": tudo que entrou,
  os gastos e os repasses, com a conta (PJ/PF) de cada um, edição e
  "+ Gasto esquecido". Só libera com tudo recebido e repasses pagos.
- Ao confirmar, o banco (`tdh_finalizar_servico`) grava `lucro_final`
  = recebido − gastos − repasses. Os valores do serviço ficam travados
  por trigger; conta e acerto continuam editáveis. **Reabrir** destrava e
  avisa se o lucro já tinha sido importado no Fullfin.
- **O Fullfin importa só:** o lucro de serviço finalizado (receita; prejuízo
  vira despesa) e os custos fixos (despesa). Recebimento e repasse avulsos
  não vão mais. Serviço que já tinha recebimento importado no modelo antigo
  tem esse valor descontado do lucro, para não contar duas vezes.

SQL: `previmater-ops/_sql/tdh_04_finalizar.sql`.

## Importar orçamento (montado no Claude)

Em Orçamentos → "Importar orçamento", você cola o JSON que o Claude gera na
conversa, confere a prévia e importa. Sempre entra como **rascunho**: o
número só sai quando você emitir, depois de conferir.

Cliente é achado pelo WhatsApp (só dígitos, com DDD). Se não existir, é
cadastrado. Cliente existente não é sobrescrito: só os campos vazios dele
são completados. Se algo falhar no meio, nada fica gravado pela metade.

Formato (`tdh-orcamento-v1`). Só `itens[].titulo` e nome **ou** WhatsApp do
cliente são obrigatórios; o resto cai no padrão das Configurações.

```json
{
  "formato": "tdh-orcamento-v1",
  "cliente": { "nome": "", "whatsapp": "41999999999", "documento": "",
               "endereco": "", "bairro": "", "cidade": "", "origem": "" },
  "orcamento": { "local_servico": "", "subtitulo": "", "validade_dias": 15,
                 "garantia_dias": 90, "entrada_valor": 0,
                 "observacoes_internas": "" },
  "itens": [
    { "tipo": "servico", "titulo": "", "descricao_cliente": "",
      "tempo_estimado_min": 90, "material_custo": 0, "mao_obra": 0,
      "margem_material_pct": 15, "preco_cliente": 0 },
    { "tipo": "custo_interno", "titulo": "Ajudante", "mao_obra": 150 }
  ]
}
```

`preco_cliente` vazio = preço sugerido pela regra do app. Preenchido = vale
o valor combinado na conversa.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O app inteiro |
| `sw.js` | Service worker. Busca na rede primeiro, para o celular pegar sempre a última versão |
| `manifest.json` | Dados para instalar no celular |
| `simbolo.svg` | Símbolo da logo, usado no app e no PDF |
| `icon-*.png`, `favicon.png`, `apple-touch-icon.png` | Ícones gerados a partir do símbolo |

O que ficou combinado e ainda não foi feito está em `BACKLOG.md`.

## Exportar clientes (v1.19.0)

Mais → Clientes e contatos → Exportar. Copia a lista ou gera planilha CSV com o
cadastro inteiro: nome, telefone, link do WhatsApp, situação (fez serviço,
aprovado e ainda não feito, só orçamento, só contato) e "não contatar". CPF/CNPJ
não sai. Só lê o que já está na tela, não grava nada.

## Condições de pagamento no orçamento (v1.18.0)

Campo **Pagamento** em Orçamento → Condições (coluna `tdh_orcamentos.texto_pagamento`,
criada por `previmater-ops/_sql/tdh_13_texto_pagamento.sql`).

- Vazio: o PDF monta o texto automático de sempre (entrada e saldo, ou pagamento na conclusão).
- Preenchido: o texto substitui o automático no PDF, e a chave PIX continua no fim. Serve para
  oferecer cartão parcelado e preço à vista diferente do total.
- Duplicar orçamento leva o texto junto. Importar do Claude aceita `orcamento.texto_pagamento`.
