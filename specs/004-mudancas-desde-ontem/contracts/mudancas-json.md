# Contrato: `data/mudancas/AAAA-MM-DD.json`

Um arquivo por dia de execução. `AAAA-MM-DD` é a data da execução em Brasília. Codificação UTF-8, `ensure_ascii` desligado, indentação de 2 espaços, uma quebra de linha no fim, ordem de campos **fixa** (a mesma do `atual.json`). O arquivo não traz hora de execução: só datas e o `dados_camara_em` do lote, para que duas execuções sobre os mesmos dados deem o mesmo arquivo, byte a byte.

## Estrutura

```json
{
  "meta": {
    "versao_formato": 1,
    "data": "2026-10-19",
    "retrato": {"dia": "2026-10-19", "dados_camara_em": "2026-10-19T04:31:36+00:00"},
    "retrato_anterior": {"dia": "2026-10-18", "dados_camara_em": "2026-10-18T04:31:36+00:00"},
    "linha_de_base": null,
    "total_eventos": 3,
    "total_por_tipo": {"entrou": 1, "saiu": 1, "situacao": 1, "relator": 0, "parecer": 0, "etiquetas": 0}
  },
  "eventos": [],
  "ressalvas": []
}
```

| Campo | Tipo | Descrição |
|---|---|---|
| `meta.versao_formato` | inteiro | `2` desde 06/12/2026, quando entrou o motivo de ressalva "tramitações incompletas na API da Câmara" (research R6, revisão). A leitura aceita `1` e `2`; um arquivo da versão 1 não pode trazer esse motivo. Antes, regra de versão do mantenedor (18/10/2026): nenhum arquivo foi publicado nem tem consumidor, então a versão 1 ainda pode receber campos (como `comissao_de` em `situacao`). **Antes** de a AVI ou a PAG lerem o arquivo, o contrato congela; depois disso, qualquer campo novo, removido ou com outro sentido sobe a versão |
| `meta.data` | texto `AAAA-MM-DD` | Data da execução (igual ao nome do arquivo) |
| `meta.retrato` | objeto | `dia` (data de `gerado_em`, Brasília) e `dados_camara_em` (do `meta` do `atual.json` de hoje) |
| `meta.retrato_anterior` | `null` ou objeto | Mesmos campos do retrato anterior. `null` quando não há retrato anterior. Em linha de base por formato incompatível, vem preenchido (informativo) |
| `meta.linha_de_base` | `null` ou objeto | `{"motivo": "primeiro retrato" \| "formato anterior incompatível", "total_itens": N}`. Quando preenchido, `eventos` e `ressalvas` são `[]` |
| `meta.total_eventos` | inteiro | `len(eventos)` |
| `meta.total_por_tipo` | objeto | Contagem por tipo, com as seis chaves sempre presentes, na ordem fixa |
| `eventos` | lista | Ordem: comissão (a da configuração), tipo, `id` |
| `ressalvas` | lista | Ordem por `id` |

O intervalo coberto vai de `retrato_anterior.dia` a `retrato.dia`, e pode ter mais de um dia.

## Campos comuns do evento

Nesta ordem: `tipo`, `id`, `identificacao`, `comissao`, `link`, os campos próprios do tipo, `tramitacoes`.

| Campo | Descrição |
|---|---|
| `tipo` | `entrou`, `saiu`, `situacao`, `relator`, `parecer` ou `etiquetas` |
| `id`, `identificacao`, `link` | O item (a proposição que consta da lista), com o link oficial da ficha |
| `comissao` | Comissão do item hoje; em `saiu`, a comissão do retrato anterior |
| `tramitacoes` | Lista possivelmente vazia, por `sequencia`. Cada elemento: `sequencia` (inteiro), `data_hora` (`AAAA-MM-DDTHH:MM`, como a API entrega), `orgao`, `codigo`, `descricao` |

## Campos próprios

### `entrou`

```json
{"motivo": {"codigo": "chegou_a_comissao", "texto": "chegou à comissão"},
 "etiquetas": ["autoria NOVO"]}
```

`motivo.codigo`: `chegou_a_comissao`, `ganhou_etiqueta` (o `texto` diz qual: "ganhou etiqueta: autor hoje no NOVO") ou `nao_determinado`. `etiquetas`: as de hoje.

"Chegada" é o início da passagem mais recente da referência pela comissão (a Mesa, a CCP e o Plenário não iniciam passagem). `tramitacoes`: as da referência de hoje lançadas desde o dia do lote anterior, até a sequência de hoje.

### `saiu`

```json
{"motivo": {"codigo": "arquivado_art_105", "texto": "arquivado, art. 105"},
 "destino": {"orgao": "MESA", "situacao": "Arquivada", "apensado_a": null},
 "outros_fatos": ["outro_orgao"]}
```

