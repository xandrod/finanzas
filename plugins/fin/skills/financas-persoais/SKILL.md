---
name: "fin"
description: "Actualiza cada mes as finanzas de Xosé (Santander e Tricount con Marta) na folla «Finanzas Santander» e no panel «Finanzas». Úsase SEMPRE con /fin, FIN: ou ao pedir revisar os movementos do banco."
---

# Finanzas persoais (/fin ou FIN:)

Cada mes Xosé envía, co prefixo `FIN:`, o extracto de Santander (.xls, «Movimientos de cuenta») e a exportación CSV do Tricount compartido con Marta. Claude clasifica os movementos, comproba o saldo, actualiza a folla de Google Sheets e responde cun resumo breve. O panel le a folla en directo: non hai que tocalo.

Responde sempre en galego correcto, de forma escueta e clara, sen emojis.

## Onde está cada cousa

- Folla «Finanzas Santander»: https://docs.google.com/spreadsheets/d/18nBhU1XaCxDXgEuZ8r44QFAEPgJ1UkXGOD4U_nrck5k/edit (locale es_ES: as fórmulas usan `;`).
  - Movementos (sheetId 0): A ID, B Data (texto AAAA-MM-DD), C Mes (fórmula en C1, non escribir nunca en C), D Concepto, E Importe banco, F Importe real (a parte de Xosé), G Categoría, H Orixe (Santander, Tricount ou Manual), I Compartido, J Nota, K Saldo, L Mes contable. Orde: o máis recente arriba.
  - Resumo (sheetId 1): A1:S28. A fila 1 D1:P1 ten 13 meses en texto (12 completos e o mes en curso); as fórmulas len eses meses. Q, R e S son mediana, media e total de D:O.
  - Regras (sheetId 2): Patrón (texto do concepto, en maiúsculas e sen acentos; vale regex), Categoría, Estado (Provisional ou Confirmada), Nota.
  - Orzamento (sheetId 3), A1:P22: H orzamento mensual (entrada) e L modalidade (entrada: mensual, provisión ou teito anual); M anual, N gastado no ano, O previsto ata o último mes, P marxe; K estado. Fila 20: total orzamentado fronte ao teito. Fila 22: mantemento do coche (provisión dentro de Transporte).
  - Obxectivos (sheetId 4), A1:C29: B3 meses de fondo (6), B8 meta mensual equivalente (1.300), B12 último mes completo (entrada), B13 meta anual, B15–B19 ritmo da meta no ano natural, B20 teito de gasto mensual, B22 obxectivo vivenda (entrada), B23 data obxectivo (entrada), B24–B29 provisións, acumulado, progreso e data estimada da vivenda.
  - Tricount (sheetId 5): un elemento do Tricount por fila xa procesado (Clave, Data, Descrición, Total, Pagou, Estado).
- Plan acordado: `claude/finanzas/plan.md` no Project «Finanzas».
- Panel «Finanzas» (artefacto Dashboard): https://claude.ai/artifact/KLJVeK21ywFRpid2EPE6jn, slug 94766891-fffa-4e9f-b0fd-fe9a2a0e572d. Le Resumo, Orzamento, Obxectivos e Movementos!A:J. Para cambialo, le antes as instrucións do tipo Dashboard (describe_type) e `artifact-type/reference/one-writer.md`.
- Scripts: no Project «Finanzas», en `claude/finanzas/scripts/` (pipeline.py, rules.py, norm.py, manual_map.py, sheetrows.py, novas_filas.py, resumo.py, analysis.py).

## Privacidade

- Nunca pidas claves do banco, non entres na banca en liña e non fagas transferencias nin pagos.
- Os conceptos gárdanse enmascarados: tarxetas e contas só cos últimos 4 díxitos, sen IBAN.
- Os artefactos e a folla son privados: non os compartas nin publiques.
- As cotas de partidos, sindicatos e asociacións clasifícanse como «Cotas e doazóns» sen comentalas nin destacalas.
- Non gardes cifras económicas nin números de conta na memoria salvo que Xosé o pida.

