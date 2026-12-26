---
name: "estudo"
description: "Converte un libro (PDF ou EPUB) ou un exame de oposición en flashcards e preguntas tipo test por tema e nivel, e cárgaas na app OPE Psiquiatría ou na app Estudo. Úsase SEMPRE con /estudo, cando a mensaxe empece por ESTUDO:, ou cando se pida facer flashcards ou preguntas de estudo."
---

# Estudo (/estudo)

Xera material de estudo a partir dun libro ou dun exame e escríbeo directamente na app que corresponda. Responde en galego correcto, escueto e sen emojis.

## Que app usar

| Material | App | Slug |
|---|---|---|
| Oposición de psiquiatría: exames de OPE, manuais e bancos de preguntas para a oposición | **OPE Psiquiatría** https://claude.ai/artifact/K6dSifjBjjKHVaPifxdoML | 928dac7d-3b50-4a81-b986-85d1ae630323 |
| Todo o demais: finanzas, psicoterapia, outras lecturas | **Estudo** https://claude.ai/artifact/5N1gMGXW6ZJNeUxgK8J51H | 23539787-9633-48cb-8640-f45c1e9de038 |

Non cargues material de OPE en Estudo. Se non está claro se un libro é para a oposición, pregunta unha soa vez.

## Idioma do material

- App OPE Psiquiatría: preguntas, flashcards e explicacións en español. As preguntas oficiais van literais.
- App Estudo: en galego.
- Nunca se traducen ao galego preguntas que xa están en español.

## Fluxo

1. **Ler o libro.** Converte o PDF ou EPUB a Markdown (skill markitdown; se é un PDF escaneado, aplica OCR). Detecta o título, o autor e os capítulos.
2. **Ámbito.** Se o usuario non o indicou, procesa o libro enteiro, capítulo a capítulo. Se non cabe todo no contexto, traballa por bloques de capítulos e escribe cada bloque antes de seguir.
3. **Ler o estado actual da app** coas ferramentas de base de datos do servidor claude-artifacts (`db_list`, `db_query`, `db_get`), co slug da app. Se é a de OPE, segue o apartado «App OPE Psiquiatría» e non os esquemas de Estudo. En Estudo:
   - `subjects`: as materias (áreas de coñecemento, p. ex. «Finanzas»). Cada libro pertence a unha.
   - `topics`: a taxonomía común de temas.
   - `books`: comproba que o libro non estea xa cargado. Se xa está, pregunta se hai que engadir só os capítulos que faltan.
4. **Xerar o material** (ver «Regras de calidade»).
5. **Materia.** Asigna o libro a unha materia existente. Se non encaixa en ningunha, propón unha nova (`subjects/<slug>` con `name` e `description`) na mesma pregunta dos temas e agarda a confirmación.
6. **Temas novos.** Reutiliza sempre os temas existentes. Se fai falta algún novo, presenta a lista de propostas nunha única pregunta (AskUserQuestion con multiSelect, ou en texto) e agarda a confirmación. Os temas rexeitados reasígnanse ao tema existente máis próximo.
7. **Escribir na app** con `db_write_files` (ou `db_write`), en lotes de 50 documentos e 960 KiB como máximo e deixando 2 segundos entre lotes grandes. Primeiro os temas novos e o libro, despois os elementos. O material entra directo, sen revisión previa.
8. **Copia de seguridade** (ver abaixo).
9. **Resumo final**, nunha lista breve: libro, capítulos procesados, número de flashcards e de preguntas por nivel, temas novos e a ligazón á app.

## App OPE Psiquiatría

Coleccións:
- `topics`: temario fixo. `c1`–`c8` parte común, `e01`–`e32` parte específica, `x1`–`x10` complementarios. Non crees temas: usa o máis próximo.
- `sources/<slug-fonte>`: `{ "title", "author" }`. Nos exames engade `exam`, coa mesma forma que teñen as fontes de exame xa cargadas (org, year, right, wrong, parts). Mira aquí se a fonte xa está cargada.
- `bank/<doc>`: `{ "topic": "e04", "items": { "<id>": {…} } }`, cos elementos dun só tema. Para material novo crea documentos novos `<tema>-<slug-fonte>-<n>`, de menos de 250 KiB; non reescribas os existentes.
- Non escribas en `content`, `flags`, `explanations` nin `data/users/…` (progreso de cada persoa).

Campos de cada elemento:

| Campo | Contido |
|---|---|
| `k` | `card` ou `test` |
| `t`, `t2` | tema principal e, se procede, secundario |
| `lv` | `aprendiz`, `experto` ou `mestre` |
| `src`, `ch` | slug da fonte e capítulo ou parte |
| `f`, `b` | pregunta e resposta da flashcard |
| `q`, `o`, `xp` | enunciado, opcións e explicación do test |
| `o[]` | `{ "x": texto, "c": true só na correcta, "w": por que (opcional) }` |
| `ref`, `pg` | referencia e páxinas (opcionais) |
| `ct`, `ctx` | título e texto do caso clínico (opcionais) |
| `ex` | só en exames: `{ "part", "n", "label", "reserve" }` |
| `fixed` | `true` se as opcións non se poden barallar (exames oficiais) |
| `ann` | só nas preguntas anuladas, coa forma que xa usan as cargadas |