| Campo | Descrição |
|---|---|
| `motivo.codigo` | `arquivado_art_105`, `arquivado`, `transformado_em_norma`, `aprovado_segue_ao_senado`, `encerrado`, `apensado_fora_da_lista`, `outro_orgao`, `perdeu_etiquetas` ou `nao_determinado` |
| `motivo.texto` | Texto de leitura: "arquivado, art. 105", "arquivado", "transformado em norma jurídica", "aprovado, segue ao Senado", "encerrado" (a situação vai em `destino`), "apensado a uma proposição fora da lista", "foi para outro órgão", "perdeu as etiquetas: autoria NOVO, relatoria NOVO", "não determinado" |
| `destino.orgao` | Órgão da referência hoje; `null` se a proposição não está no lote |
| `destino.situacao` | Situação da referência hoje; `null` se a proposição não está no lote |
| `destino.apensado_a` | `null` ou `{id, identificacao, link}` da raiz |
| `outros_fatos` | Lista (possivelmente vazia) dos códigos de motivo de saída que também valiam além do principal (situação final, `apensado_fora_da_lista`, `outro_orgao` ou `perdeu_etiquetas`), na ordem de precedência |

Um item que estava na lista só como candidato com relator indeterminado (sem etiqueta) e saiu não tem etiqueta a "perder": o motivo é `nao_determinado`.

### `situacao`

`{"de": "Aguardando Parecer", "para": "Pronta para Pauta", "comissao_de": "CE"}`

`comissao_de` é a comissão do item no retrato anterior. O evento existe quando a situação mudou **ou** a comissão mudou (o campo comum `comissao` é a de hoje); o evento sem nenhuma das duas mudanças é inválido. Se só a comissão mudou, `de` e `para` são iguais.

### `relator`

```json
{"mudanca": "substituido",
 "de": {"id": 204528, "nome": "Adriana Ventura", "partido_hoje": "NOVO"},
 "para": {"id": 204455, "nome": "Luiz Lima", "partido_hoje": "NOVO"}}
```

`mudanca`: `designado` (`de` é `null`), `devolveu` (`para` é `null`) ou `substituido`.

### `parecer`

Sem campos próprios. O `link` é o da ficha da referência; as tramitações de código `322` do intervalo vão em `tramitacoes`, junto com as demais do intervalo.

### `etiquetas`

`{"ganhou": ["relatoria NOVO"], "perdeu": []}`. Pelo menos uma das listas não é vazia. Ordem fixa: `autoria NOVO`, `autor hoje no NOVO`, `relatoria NOVO`.

## Ressalva

Uma ressalva é registrada **todo dia** em que o relator é indeterminado em algum dos dois retratos, também quando a marca não mudou.

```json
{"id": 2388105, "identificacao": "PL 4501/2023", "comissao": "CE", "link": "https://www.camara.leg.br/propostas-legislativas/2388105",
 "motivo": "comparação de relator impossível: relator indeterminado hoje"}
```

`motivo`: "relator indeterminado ontem", "relator indeterminado hoje" ou "relator indeterminado nos dois retratos".

Desde a versão 2, uma ressalva também é registrada quando a API de tramitações ainda não tem a sequência do lote de hoje para a referência do item (research R6, revisão): `motivo` "tramitações incompletas na API da Câmara". Vale só para o item que consultou as tramitações nesse dia (entrou, saiu, ou a referência ou a sequência mudou). O evento do item traz as tramitações que a API já tem; o evento `parecer` e os motivos "chegou à comissão" e "arquivado, art. 105" podem faltar. A ressalva não se repete nos dias seguintes, e o que faltava não entra depois. Um item pode ter as duas ressalvas no mesmo dia; a ordem é por `id` e, no mesmo `id`, a de relator vem antes.

## Regras de consistência (verificadas nos testes)

1. `meta.total_eventos` e `meta.total_por_tipo` batem com `eventos`.
2. Linha de base: `eventos` e `ressalvas` vazios, `linha_de_base` preenchido; com `linha_de_base` nulo, `retrato_anterior` é não nulo.
3. Nenhum `motivo` vazio; todo evento tem `link` oficial.
4. Um item aparece no máximo uma vez por tipo.
5. Em `saiu`, o `id` não está no `atual.json` de hoje. Em `entrou`, está. Nos demais tipos, está nos dois retratos.
6. As `tramitacoes` de cada evento estão em ordem de `sequencia`, sem repetição.
7. Duas execuções no mesmo dia sobre os mesmos dados dão o mesmo arquivo, byte a byte.
