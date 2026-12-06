# Captura en linguaxe natural (datas, horas, duracións, recorrencia) para a Axenda en galego

Notas de investigación, 6-12-2026. Ámbito: como o fan as apps de referencia, que bibliotecas JS existen e se valen para galego, recorrencia, duracións, realce de tokens no campo de entrada, e unha proposta de deseño.

Método: lectura de axudas oficiais (Todoist, TickTick, Things, Fantastical), metadatos do rexistro npm (versións, datas, licenzas), inspección directa dos paquetes descargados de npm (chrono-node 2.10.3, rrule 2.8.1, sugar-date 2.0.6, compromise-dates 3.12.0, sherlockjs 1.4.2) e unha proba real de chrono-node coas frases galegas en Node 22.

## 1. Como analizan a linguaxe natural Todoist, TickTick, Things, Fantastical, Akiflow e Amie

### Takeaway
O patrón dominante (Todoist, TickTick) é: escribir a frase de data/recorrencia dentro do propio título; a app recoñece, **realza** o fragmento mentres se escribe e quítao do título ao gardar; un clic/toque sobre o realce **cancela** ese recoñecemento. A recorrencia exprésase con «every …» (+ inicio/fin, intervalos, «every!» para contar dende a data de completado). Things limita o análise ao campo «When»; Akiflow usa símbolos curtos (=30m, <mañá) en vez de linguaxe libre.

### Cited Findings
**Todoist**
- Quick Add «recoñece automaticamente a data, realzaa e engádea cando gardas a tarefa»; as datas poden ter ata 150 caracteres — [Todoist Help: Schedule a date and time](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- Cancelar un falso positivo: «para a tarefa “Create monthly report”, “monthly” realzarase como data. Só fai clic ou toca a palabra para desrealzala». Tamén se pode desactivar o recoñecemento intelixente por completo — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- Táboa de expresións únicas: today/tod, tomorrow/tom, next week (luns seguinte, configurable), next month, «jan 27», «27/1», «27th», «mid January» (día 15), «end of month», «today at 10» (10:00), «Fri 7pm», «6pm» (hoxe ou mañá se xa pasou), «in 5 days»/«+5 days», «in 3 weeks», «in 2 hours», «in the morning» = 9:00, «in the afternoon» = 12:00, «in the evening» = 19:00, «tom night» = 22:00, «someday» = dous meses despois, «no date», «this weekend» = sábado seguinte, «3rd friday jan», «6 weeks before 21 Jul» — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- «Friday» = o próximo venres; «next Friday» = o segundo venres. Se o día aínda non chegou esta semana, «next» salta á semana seguinte — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- Todoist non recoñece hora militar «1300» no campo hora; esixe «13:00» — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- As datas en checo e turco aínda non están soportadas (deixa entender que si moitos outros idiomas) — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)
- Recorrencia: «every day/daily», «every weekday/workday», «every week/weekly», «every month», «every year»; «every 3 months», «every other week», «every mon, fri at 20:00», «every 2, 15, 27» (días do mes), «every last workday at 3pm», «every 12 hours starting at 9pm» — [Todoist Help: Introduction to recurring dates](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)
- Inicio/fin: «everyday starting aug 3 / from aug 3», «everyday ending/until aug 3», «everyday for 3 weeks», «everyday from 10 May until 20 May» — [Todoist recurring](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)
- «every» calcula a seguinte data dende a data da tarefa; «every!» dende o día en que se completa; «after 10 days» convértese en «every! 10 days». Se se completa tan tarde que a seguinte data xa pasou, Todoist móvea a unha data futura. Cada tarefa recorrente sempre ten data; ao completala desprázase á seguinte (unha única tarefa que avanza, non instancias) — [Todoist recurring](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)
- Non se pode combinar máis dun «every» nin dous patróns («every Monday every 1 hour» non funciona); a hora é común a todos os días da regra — [Todoist recurring](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)
- Separación data vs prazo: Todoist ten «deadline» distinto da data (sintaxe {Feb 28}), p. ex. «every 2 days at 12:00» + deadline — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)

