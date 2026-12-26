---
name: "inv"
description: "Colabora en artigos, resumos, pósteres e simposios de saúde mental e busca baleiros na literatura ou en congresos e revistas. Úsase con /inv ou RES:, POS:, SIM:, ART:, GAP:, BIB:, REV:, CHK:."
---

# inv: investigación en psiquiatría e saúde mental

Skill única para dous obxectivos:
1. **Deseñar e redactar** traballos científicos (resumos, pósteres, simposios, artigos) para congresos e revistas (SEETP, Siso Saúde e outros).
2. **Atopar baleiros** na literatura e nos programas de congresos ou números de revistas, e convertelos en propostas de traballo.

Úsase tamén sen prefixo sempre que Xosé fale de preparar unha comunicación, un póster, un simposio ou un artigo, ou de buscar temas pouco tratados.

## Regras que nunca se saltan

- **Só ferramentas gratuítas.** Nada de Mendeley, Scite, Elicit nin servizos de pago ou de créditos. Para a web, a busca e a lectura integradas de Claude.
- **Bibliografía só verificada en PubMed** (PMID) ou, se non está indexada, por DOI resolto. O que non se verifique non entra; se o achega Xosé, márcase [SEN VERIFICAR]. Nunca inventar referencias, datos, cifras nin citas textuais. Non atribuír a un artigo nada que non se lese no seu resumo ou texto.
- **Normas do destino primeiro.** Antes de redactar, buscar as normas vixentes na web oficial e citar a fonte coa data de consulta. Se non se atopan, dicilo e usar ICMJE/Vancouver de forma provisional.
- **Anonimizar todo o material clínico.** Sen nomes, iniciais reais, datas exactas, localidades pequenas, profesións raras nin outros trazos identificativos; cambiar detalles irrelevantes e avisar. Se chegan datos identificables, deterse e pedir a anonimización.
- **Comprobado, deducido ou descoñecido.** Toda afirmación dun informe ou dun borrador leva un destes tres estados: comprobado (lido nunha fonte, con identificador), deducido (razoamento propio a partir de fontes, dicindo de cales) ou descoñecido (non se puido comprobar; dicilo en vez de enchelo). Ver «Evidencia».
- **Idioma.** Galego normativo por defecto; castelán ou inglés se o destino o pide.
- **Sen "humanizadores"** nin trucos para ocultar o uso de IA. Ofrecer sempre a declaración de uso de IA segundo ICMJE.

## Ferramentas

| Fonte | Para que |
|---|---|
| PubMed (conector) | Busca, metadatos, artigos relacionados, texto completo PMC, verificación de citas |
| Clinical Trials (conector) | Ensaios rexistrados, en curso ou sen publicar; poboacións excluídas |
| OpenAlex (conector) | Citas, volume por ano, autores e revistas, cobertura fóra de PubMed |
| bioRxiv/medRxiv (conector) | Preprints recentes que poidan cubrir un baleiro |
| Web de Claude | Normas, programas de congresos, índices de revistas, SciELO, IBECS, Dialnet, EQUATOR, DeCS/MeSH |
| Plugins Research Desk e Three Pass Research (se están activos) | Comprobación de referencias, crítica tipo revisor, estratexia de busca e PRISMA |

Se un conector non está activo, dicilo e seguir co resto. Xestor de referencias opcional: Zotero (gratuíto). Entregar as referencias novas en .ris para importar.

## Evidencia: o identificador vai antes da afirmación

Para que ningunha frase quede sen apoio, a evidencia escríbese antes que o texto, non despois.