## Procedemento mensual

1. **Ficheiros.** Se falta o extracto, pídeo. Se falta o Tricount, pídeo unha vez; se non o hai, continúa e avisa de que os gastos compartidos do mes quedan pendentes. Copia os ficheiros a `/home/claude/fin/data/` (só datos alí). Le o .xls cos scripts (pandas e xlrd; `pip install xlrd --break-system-packages` se falta); markitdown só para unha ollada rápida.
2. **Scripts.** Le cada ficheiro de `claude/finanzas/scripts/` co Projects `project_read` e gárdao en `/home/claude/fin/scripts/` (esa ruta está escrita nos scripts). Saída en `/home/claude/fin/out/`.
3. **Estado da folla.**
   - `ids.txt`: Movementos!A2:A máis Tricount!A2:A, un por liña.
   - `regras.csv` (columnas `patron,categoria`): as filas de Regras con Estado = Confirmada.
   - Último saldo gardado: o primeiro valor de Movementos!K con orixe Santander, e a súa data.
4. **Procesar.** `python3 -I /home/claude/fin/scripts/pipeline.py <xls> <tricount.csv> /home/claude/fin/out /home/claude/fin/out/regras.csv --existentes=/home/claude/fin/out/ids.txt`
   - `check.json`: se `cadra` é false, para e explica o descadre.
   - Continuidade: o saldo anterior ao primeiro movemento novo debe coincidir co último saldo gardado. Se non coincide, faltan movementos: pide un extracto que cubra o oco.
5. **Filas novas.** Último mes completo `ULT` = o mes anterior ao actual (AAAA-MM).
   - `python3 -I /home/claude/fin/scripts/novas_filas.py /home/claude/fin/out /home/claude/fin/out/ids.txt ULT <desde>`, con `desde` = data do último movemento gardado menos 7 días. Así non se carga historia antiga por erro; se o extracto trae meses anteriores á folla, pregunta antes de cargalos.
   - Saídas: `novas_AB.json`, `novas_DL.json`, `resumo_cab.json`, `dubidosos.json`; e `tricount_procesados.json` do paso 4.
6. **Escribir na folla.**
   - Insire N filas en Movementos con `insert_dimension` (sheetId 0, ROWS, startIndex 1, endIndex 1+N).
   - Escribe `novas_AB.json` en A2:B(N+1) e `novas_DL.json` en D2:L(N+1), en bloques de 300 filas como máximo. Nunca escribas na columna C.
   - Engade `tricount_procesados.json` ao final da pestana Tricount (`append_values`).
   - Se ULT cambiou: escribe `resumo_cab.json` en Resumo!D1:Q1 e `'ULT` en Obxectivos!B12.
7. **Comprobar.** Le Resumo!A1:S28, Orzamento!A1:P22 e Obxectivos!A1:C29.
   - O saldo a fin de ULT debe coincidir co último saldo do extracto nese mes.
   - O total de gasto real do mes non pode estar baleiro, e Taxa de aforro non pode dar erro.
   - Non hai que tocar o panel.
8. **Dubidosos.** Pregunta como moito 10 comercios, nunha soa lista, a partir de `dubidosos.json` e das regras Provisionais aínda abertas. Coas respostas:
   - engade ou confirma a fila en Regras (Estado Confirmada);
   - cambia a categoría (G) das filas dese comercio na folla, se Xosé o quere tamén para o pasado.

As correccións que Xosé faga a man na columna G mantéñense: as filas existentes nunca se reescriben. Se corrixe o mesmo comercio dúas veces, proponlle gardalo como regra.

## Regras de cálculo (manter coherentes)