**TickTick**
- «Smart Recognition» recoñece data/hora ao crear tarefas por Quick Add ou voz; pódese configurar se a data se elimina ou non do texto da tarefa; recoñece tamén repetición, aviso anticipado e aviso pospostos (só con capturas de pantalla, sen táboa de frases) — [TickTick Help: Smart Recognition](https://help.ticktick.com/articles/7081924556310446080)
- Datas ambiguas resólvense á data/hora válida máis próxima: se son as 16:00, «at 9pm» = hoxe ás 21:00 — [TickTick Help](https://help.ticktick.com/articles/7081924556310446080)
- Usuarios queixándose de que palabras do título se converten en data e de como desactivalo (proba de que o falso positivo é un problema real) — [Reddit r/ticktick](https://www.reddit.com/r/ticktick/comments/ul9kex/turn_off_date_words_turning_into_date_of_task/)

**Things (Cultured Code)**
- A entrada en linguaxe natural faise no popover «When» (p. ex. «tues 8am»), non no título — [Things Support: Using Natural Language Input](https://culturedcode.com/things/support/articles/9780167/)
- Desde Things 3.1 o parser entende o idioma do sistema se Things está localizado nel (exemplos «15 jours», «15 días», «15 Tage») — [Things blog 3.1](https://culturedcode.com/things/blog/2017/07/things-3-1-repeating-to-dos-date-parsing/)
- Usuarios botan de menos NLP para etiquetas/datas/listas na Quick Entry — [Reddit r/thingsapp](https://www.reddit.com/r/thingsapp/comments/1r8tc04/natural_language_processing_for_tags_dates_and/)

**Fantastical**
- Frases escritas «como se falan»; «/nome» elixe calendario ou lista; palabras clave («reminder», «todo») crean tarefa en vez de evento; prioridade con signos de exclamación — [Fantastical Help: Adding Events and Tasks](https://flexibits.com/fantastical/help/adding-events-and-tasks)
- O parser entende «every», «from», «to» para repeticións — [Flexibits blog](https://flexibits.com/blog/2023/10/a-beginners-guide-to-natural-language-processing/)
- Atallo para repetición: «:» seguido de daily/weekly/monthly/yearly — [The Sweet Setup](https://thesweetsetup.com/natural-language-guide-for-fantastical/)

**Akiflow** (fonte secundaria)
- Sintaxe de símbolos: «=30m / =1h» duración, «<tomorrow / <fri» data, «!1–!3» prioridade, «#tag» — [PrivacyNotes: Quick-add syntax comparison](https://privacynotes.app/help/ninja-short-syntax) (terceiro, non documentación oficial de Akiflow)

### Inferences
- O deseño a imitar é o de Todoist: frase libre ao final do título, realce en vivo, clic para desfacer, e o texto recoñecido elimínase do título. Isto encaixa coa Axenda porque xa ten tokens con símbolos (que poden seguir existindo como «modo experto»).
- A recorrencia estilo Todoist (unha soa tarefa cuxa data avanza ao completala, con dous modos «dende a data» vs «dende o completado») é moito máis simple que xerar instancias, e chega para unha bullet journal persoal.
- O valor por defecto das partes do día (mañá 9:00, tarde 12:00 en Todoist / 15:00 en chrono, noite 19:00–22:00) é unha decisión de produto; convén fixalas explicitamente en galego.

### Gaps
- Non atopei documentación pública de Amie sobre a súa sintaxe de linguaxe natural (non se buscou máis por límite de tempo); tampouco a lista de idiomas exacta de Todoist (só que checo e turco non están). Non hai probas de que ningunha destas apps soporte galego.
- A axuda de TickTick só mostra a lista de frases en imaxes, non en texto.

## 2. Bibliotecas JS: chrono-node, Sugar, Sherlock, compromise-dates, date-fns… e o galego

### Takeaway
Ningunha biblioteca ten galego. chrono-node é a única opción seria para extraer datas dun texto libre e permite engadir parsers propios, pero o seu locale español/portugués **non recoñece** case ningunha frase galega (proba real: só «en 3 días», «esta tarde» e horas numéricas). Para un app dun só ficheiro sen build, un parser galego feito a man (~300–500 liñas) é máis pequeno, predicible e axustable que adaptar chrono.

### Cited Findings
**chrono-node**
- Versión 2.10.3, publicada en npm o 12-10-2026, licenza MIT — [npm registry chrono-node](https://registry.npmjs.org/chrono-node); [cdnjs chrono-node 2.10.3](https://cdnjs.com/libraries/chrono-node)
- README: soporte completo en inglés e soporte «parcial» para de, es, pt, sv, zh — [npm chrono-node](https://www.npmjs.com/package/chrono-node). O paquete 2.10.3 inclúe carpetas de locale ar, de, en, es, fi, fr, id, it, ja, nl, pt, ru, sv, uk, vi, zh (inspección do tarball de npm) — [jsdocs chrono-node](https://www.jsdocs.io/package/chrono-node)
- O locale `es` só ten 7 parsers (CasualDate, CasualTime, MonthNameLittleEndian, MonthName, TimeExpression, TimeUnitWithinFormat, Weekday); `pt` ten 5 e non ten «dentro de N días»; `en` ten ~17 (inspección do tarball npm 2.10.3) — [npm chrono-node](https://www.npmjs.com/package/chrono-node)
- O paquete só publica `dist/cjs` e `dist/esm` (campo `exports`), sen bundle UMD/IIFE nin campo `unpkg`/`browser` (inspección de package.json) — [npm chrono-node](https://www.npmjs.com/package/chrono-node). Tamaño desempaquetado ~3,2 MB (con todos os locales e source maps) — [npm registry](https://registry.npmjs.org/chrono-node)
- Extensibilidade: `chrono.casual.clone()` e `custom.parsers.push({ pattern: () => /regex/, extract: (ctx, m) => ({day, month}) })`; refiners `{ refine(context, results) }` para filtrar/fusionar resultados — [chrono README (npm)](https://www.npmjs.com/package/chrono-node)
- Opción `forwardDate: true` para asumir datas futuras (sen ela «sábado» resolveuse ao sábado pasado na miña proba) — [chrono README](https://www.npmjs.com/package/chrono-node)
- **Proba propia** (referencia domingo 6-12-2026 12:00, Node 22, chrono 2.10.3):
  - Non recoñecido por `es` nin `pt`: «mañá ás 5», «comprar pan mañá», «o luns que vén», «o venres», «pasado mañá», «o 5 de decembro», «15 de xaneiro ás 10», «mañá pola mañá», «o próximo xoves».
  - `es` recoñece: «en 3 días», «dentro de 3 días», «esta tarde» (→15:00), «17:30», «sábado 10:00» (sen forwardDate → sábado pasado), e «cada martes» só como «martes» (ignora a recorrencia).
  - `pt` interpretou mal «dentro de 3 días» como «de 3» → 03:00 (falso positivo).

**Sugar (sugar-date)**
- Última versión 2.0.6 de decembro de 2018, MIT — [npm registry sugar-date](https://registry.npmjs.org/sugar-date)
- Inclúe locales ca, da, de, es, fi, fr, it, ja, ko, nl, no, pl, pt, ru, sv, zh; cada locale é un obxecto declarativo (`units`, `months`, `weekdays`, `numerals`, `modifiers` como «mañana» +1, «dentro de» +1, `timeMarkers: 'a las'`) pasado a `addLocale` — [sugar-date en npm](https://www.npmjs.com/package/sugar-date) (inspección de `locales/es.js` no tarball)
- `dist/sugar-date.min.js` (bundle para navegador) pesa 40,5 KB, ~15 KB gzip (medido) — [npm sugar-date](https://www.npmjs.com/package/sugar-date)

**Outros**
- compromise-dates 3.12.0 (26-11-2026, MIT), build minificado ~149 KB (~46 KB gzip, máis o núcleo compromise); só inglés — [npm registry compromise-dates](https://registry.npmjs.org/compromise-dates)
- Sherlock (sherlockjs) 1.4.2, última publicación xullo 2021, MIT, ~28 KB sen minificar; «parses events written in plain English» — [Sherlock GitHub](https://github.com/neilgupta/Sherlock/)
- date-fns 4.4.0 (maio 2026, MIT) non é un parser de linguaxe natural; serve para aritmética (addDays, nextMonday…) e formato; ten locale `gl` para *formatar* — [npm registry date-fns](https://registry.npmjs.org/date-fns)

### Inferences
- Adaptar chrono a galego esixiría reescribir practicamente todos os parsers (constantes de días/meses, «mañá», «pasado mañá», «que vén», «ás», «pola mañá»), e depender dun ESM de >100 KB descargado dende CDN (p. ex. `import * as chrono from 'https://cdn.jsdelivr.net/npm/chrono-node@2.10.3/+esm'` — dispoñibilidade do `+esm` non verificada; jsDelivr estaba bloqueado no meu contorno). Non compensa fronte a un parser propio.
- Sugar pode ter un locale `gl` engadido con `addLocale` copiando `es.js`, pero Sugar `Date.create` interpreta cadeas *enteiras* como data; non extrae a data dun texto libre como «comprar pan mañá ás 5», que é xusto o que precisa a Axenda. Ademais leva 8 anos sen versións.
- Recomendación: parser galego propio, con date-fns opcional (ou simplemente `Date` nativo) para aritmética. A propia lóxica que xa existe para «@mañá», «@venres», «@+3» é a base.

### Gaps
- Non comprobei se cdnjs serve un bundle UMD de chrono 2.10.3 (cdnjs lista a versión, pero o paquete npm non trae UMD).
- Non atopei ningún proxecto open source de parser de datas en galego (non se fixo unha busca exhaustiva en GitHub).

## 3. Recorrencia: rrule.js, RFC 5545 e alternativas simples

### Takeaway
rrule.js é o estándar JS para RFC 5545 (13,6 KB gzip, UMD dispoñible), pero está en modo mantemento e a súa conversión texto↔regra é só en inglés. Para a Axenda abonda un obxecto de recorrencia propio, compatible conceptualmente con RRULE (FREQ/INTERVAL/BYDAY/BYMONTHDAY/UNTIL/COUNT) e o modelo Todoist de «unha tarefa que avanza ao completala».

### Cited Findings
- rrule 2.8.1 (10-11-2023), licenza BSD-3-Clause — [npm registry rrule](https://registry.npmjs.org/rrule)
- Inclúe `dist/es5/rrule.min.js` (UMD) de 46,5 KB, ~13,6 KB gzip (medido no tarball) — [npm rrule](https://www.npmjs.com/package/rrule)
- O README indica que rrule.js está en modo mantemento e recomenda `rrule-temporal` para proxectos novos (con soporte de zonas horarias); recomenda usar datas UTC para evitar desprazamentos; ofrece `RRuleSet` para regras múltiples e excepcións (EXDATE) — [GitHub jkbrzt/rrule](https://github.com/jkbrzt/rrule)
- `toText()`/`fromText()`/`parseText()` aceptan unha definición de idioma, por defecto `ENGLISH` en `rrule/nlp.js` — [rrule README](https://github.com/jkbrzt/rrule)
- rrule-temporal 2.3.1 (4-12-2026), MIT, depende de `temporal-spec` (API Temporal) — [npm registry rrule-temporal](https://registry.npmjs.org/rrule-temporal)
- Modelo de Todoist: a tarefa recorrente sempre ten unha data; ao completala, salta á seguinte; «every» (dende data prevista) vs «every!» (dende completado); nunca reprograma a unha data pasada — [Todoist recurring](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)

### Inferences
- Esquema suxerido para gardar (JSON en localStorage/ficheiro), mapeable a RRULE se algún día se exporta a .ics:
  `rec: { freq: 'day'|'week'|'month'|'year', interval: 1, byDay: ['MO','TH'], byMonthDay: [15], from: 'due'|'done', until: '2027-06-30', count: null, time: '09:00' }` e gardar tamén o texto orixinal («cada martes e xoves ás 9») para mostrar.
- Xeración: función `nextOccurrence(rec, baseDate)` de ~40–60 liñas (sumar intervalo; para week+byDay buscar o seguinte día da lista; para month+byMonthDay axustar a fin de mes). Ao marcar feita: crear rexistro «feita» no día (para a bullet journal) e mover a tarefa á seguinte data. Para vistas semanais/mensuais, xerar ocorrencias «fantasma» virtuais iterando `nextOccurrence` só dentro do rango visible (non se gardan).
- rrule.js só paga a pena se se quere interoperar con calendarios (.ics) ou regras complexas («o terceiro venres de cada mes» funciona tamén a man con byDay+setPos).

### Gaps
- Non medín o tamaño de rrule-temporal nin a dispoñibilidade de Temporal nos navegadores móbiles a finais de 2026.

## 4. Tokens de duración / estimación («30m», «1h30»)

### Takeaway
As apps usan tokens curtos numéricos (Akiflow «=30m», «=1h»; Todoist «for 3 weeks» só na recorrencia). Unha expresión regular simple cubre os casos galegos.

### Cited Findings
- Akiflow: «=30m / =1h» para duración — [PrivacyNotes (secundaria)](https://privacynotes.app/help/ninja-short-syntax)
- Todoist «in 2 hours» é unha *data* (dentro de 2 h), non unha duración; «everyday for 3 weeks» é fin de recorrencia — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO); [Todoist recurring](https://www.todoist.com/help/articles/introduction-to-recurring-dates-YUYVJJAV)
- chrono es recoñece «en 3 días»/«dentro de 3 días» como data relativa, non como duración (proba propia).

### Inferences
- Distinguir: «en 3 días» / «dentro de 3 días» = data relativa; «30m», «1h», «1h30», «1:30h», «90 min», «media hora», «unha hora», «durante 2 horas» = duración/estimación. «en 2 horas» = hora relativa (agora+2h).
- Regex proposta (insensible a maiúsculas, con límites de palabra):
  `/\b(\d+)\s*h(?:oras?)?\s*(\d{1,2})?\s*(?:m(?:in(?:utos?)?)?)?\b|\b(\d+)\s*(?:m|min|minutos?)\b|\bmedia hora\b|\bunha hora\b|\bhora e media\b/`
  → minutos. Gardar como `est: 90`. Se hai hora de inicio («ás 10») + duración («1h») → evento 10:00–11:00, compatible co formato actual «10:00-11:00 texto».
- Risco de falso positivo: «5m» nun texto como «comprar 5m de cable». Por iso: realce visible + clic para cancelar.

### Gaps
- Non atopei documentación oficial de Akiflow/Amie para confirmar a sintaxe de duración.

## 5. Realce de tokens no campo de entrada (técnica «overlay» e contenteditable)

### Takeaway
Dúas técnicas viables sen dependencias: (a) **backdrop/overlay**: un `div` detrás dun `<textarea>`/`<input>` transparente que reproduce o texto con `<mark>` nas partes recoñecidas (técnica de highlight-within-textarea); (b) **`contenteditable="plaintext-only"` + CSS Custom Highlight API** (Baseline 2025), que pinta rangos sen modificar o DOM nin mover o cursor. A (b) é máis limpa en 2026; a (a) é a máis robusta en móbil.

### Cited Findings
- highlight-within-textarea: plugin jQuery que «finxe» realce dentro dun textarea poñendo detrás unha copia do texto con marcas; permite clases CSS por tipo de realce — [GitHub lonekorean/highlight-within-textarea](https://github.com/lonekorean/highlight-within-textarea); [demo](https://lonekorean.github.io/highlight-within-textarea/)
- Port a React do mesmo — [GitHub bonafideduck/react-highlight-within-textarea](https://github.com/bonafideduck/react-highlight-within-textarea)
- Versión minimalista sen jQuery: «placing an exact copy of the text behind the <textarea> and highlighting that» — [GitHub James-Oswald/Lightweight-Textarea-Highlighter](https://github.com/James-Oswald/Lightweight-Textarea-Highlighter)
- CSS Custom Highlight API: «Baseline 2025, newly available» (funciona nos navegadores actuais desde xuño 2025); crea `Range`, `new Highlight(...)`, rexístrao en `CSS.highlights` e estilízao con `::highlight(nome)` — «sen afectar á estrutura do DOM» — [MDN CSS Custom Highlight API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API)
- `contenteditable="plaintext-only"` permite editar sen formato enriquecido; ao pegar elimina o formato — [MDN contenteditable](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/contenteditable)
- Todoist: clic/toque na palabra realzada para desrealzala — [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)

### Inferences
- Os `Range` só poden apuntar a nodos de texto do DOM, non ao interior dun `<input>`; por iso a Custom Highlight API require un `contenteditable` (inferencia a partir de como MDN define os rangos).
- Implementación recomendada para a Axenda (sen libraría):
  1. `<div id="captura" contenteditable="plaintext-only" role="textbox" enterkeyhint="done">`.
  2. En cada `input` (con debounce ~80 ms): `const r = parsear(texto)` → lista de `{start,end,tipo,valor}`.
  3. Crear `Range` sobre o único nodo de texto para cada token, agrupar por tipo: `CSS.highlights.set('nl-data', new Highlight(...rangos))`; CSS `::highlight(nl-data){background:#d9f0e3;color:#1a7f4b}`, `nl-hora`, `nl-rec`, `nl-dur`, `nl-prio`, `nl-tag`.
  4. Cancelar: un clic non se pode capturar sobre un highlight (non é elemento); detectar posición do cursor (`getSelection()`) dentro dun token e mostrar un «chip» baixo o campo («📅 mar 8 dec ✕»); premer ✕ engade o rango a `ignorados` (gardando o texto do token) e reanaliza. Alternativa tipo Todoist: atallo Backspace inmediatamente despois de recoñecer, ou envolver o fragmento en comiñas «"mañá"» para forzar texto literal.
  5. Fallback se `!('highlights' in CSS)`: técnica overlay (div espello con `<mark>`), ou só a fila de chips.
- A **fila de chips de previsualización** baixo o campo («Tarefa: comprar pan · mañá 17:00 · cada martes · 30 min») é útil en móbil, onde o realce é pequeno, e dá o punto de cancelación accesible.

### Gaps
- Non verifiquei bugs coñecidos de `plaintext-only` + teclados virtuais de Android/iOS (autocorrección e IME poden reescribir o nodo de texto).

## 6. Deseño recomendado: biblioteca vs parser propio, e frases galegas

### Takeaway
Recomendo un **parser galego propio, baseado en regras (lista ordenada de regex)**, que devolva tokens con posicións (para realce/cancelación) e un obxecto estruturado; manter os símbolos actuais (@, ^, !, #) como atallos compatibles. Usar rrule.js só se se quere exportar .ics. Probar o parser cunha batería de frases (táboa abaixo) como test no propio HTML.

### Cited Findings
- Ningunha biblioteca revisada ten galego; chrono es/pt falla na maioría das frases galegas (proba propia, ver sección 2) — [npm chrono-node](https://www.npmjs.com/package/chrono-node)
- chrono permite parsers propios con `pattern`/`extract`, que é esencialmente o mesmo deseño de «regex + extractor» — [chrono README](https://www.npmjs.com/package/chrono-node)
- Convencións de referencia a imitar: datas ambiguas → próxima ocorrencia futura (TickTick); hora soa xa pasada → mañá (Todoist «6pm»); partes do día con horas fixas (Todoist 9/12/19/22) — [TickTick Help](https://help.ticktick.com/articles/7081924556310446080); [Todoist Help](https://www.todoist.com/help/articles/introduction-to-dates-and-time-q7VobO)

### Inferences
**Arquitectura do parser (≈300–500 liñas, sen dependencias)**
1. Normalizar: minúsculas, NFD sen acentos para comparar (pero manter índices do texto orixinal — mapear posicións), espazos múltiples.
2. Lista ordenada de regras `{tipo, re, f(match, ref) → valor}`; probar primeiro as máis longas/específicas (recorrencia > data+hora > data > hora > duración). Cada match marca o rango como consumido para que non se solape.
3. Só aceptar tokens con límite de palabra e, por defecto, preferentemente ao **final** da frase ou separados por espazos (reduce falsos positivos como «chamar a Martes» ou «libro de 1h»); a cancelación manual cubre o resto.
4. Saída: `{titulo, tipo:'tarefa'|'nota'|'evento', data, hora, horaFin, dur, rec, prazo, prio, tags, tokens:[{start,end,tipo}]}`; o título é o texto menos os tokens aceptados, recortando preposicións soltas ao final («para», «o», «ás»).
5. Data de referencia inxectable (`ref = new Date()`) para tests.
6. Compatibilidade: «@mañá», «^5/12», «!!», «#tag», «- nota», «10:00-11:00 texto» seguen funcionando; o @ pasa a ser opcional.

**Vocabulario galego (incluír variantes sen til e castelanismos frecuentes, p. ex. «mañana»→mañá, «lunes»→luns)**
- Días: luns, martes, mércores, xoves, venres, sábado, domingo; abreviaturas lun, mar, mér/mer, xov, ven, sáb/sab, dom. Ollo: «mar» tamén é marzo abreviado e unha palabra común → non aceptar abreviaturas de 3 letras soas sen contexto (dixit/«o»/«este»).
- Meses: xaneiro, febreiro, marzo, abril, maio, xuño, xullo, agosto, setembro, outubro, novembro, decembro (abrev. xan, feb, mar, abr, mai, xuñ, xul, ago, set, out, nov, dec).
- Números en letra (1–12 e 15, 20, 30): un/unha, dous/dúas, tres, catro, cinco, seis, sete, oito, nove, dez, once, doce; «media» (hora).

**Frases a soportar (exemplo → resultado; ref. domingo 6-12-2026)**
| Categoría | Frases | Interpretación |
|---|---|---|
| Relativas | hoxe; mañá; pasado mañá; onte (para notas) | 6/12; 7/12; 8/12; 5/12 |
| Día da semana | o venres; venres; este venres | próximo venres (11/12) |
| Semana seguinte | o luns que vén; o próximo luns; o luns da semana que vén | luns da semana seguinte (14/12) — decidir: «o luns que vén» = próximo luns (7/12) ou o da semana seguinte; en galego coloquial adoita ser o próximo; ofrecer configuración como Todoist |
| Semanas/meses | a semana que vén; o mes que vén; o ano que vén; fin de semana; este fin de semana | luns seguinte; día 1 do mes seguinte (ou mesmo día); 1/1; sábado |
| Desprazamentos | en 3 días; dentro de 3 días; en dúas semanas; daquí a un mes; +3 | data relativa |
| Data absoluta | o 15; o día 15; 15/12; 15-12; 15 de decembro; o 5 de xaneiro de 2027; 15 dec | se xa pasou → ano seguinte |
| Fins | fin de mes; a fin de mes; final de mes | último día do mes |
| Hora | ás 5; ás 17; ás 17:30; ás 5 e media; ás 5 e cuarto; ás 6 menos cuarto; á 1; ás 10h; 17h; 17:30 | «ás 5» sen marca: 5–7 → 17:00 se o contexto é tarefa diúrna; regra simple: 1–7 → PM, 8–12 → AM (configurable) |
| Partes do día | pola mañá; ao mediodía; pola tarde; á tarde; pola noite; esta tarde; esta noite; mañá pola mañá; de madrugada | 9:00; 13:00; 17:00; 17:00; 21:00; hoxe 17:00; hoxe 21:00; mañá 9:00 |
| Hora + período | ás 5 da tarde; ás 9 da mañá; ás 10 da noite | 17:00; 9:00; 22:00 |
| Rango (evento) | de 10 a 11; das 10 ás 11:30; 10-11; 10:00-11:00 | evento con horaFin |
| Duración | 30m; 30 min; 1h; 1h30; 1,5h; hora e media; media hora; durante 2 horas | dur en minutos |
| Hora relativa | en 2 horas; dentro de media hora | agora + N |
| Prazo | para o venres; antes do venres; ata o 15; prazo venres; ^5/12 | prazo (non data de traballo) — «para o venres» é ambiguo; mellor tratar «antes do/ata o» como prazo e «para o» como data |
| Recorrencia básica | cada día; todos os días; a diario; diariamente; cada semana; semanalmente; cada mes; mensualmente; cada ano; anualmente | freq + interval 1 |
| Recorrencia semanal | cada martes; os martes; todos os martes; cada luns e xoves; cada día laborable; de luns a venres; as fins de semana | byDay |
| Intervalos | cada 2 días; cada dúas semanas; cada 3 meses; semana si semana non; cada quince días | interval |
| Mensual | cada día 15; o 1 de cada mes; o último día de cada mes; o primeiro luns de cada mes | byMonthDay / byDay+setPos |
| Anual | cada 6 de xaneiro; todos os anos o 19 de xullo | freq year |
| Dende completado | cada 3 días despois de facela; 3 días despois de completar (equivalente a «every!») | from:'done' |
| Inicio/fin | cada martes dende o 15; cada día ata o 20 de decembro; cada día durante 3 semanas; 10 veces | from/until/count |
| Prioridade | urxente; importante; ! !! !!! | prio |

**Regras de resolución**
- Data sen ano xa pasada → ano seguinte; día da semana igual a hoxe → hoxe (ou próxima semana se a hora xa pasou); hora soa xa pasada → mañá (como Todoist).
- Hora sen data → hoxe (ou mañá se xa pasou) e o elemento pasa a «evento» só se ten rango ou duración; se non, tarefa con hora.
- Recorrencia sen data de inicio → primeira ocorrencia futura que cumpra a regra.
- Mostrar sempre a interpretación en chips antes de gardar; tocar o chip para cancelar ou editar.

### Gaps
- Uso real de «o luns que vén» en galego (próximo luns vs semana seguinte): non atopei fonte lingüística; convén preguntar ao usuario e/ou facelo configurable.
- Non avaliei LLM/APIs de IA (p. ex. TickTick anuncia captura por IA) porque a app debe funcionar offline e sen servidor; quedaría como opción futura.