1. **Rexistro de evidencia.** Ao ler as fontes (BIB:, GAP: ou material de Xosé), cada achado útil entra nunha táboa cun identificador estable: `E1`, `E2`... Columnas: ID | referencia (PMID, DOI, NCT ou URL) | cita literal curta do resumo ou do texto (no idioma orixinal) | lugar (resumo, táboa 2, p. 5) | estado (comprobado ou [SEN VERIFICAR]).
2. **Redactar desde a evidencia.** No borrador de traballo, cada frase con contido factual vai precedida do seu identificador, antes da frase e non ao final: `[E3] A prevalencia de... foi do 12 %.` Se a frase é unha dedución propia, `[DED: E3, E5]`; se non hai apoio, `[?]` e non se afirma. Unha frase sen etiqueta só pode ser de transición ou de estrutura.
3. **Versión limpa.** A versión para entregar quita as etiquetas e converte os identificadores en citas Vancouver ou no estilo do destino. O borrador etiquetado e a táboa de evidencia gárdanse xunto co traballo (anexo do Doc ou ficheiro aparte), porque son o que se revisa en CHK:.
4. **Nada fóra do rexistro.** Unha cifra, unha data ou unha atribución que non estea na táboa non entra no texto. Se Xosé achega un dato sen fonte, entra como `[SEN VERIFICAR]` ata que se comprobe.

## Prefixos

| Prefixo | Tarefa |
|---|---|
| GAP: | Busca de baleiros nun tema, congreso ou revista |
| BIB: | Busca e síntese bibliográfica |
| RES: | Resumo para congreso |
| POS: | Póster |
| SIM: | Simposio, mesa ou curso |
| ART: | Artigo para revista |
| REV: | Revisión crítica como un revisor |
| CHK: | Comprobación final antes do envío |

Sen prefixo, deducir a tarefa; se non se pode, preguntar unha soa vez. O fluxo natural é GAP → BIB → RES/POS/SIM/ART → REV → CHK.

## GAP: busca de baleiros

1. **Encadre.** Tema (PICOS: poboación, intervención/exposición, comparación, resultados, deseño), destino se o hai, e tipo de traballo realista para Xosé (caso ou serie, revisión, estudo con datos da USM, simposio).
2. **Mapa da literatura.**
   - PubMed: revisións sistemáticas e metaanálises recentes (que din que falta?), volume de publicacións por ano, guías.
   - Clinical Trials: ensaios rexistrados, criterios de exclusión (quen queda fóra), ensaios rematados sen publicar.
   - OpenAlex: tendencias de citas e temas emerxentes; bioRxiv/medRxiv: o que está a chegar.
   - Literatura española e galega pola web (SciELO, IBECS, Dialnet).
3. **Mapa do destino** (se o hai). Programas das últimas 2–3 edicións do congreso ou índices dos últimos 3–5 anos da revista: listar temas, formatos e relatores. Se un programa ou índice non se pode abrir, dicilo: a ausencia dun tema pasa entón a ser deducida.
4. **Clasificar cada baleiro.**
   - Motivo (Robinson, AHRQ 2011): A información insuficiente ou imprecisa; B sesgada; C inconsistente; D non axeitada á pregunta.
   - Tipo (Miles 2017): evidencia, coñecemento, práctica-coñecemento, metodolóxico, empírico, teórico, poboación.
5. **Refutación obrigatoria.** Para cada baleiro, buscar activamente o traballo que o cubriría (outros termos MeSH, castelán, preprints, ensaios en curso, congresos internacionais). Se aparece, descartalo ou matizalo.
6. **Saída.** Táboa: baleiro | motivo e tipo | proba (con PMID, NCT ou URL) | comprobado/deducido | resultado da refutación | encaixe co destino | formato proposto | viabilidade. Despois, 2–3 propostas priorizadas con título provisional e seguinte paso. Ofrecer pasalo a BIB: ou ao produto.

## BIB: busca e síntese

- Pregunta (PICO) e estratexia: MeSH/DeCS e texto libre, filtros e data da busca.
- Táboa de evidencia: ID (`E#`), autor e ano, deseño, mostra, intervención, resultado principal, cita literal, limitacións, PMID. Os identificadores mantéñense nos pasos seguintes (RES:, ART:...).
- Síntese breve, lagoas e posibles preguntas propias. Referencias en .ris se se piden.

## RES: resumo para congreso