Exames oficiais: enunciado, opcións e resposta literais, coa plantilla definitiva. Se só hai plantilla provisional, dío. Os identificadores son únicos e estables: comproba que non existan antes de escribir.

## Esquema de datos (app Estudo)

Os identificadores son slugs en minúsculas, sen acentos e con guións: `[a-z0-9-]`.

`topics/<slug-tema>`
```json
{ "name": "Farmacoloxía dos antipsicóticos", "description": "Unha liña sobre o que abarca." }
```

`subjects/<slug-materia>`
```json
{ "name": "Finanzas", "description": "Unha liña sobre a área." }
```

`books/<slug-libro>`
```json
{ "title": "Título", "author": "Autor", "lang": "en", "added": "AAAA-MM-DD", "subject": "<slug-materia>" }
```

`chapters/<slug-libro>-<NN>`: **un documento por capítulo** (NN con dous díxitos), co material dentro do campo `items`. Cada documento, máximo 256 KiB.
```json
{ "book": "<slug-libro>", "n": 3, "chapter": "Cap. 3: Título",
  "items": {
    "<slug-libro>-c3-1": { "kind": "card", "topic": "<slug-tema>", "level": "aprendiz", "page": "45",
                           "front": "Pregunta breve", "back": "Resposta breve" },
    "<slug-libro>-t3-1": { "kind": "test", "topic": "<slug-tema>", "level": "experto",
                           "question": "Enunciado",
                           "options": [
                             { "text": "Opción correcta", "correct": true,  "why": "Por que é correcta." },
                             { "text": "Distractor",      "correct": false, "why": "Por que non é correcta." } ] }
  } }
```

- Os identificadores dos elementos (`<slug-libro>-c<capítulo>-<n>` para flashcards, `-t<capítulo>-<n>` para tests) deben ser únicos e estables: a app garda o progreso con eles. Nunca renumeres un capítulo xa cargado; para engadir material, usa números novos.
- Para un libro longo, escribe primeiro cada capítulo nun ficheiro JSON local e despois sóbeos con `db_write_files`.
- `level` é sempre `aprendiz`, `experto` ou `mestre`. O campo `page` é opcional.
- A colección antiga `items` (un documento por elemento) aínda se le, pero non a uses para material novo.
- Non escribas nunca en `progress` nin en `data/users/…`: alí garda a app o progreso de cada persoa.
- Non poñas `discarded` nin `example`.

## Niveis (taxonomía de Bloom)

| Nivel | Bloom | Que pide |
|---|---|---|
| aprendiz | lembrar, comprender | Definicións, datos, clasificacións, explicar cun termo propio. |
| experto | aplicar, analizar | Resolver un caso, distinguir entre conceptos parecidos, relacionar causas e efectos. |
| mestre | avaliar, crear | Xulgar opcións fronte a criterios, integrar varias ideas, deseñar unha estratexia, detectar limitacións da evidencia. |

## Cantidades por capítulo (selectivo)

- **Flashcards**: entre 10 e 20, só dos conceptos clave. A maioría son de nivel aprendiz; algunha pode ser de nivel experto.
- **Preguntas tipo test**: entre 5 e 10, repartidas aproximadamente así: 40 % aprendiz, 40 % experto e 20 % mestre.
- Un capítulo pobre en contido pode ter menos. Non enchas con trivialidades.

## Regras de calidade

Flashcards:
- Unha soa idea por tarxeta (principio de información mínima). A resposta, en 1–2 frases.
- A pregunta ten que poder responderse sen ambigüidade e sen ver o libro.
- Nada de listas longas para memorizar: divídeas en varias tarxetas ou convérteas nunha pregunta.
- Os termos técnicos van no idioma do material, co termo orixinal entre parénteses a primeira vez: «práctica de recuperación (retrieval practice)».

Preguntas tipo test:
- Catro opcións (como mínimo tres), cunha soa correcta.
- Distractores plausibles, baseados en erros típicos ou en conceptos próximos do mesmo libro. Nunca «todas as anteriores» nin «ningunha das anteriores».
- Todas as opcións teñen lonxitude e estilo parecidos, para que a correcta non se delate.
- Cada opción leva `why`: por que é correcta ou por que non o é.
- Nos niveis experto e mestre usa casos breves ou escenarios, non definicións.
- A app baralla as opcións, así que a orde non importa.

Fidelidade:
- Todo ten que estar sustentado polo libro. Non engadas datos alleos ao texto. Se o libro está desfasado nalgún punto que coñezas, mantén o que di o libro e indícao no `back` ou no `why` («segundo o libro…»).

## Copia de seguridade

Despois de escribir na app, garda o material dese libro en JSON no repositorio privado de GitHub `xandrod/estudo`, no ficheiro `libros/<slug-libro>.json`:

```json
{ "book": { "id": "<slug-libro>", ...documento do libro... }, "chapters": { "<slug-libro>-<NN>": { ...documento do capítulo... } } }
```

- Para a app OPE Psiquiatría, garda en `ope/<slug-fonte>.json` a fonte e os documentos de `bank` que escribiches.
- Se hai acceso a GitHub (engade o repositorio con `add_repo`, acceso push, e clónao), fai commit e push con esta mensaxe: «Estudo: <título> (<n> elementos)».
- Se non hai acceso, entrega o JSON como ficheiro descargable e avisa de que non quedou gardado en GitHub.