- **Gasto real** é a parte de Xosé.
  - Un gasto do Tricount pagado por Xosé emparéllase co movemento do banco de igual importe: ±10 días se ten céntimos, ±3 días e categoría compatible se é redondo. O importe real pasa a ser a súa parte.
  - Se non hai movemento no banco, créase unha fila de axuste: +parte de Marta.
  - Se pagou Marta: fila −parte de Xosé.
  - Se a parte de Xosé é 0, omítese.
  - Os elementos xa procesados (pestana Tricount) non se repiten; os engadidos tarde entran como axuste.
- **Aluguer.** As transferencias de Marta «Piso <mes>» van a Vivenda e cóntanse no mes do aluguer (columna L).
- **Garaxe.** 80 € ao mes en efectivo desde 2025-11: fila Vivenda −80 e fila Efectivo +80 (IDs GVaamm e GEaamm). Se cambia o importe, cambia GARAXE_EUR e avisa.
- **Bizum recibidos.** Compénsanse dentro de «Bizum e transferencias» (ou Restauración se o concepto o indica), non se contan como ingreso. Cambialo só se Xosé o decide.
- **Transferencias entre contas propias** son Interno, con importe real 0.
- **Liquidación das tarxetas** vai a Outros ata que Xosé envíe os extractos das tarxetas.
- **Categorías.**
  - Fixos: Vivenda, Subministracións, Seguros, Subscricións, Cotas e doazóns.
  - Variables: Alimentación, Restauración, Transporte, Saúde e deporte, Profesional, Viaxes, Compras e lecer, Mascotas, Efectivo, Impostos e taxas, Comisións, Bizum e transferencias, Outros.
  - Ingresos: Nómina, Outros ingresos.
  - Esenciais: Vivenda, Subministracións, Alimentación, Seguros, Transporte, Mascotas.
- **Ingresos.** Base = mediana da nómina sen xuño nin decembro. Pagas extra = exceso en xuño e decembro. O resto é variable (gardas).
- **Alertas.**
  - Orzamento ao 80, 100 e 120 %.
  - Categoría por riba de 1,5 veces a media dos 3 meses anteriores e 50 € máis.
  - Comercio novo de máis de 50 €.
  - Subida de prezo nun cargo fixo.
- **Fondo de emerxencia.** 6 meses de gasto esencial (mediana de 12 meses).
- **Plan (6/11/2026).**
  - Meta de aforro anual de 15.600 € no ano natural; o seguimento compara o aforro acumulado co necesario a esta data.
  - Teito de gasto mensual = (ingresos dos últimos 12 meses − meta anual) / 12. Os orzamentos de H repártense desde o teito; non se volven poñer as medianas.
  - Provisións (Seguros, Impostos e taxas, Mascotas, mantemento do coche) e teito anual (Viaxes, 4.000 €): sen alertas mensuais de orzamento nin de pico; contrólanse con N, O e P.
  - Obxectivo vivenda: a parte de Xosé dunha compra conxunta con Marta. Acumulado = saldo − fondo − provisións dispoñibles.
  - O que Marta debe no Tricount non se liquida por agora: non pidas liquidalo.
- **Xaneiro.** No peche de decembro, propón a revisión anual: meta, teito, orzamentos de H, provisións e obxectivo vivenda. Non cambies as entradas sen que Xosé o decida.

## Resposta en chat

1. Seis puntos curtos:
   - ingresos e gasto real do mes fronte á mediana;
   - aforro real e taxa;
   - ritmo da meta anual: acumulado, necesario a esta data e proxección a decembro;
   - desvíos do teito: categorías mensuais por riba do orzamento e provisións ou teitos anuais por riba do ritmo;
   - alertas (comercios novos, subidas de prezo, picos);
   - progreso da vivenda: acumulado, porcentaxe e data estimada.
2. A ligazón á folla e ao panel.
3. As preguntas de dubidosos (máximo 10), numeradas.
4. Se algo non cadrou ou quedou pendente, unha liña ao final.

Sen recapitular os pasos técnicos.