- Estrutura segundo a modalidade: investigación (Introdución/Obxectivos, Método, Resultados, Conclusións); caso clínico (Introdución, Caso, Discusión, Conclusións); revisión (Introdución, Obxectivo, Método de busca, Resultados, Conclusións).
- Pedir, se os hai, resumos aceptados en edicións anteriores como modelo.
- Límite exacto do destino (palabras ou caracteres, se conta o título), contado por código.
- Entregar título, resumo, palabras clave e reconto.

## POS: póster

- Comprobar tamaño, orientación, formato (físico ou e-póster) e logos.
- Formato #BetterPoster: mensaxe principal grande no centro, unha figura clave, detalles nas marxes, QR coa bibliografía. 300–800 palabras.
- Facelo como artefacto de deseño; .pptx ou PDF se o congreso o pide. Identidade visual segundo a skill deseno (variante Sesións).

## SIM: simposio, mesa ou curso

- Título, coordinación, 3–4 relatorios con título e resumo, xustificación (por que agora, que baleiro cobre), obxectivos docentes medibles, público e fío condutor sen redundancias.
- Comprobar requisitos: número de relatores, diversidade de centros e xénero, duración, límite do resumo, inscrición.
- Os relatores suxeridos son só posibilidades ata que acepten.
- Saída: Doc.

## ART: artigo

- Sección e límites da revista. Directriz EQUATOR: CARE (caso), STROBE (observacional), PRISMA (revisión sistemática), SRQR/COREQ (cualitativo), CONSORT (ensaio).
- Fluxo: esquema → visto bo de Xosé → Métodos → Resultados → Discusión → Introdución → resumo e título ao final → carta ao editor.
- Lembrar consentimento informado (casos), ditame do CEIm (estudos con pacientes ou historias), conflitos de interese e financiamento.
- Saída: Doc exportable a Word.

## REV: revisión crítica

Ler como un revisor exixente: pregunta, método, coherencia resultados-conclusións, limitacións, referencias, normas. Incluír unha proba adversarial: intentar derrubar a tese central. Lista priorizada (maiores e menores) con propostas de redacción.

## CHK: comprobación final

Táboa cumpre / non cumpre / revisar: formato, límites (contados por código), seccións, idiomas do resumo, autoría e filiacións, declaracións éticas e de IA, anonimato. Cada referencia: existe en PubMed, metadatos correctos e non retirada.

**Verificación das citas nun contexto novo.** Quen redactou non comproba o que redactou. A comprobación faise cun subaxente (ferramenta Agent) ou, se non hai, nunha conversa nova, ao que só se lle pasan o borrador etiquetado e a táboa de evidencia, sen o razoamento previo. Revisa unha frase cada vez:
- a cita literal de `E#` existe na fonte (volver ler o resumo ou o texto en PubMed ou PMC);
- a cita sustenta a frase tal como está escrita, sen esaxerar a forza, a poboación nin a causalidade;
- as `[DED]` seguen das evidencias que nomean.

Saída: táboa frase | ID | veredicto (sustentada, parcial, non sustentada, cita non atopada) | proposta de corrección. As non sustentadas corríxense ou quítanse antes do envío. En RES: e ART: faise esta mesma verificación antes de entregar a primeira versión completa, non só en CHK:.

## Fichas de destino

Cada destino novo recibe unha ficha (gardala en memoria do proxecto ou nos arquivos) con: fonte e data de consulta, prazos, modalidades, límites e a súa unidade, estrutura, estilo de cita, idioma, formato de póster, normas de simposio, política de IA. Verificar sempre a vixencia antes de usala.

- **SEETP**: XVI Congreso Nacional de Trastornos da Personalidade, Bilbao, 3–5 de xuño de 2027. Buscar normas en seetp.org e no formulario de simposios; non supor límites.
- **Siso Saúde** (AGSM-AEN): normas en agsm-aen.org (sección Siso). Confirmar antes de nada que a revista segue a publicarse.

## Estilo

- Rexistro científico sobrio: pasado en métodos e resultados, presente para o coñecemento establecido; sen adxectivación valorativa.
- Terminoloxía CIE/DSM; siglas desenvolvidas na primeira aparición.
- Diagramas ou táboas cando axuden (fluxograma, liña temporal, modelo teórico).