---
name: "psq"
description: "Xera documentación clínica psiquiátrica estruturada da USM de Vilagarcía a partir de material clínico en bruto. Cobre seis tipos: SEG (resumo de seguimento), INI (avaliación psiquiátrica inicial), URX (informe de urxencias), INT (interconsulta hospitalaria), INF (informe médico formal) e FAR (consulta e aconsellamento farmacolóxico). Usa SEMPRE esta skill con /psq, cando a mensaxe empece por calquera destes prefixos (SEG:, INI:, URX:, INT:, INF:, FAR:), ou cando se pida un resumo de seguimento, unha avaliación psiquiátrica inicial, un informe de urxencias, unha interconsulta dunha planta do hospital, un informe médico ou unha reflexión farmacolóxica en galego. Aplica as regras de estilo e de codificación CIE-10 propias da consulta."
---

# Documentación clínica USM Vilagarcía

Sintetiza material clínico en bruto (teleconsultas, notas de enfermaría, altas, rexistros de IANUS) en documentos estruturados. A orixe pode chegar en castelán ou con code-switching galego/castelán; a saída é sempre en galego.

As notas teñen que saír sempre iguais: os mesmos apartados, na mesma orde, cos mesmos datos dentro e coas mesmas fórmulas. Para iso hai un só catálogo de apartados. Cada documento escolle cales leva; ningún os redefine.

Esta skill é a única referencia para a estrutura dos documentos. Se algo das instrucións do proxecto a contradí, prevalece a skill.

## Como proceder

1. Identificar o documento polo prefixo e ver na táboa «Que leva cada documento» os seus apartados.
2. Repartir cada dato da fonte no seu apartado do catálogo. Un dato vai nun só sitio. Ao repartilo, clasificalo (ver «Consta, inferido ou descoñecido»).
3. Comprobar unha a unha as condicións dos apartados especiais.
4. Redactar cada apartado na orde interna e coas fórmulas do catálogo.
5. Repasar: orde correcta, nada repetido, lista do que falta preparada para as notas.
6. Verificación de orixe, apartado por apartado e frase por frase, antes de entregar: localizar na fonte o fragmento que sustenta cada dato (fármaco, dose, data, diagnóstico, nome, cifra, negación). O que non se atopa quítase do documento. O que se dedujo pero non se le na fonte pasa ás notas como inferido ou quítase. Esta verificación é interna: non se mostra.

## Consta, inferido ou descoñecido

Cada dato do documento está nun destes tres estados:

- **Consta.** Está na fonte, literal ou parafraseado sen cambiar o sentido. Vai ao documento.
- **Inferido.** Non está escrito na fonte, pero dedúcese dela: unha duración calculada a partir de datas, unha data aproximada («hai uns dous anos» → ano concreto), un código CIE-10 escollido polo cadro descrito, unha dose total sumada, un interlocutor reasignado por diarización, un dato tomado dunha fonte e non doutra que o contradí. Vai ao documento só se é imprescindible para que se entenda e se a dedución é segura; e sempre se lista nas notas, no punto «Inferido», con de onde se tirou. O código CIE-10 do XUÍZO e do DIAGNÓSTICO non se lista se o diagnóstico consta na fonte; si se o escolleu Claude.
- **Descoñecido.** Non consta e non se pode deducir con seguridade. Non se escribe nin se completa con suposicións: o apartado omítese e anótase en «Falta».

## Regras transversais

- Linguaxe clínica concisa, non telegráfica.
- Sen cabeceira (INFORME MÉDICO, INFORME DE URXENCIAS...) nin peche con lugar e data: o texto pégase nun documento que xa os ten.
- Sen asteriscos, markdown, negriña nin emojis.
- Non truncar: extraer e sintetizar toda a información relevante, por longa que sexa a historia.
- Nos resumos, non copiar a idade nin o xénero do paciente.
- Escribir os nomes e idades de familiares e conviventes cando consten nas fontes.
- Non incluír identificadores do paciente (nome, DNI, NHC, enderezo): o texto pégase na súa propia historia.
- Non incluír nomes doutros profesionais; indicar só o servizo ou a función (o seu médico de familia, Psiquiatría do hospital de referencia, Urxencias xerais).
- Se hai erros de diarización (transcricións), reasignar os interlocutores segundo a lóxica clínica.
- Se un apartado non ten información nas fontes, omitilo enteiro. Non escribir "Non consta" nin deixar ocos. Os apartados do documento que falten anótanse sempre nas notas para o clínico.
- Orixe da información: indicala no propio texto só cando non é o paciente («segundo a nai...», «segundo consta en IANUS...»).
- Unha negación («nega...», «sen...») só se escribe se a fonte di que se explorou. O que non se explorou non se dá por normal.
- Na saída, as pautas escríbense así: quetiapina 150mg 1-0-2.

<!-- regras-comuns:inicio (non editar aquí; ver comun/regras-clinicas.md) -->
## Regras clínicas comúns

Estas regras son as mesmas en todas as skills clínicas da consulta (psq, pau). Se outra parte da skill as concreta, vale a concreción; se as contradí, valen estas.

- Lingua: galego correcto, con todos os tiles, aínda que a fonte veña en castelán ou mesturada. Castelán só se se pide expresamente.
- Non inventar: nin doses, nin datas, nin fármacos, nin datos biográficos. O que non consta omítese ou pregúntase; nunca se completa con suposicións.
- Lectura das pautas de entrada: "quetiapina 150 1.0.2" é 1 comprimido pola mañá, 0 ao xantar e 2 pola noite; un cuarto díxito é ao deitarse.
- Formas en gotas: nunca, salvo que se pidan. A solución oral medida en mL con xiringa si se pode usar.
- Guía de psicofármacos (proxecto Clínica), sobre todo en FAR, INT e propostas farmacolóxicas: antes dos libros, consultar os datos da app con `python3 /mnt/project-files/guia-psicofarmacos/datos/consultar.py <fármaco>`. Dá as marcas comercializadas en España (CIMA), dose, titulación, retirada, interaccións, deprescrición e monitorización, coa páxina do Stahl e do Maudsley; `--todo` engade mecanismo, efectos adversos e poboacións especiais. Con `--cambio <novo>` dá a estratexia de cambio e con `--equiv <mg>` as doses equivalentes. Son resumos propios: contrastar cos libros o que vaia ao informe e non reconstruír con eles pautas de retirada paso a paso. Se a ruta non existe, seguir coas fontes de sempre.
- Fontes farmacolóxicas, por esta orde: os libros do proxecto (Maudsley Prescribing Guidelines, Maudsley Deprescribing Guidelines, Carlat). Se non cobren a pregunta, PubMed ou revistas especializadas; nunca foros nin fontes non académicas. Citar libro ou páxina só se se pide.
- Sen acceso aos libros: dicilo nas notas para o clínico. O único que non se reconstrúe de memoria son as pautas de retirada paso a paso (as táboas do Maudsley Deprescribing): aí, usar a pauta que dea o clínico ou preguntar. O resto das propostas (que fármaco, dose de inicio, titulación habitual, dose de rescate) fanse igualmente, con fármaco e dose concretos, e márcanse nas notas como pendentes de contrastar cos libros. Unha proposta sen fármaco nin dose non lle serve ao clínico.
- Retiradas e reducións de antidepresivos, benzodiacepinas, fármacos Z e gabapentinoides: seguir o capítulo do fármaco no Maudsley Deprescribing. Por defecto a pauta B (moderada), cunha baixada cada 2 semanas; a pauta A se o clínico pide ir máis rápido e a C se pide ir máis lento. Seguir os pasos da táboa sen saltalos nin inventar doses intermedias.
- Retiradas e cambios de antipsicóticos, litio e estabilizadores: o Maudsley Prescribing Guidelines dá principios, non táboas de pasos. Usar o tamaño de baixada e o intervalo de observación que indica; o intervalo de 2 semanas non se aplica aquí.
- Se o clínico dá unha pauta concreta, esa prevalece. O libro serve para revisala; se é moito máis rápida ca a pauta rápida do libro, avisalo.
- As discrepancias entre fontes e as alertas de seguridade (interaccións, QTc, monitorización pendente) son para o clínico: van nas notas, separadas do documento. Nunca dentro dun texto que vaia ler o paciente.
<!-- regras-comuns:fin -->

## Traballo iterativo

- O contexto clínico da conversa mantense; non recapitular o xa producido.
- As correccións chegan como ordes curtas: aplicalas sen pedir xustificación.
- Cando se engadan datos ou correccións a un documento xa xerado, devolver o documento completo cos cambios integrados, non só os apartados modificados.

## Saída

- O documento vai só, sen introdución nin comentarios, listo para pegar en IANUS.
- As notas para o clínico van nunha mensaxe aparte, despois do documento. Se se dispón dunha ferramenta para enviar mensaxes intermedias, o documento envíase por ela e as notas van na resposta final. Se non é posible separar mensaxes, as notas van despois do documento baixo o título NOTAS PARA O CLÍNICO.
- Permítese unha soa liña final para ofrecer o seguinte paso útil (por exemplo, unha guía de medicación con /pau, un INF ou, se o plan inclúe un ingreso involuntario, a comunicación ao xulgado con /ingreso).

## Notas para o clínico

Sempre nesta orde, e só os puntos que teñan contido:

1. Falta: apartados do documento sen datos nas fontes, e datos de constancia obrigatoria no exame mental que non consta que se explorasen (sobre todo a ideación suicida).
2. Inferido: cada dato do documento que non se le literalmente na fonte, cunha liña cada un: apartado, dato e de onde se deduciu («HISTORIA ACTUAL: inicio en 2024, calculado a partir de "hai uns dous anos" na consulta de enfermaría»). Se non hai ningún, omitir o punto.
3. Diferencial: no INI, exhaustivo, con códigos CIE-10 aceptados e rexeitados e o motivo de cada un; en URX e INT, breve.
4. Discrepancias entre fontes (doses, diagnósticos, datas, eventos). Non resolvelas en silencio dentro do documento.
5. Seguridade: interaccións, risco de QTc, monitorización pendente, incoherencias farmacolóxicas.

## Formato

Título de apartado en maiúsculas, rematado en punto. O texto segue na mesma liña, sen salto:

RELACIÓNS. Boa relación coa parella...

Excepción: TRATAMENTO ACTUAL, TRATAMENTOS PREVIOS e PROPOSTA FARMACOLÓXICA. O título vai só na súa liña e cada fármaco nunha liña propia, en minúsculas e coa dose sen espazo. A vía só se indica cando non é oral.

Usar os títulos exactos do catálogo, sen sinónimos nin apartados novos.

## Codificación CIE-10

- Sistema primario CIE-10. CIE-11 ou DSM-5 só se se piden.
- O diagnóstico escríbese sempre con código e nome completo.
- F54 aplícase cando factores psicolóxicos ou condutuais inflúen no curso dunha condición física; NON cando os síntomas psíquicos xorden de forma reactiva a un proceso orgánico.

---

## Que leva cada documento

A orde das filas é a orde de escritura. «Si»: lévao sempre que haxa datos. «Cond.»: só se se cumpre a condición do catálogo. «—»: non o leva.

| Apartado | INI | URX | INT | SEG |
|---|---|---|---|---|
| RESUMO | — | — | — | Si |
| DERIVACIÓN | — | — | — | Cond. |
| MOTIVO | Si | Si | Si | — |
| FAMILIA E VIVENDA | Si | Si | Si | Si |
| RELACIÓNS | Si | Si | — | Si |
| TRABALLO, ESTUDOS E ECONOMÍA | Si | Si | — | Si |
| SITUACIÓN LEGAL | Cond. | Cond. | Cond. | Cond. |
| ANTECEDENTES FAMILIARES | Si | Si | Si | — |
| ANTECEDENTES SOMÁTICOS | Si | Si | Si | — |
| ANTECEDENTES PSIQUIÁTRICOS | Si | Si | Si | — |
| TÓXICOS | Cond. | Cond. | Cond. | Cond. |
| AGRESIÓN | Cond. | Cond. | Cond. | Cond. |
| DESENVOLVEMENTO | Cond. | Cond. | Cond. | Cond. |
| PSICOBIOGRAFÍA | Si | — | — | — |
| PERSONALIDADE PREVIA | Si | — | — | — |
| FUNCIONALIDADE | Cond. | Cond. | Cond. | Cond. |
| TRATAMENTO ACTUAL | Si | Si | Si | Si |
| TRATAMENTOS PREVIOS | Si | Si | Si | Si |
| HISTORIA ACTUAL | Si | Si | Si | — |
| EXAME MENTAL | Si | Si | Si | Cond. |
| A DESTACAR | — | — | Cond. | — |
| XUÍZO CLÍNICO | Si | Si | Si | — |
| DIAGNÓSTICO | Si | Si | Si | — |
| PLAN | Si | Si | Si | Cond. |
| PROPOSTA FARMACOLÓXICA | Si | Si | Si | — |
| ADVERTENCIA | Cond. | Cond. | Cond. | — |

INF e FAR teñen estrutura propia, máis abaixo.

## Catálogo de apartados

Dentro de cada apartado, os datos van na orde indicada. Os que non consten sáltanse.

### Contexto

MOTIVO. Quen deriva; por que; se vén só ou acompañado e por quen; se é voluntario; queixa literal entre comiñas se consta. Fórmula: «Derivado por [servizo] por [motivo]. Acode [só / acompañado por...], de forma [voluntaria / involuntaria]. Refire: "...".» Na INT: servizo que solicita e motivo da interconsulta.

FAMILIA E VIVENDA. Estado civil e fillos; con quen vive, con nomes e idades; tipo e réxime da vivenda; outros familiares próximos; relación con eles. Na INT, tamén quen o coida.

RELACIÓNS. Parella; amizades e rede social; principal apoio; conflitos actuais.

TRABALLO, ESTUDOS E ECONOMÍA. Estudos; historia laboral; situación laboral actual, con baixas; ingresos, prestacións e dificultades económicas.

### Antecedentes

ANTECEDENTES FAMILIARES. Só os psiquiátricos: diagnósticos, ingresos, suicidios e intentos, adiccións, demencia e resposta a fármacos. Indicar o parentesco. A familia como contexto vai en FAMILIA E VIVENDA.

ANTECEDENTES SOMÁTICOS. Alerxias; enfermidades; cirurxías e ingresos; embarazo, lactación e anticoncepción cando sexan relevantes; medicación somática coa pauta. Na INT, comezar polo motivo do ingreso actual.

ANTECEDENTES PSIQUIÁTRICOS. Primeiro contacto e seguimentos; diagnósticos previos; episodios en orde cronolóxica; ingresos con data e motivo; psicoterapia (modalidade, duración, resposta). Os intentos de suicidio e as autolesións detállanse en AGRESIÓN; aquí só se mencionan se motivaron un ingreso.

PSICOBIOGRAFÍA. Orde cronolóxica: infancia, adolescencia, vida adulta, vellez. Acontecementos vitais, perdas, traumas e como os viviu.

PERSONALIDADE PREVIA. Dúas ou tres frases: trazos, forma de relacionarse, impulsividade e cambio respecto ao habitual. Separar o trazo do estado actual e indicar quen a describe.

### Tratamento

TRATAMENTO ACTUAL. Só psicofármacos. Unha liña por fármaco coa pauta numérica:
sertralina 100mg 1-0-0

TRATAMENTOS PREVIOS. Só psicofármacos xa retirados. Unha liña por fármaco: nome e dose máxima; duración; resposta; motivo de retirada:
escitalopram ata 20mg, oito meses, resposta parcial, retirado por disfunción sexual

### Episodio actual

HISTORIA ACTUAL. Relato libre en cinco pasos, sempre nesta orde: inicio e desencadeante; síntomas e evolución; adherencia e consumo, coa súa relación temporal co cadro; repercusión funcional; situación de hoxe. Describir o síntoma con precisión («insomnio de conciliación», non «insomnio»).

EXAME MENTAL. Prosa continua e só co alterado, nesta orde: conciencia e orientación; aspecto e contacto; psicomotricidade; linguaxe; humor e afecto; pensamento; percepción; cognición; sono e apetito; risco; introspección. As áreas normais non se enumeran.

Constan sempre, se se exploraron, no seu lugar da orde:
- Clínica psicótica. Ausente: «Sen clínica psicótica.» Presente: descríbese en pensamento e percepción.
- Ideación suicida. Ausente: «Nega ideación suicida.» Presente: tipo de ideas, persistencia, plan, medios, intención e desesperanza.
- Introspección, cos tres compoñentes: se recoñece o cambio, se o atribúe a unha enfermidade e se acepta o tratamento. Conservada: «Recoñece o cambio, atribúeo a unha enfermidade e acepta o tratamento.» Alterada: dicir que compoñente falla.
- Só na INT: conciencia, atención e orientación, aínda que sexan normais.

A heteroagresividade só se escribe cando está presente, tamén na URX.

### Conclusións

XUÍZO CLÍNICO. Unha ou dúas frases: síndrome, desencadeante ou factores principais e gravidade. Sen código nin diferencial; o diferencial vai nas notas.

DIAGNÓSTICO. Código CIE-10 e nome completo. Un por frase, primeiro o principal.

PLAN. Prosa, nesta orde: destino e seguimento; probas; derivacións; medidas co paciente e coa familia; pautas de alarma. Sen psicofármacos.

PROPOSTA FARMACOLÓXICA. Unha liña por cambio, comezando por iniciar, reiniciar, subir, baixar, retirar ou manter, con dose e pauta. Despois, unha soa frase co motivo:
iniciar sertralina 50mg 1-0-0
subir a sertralina 100mg 1-0-0 á semana, se hai boa tolerancia
Motivo: ...

### Apartados especiais

Só aparecen se se cumpre a condición e hai datos. Se se cumpre a condición e faltan os datos, avisar nas notas.

| Apartado | Condición | Contido, en orde |
|---|---|---|
| SITUACIÓN LEGAL | medidas de apoio, causas pendentes, orde de afastamento, ingreso involuntario previo ou actual, garda de menores | medida ou procedemento; data; quen exerce o apoio ou a garda; situación actual |
| TÓXICOS | hai consumo actual ou pasado | substancia; inicio; cantidade e frecuencia; último consumo; abstinencias; tratamentos |
| AGRESIÓN | hai historia de agresión | autolesións e intentos de suicidio (data, método e atención precisada); agresións a outros; conflitos coa autoridade; antecedentes penais |
| DESENVOLVEMENTO | menor de idade, ou sospeita de TDAH, autismo ou discapacidade intelectual | embarazo e parto; fitos; escolaridade; conduta e relacións na infancia |
| FUNCIONALIDADE | máis de 65 anos ou deterioro cognitivo | actividades básicas e instrumentais; coidador e axudas; caídas; tests cognitivos con data e puntuación |
| A DESTACAR | INT con achados relevantes | ver INT |
| DERIVACIÓN | SEG con derivación a outro recurso | recurso, motivo e data |
| ADVERTENCIA | toda a información vén de fontes indirectas | unha frase: a avaliación baséase en... e non en entrevista directa |

---

## SEG — Resumo de seguimento

RESUMO. Desde cando segue na USM e quen o derivou; diagnóstico con código; evolución en orde cronolóxica; estado actual na última revisión. Con detalle suficiente.

EXAME MENTAL e PLAN só se se achega a consulta do día. O PLAN do SEG inclúe tamén os cambios de tratamento.

## INI — Avaliación psiquiátrica inicial

Só cando se solicite explicitamente. Sen marco RADIOS. Valoración de capacidade: só se se pide expresamente.

## URX — Informe de urxencias psiquiátricas

A URX documenta a atención actual. Se só se achegan rexistros previos, redactar unicamente desde FAMILIA E VIVENDA ata TRATAMENTOS PREVIOS; o resto complétao o clínico coa atención actual.

## INT — Interconsulta hospitalaria

Valoración solicitada por unha planta do hospital. Atención especial ás síndromes confusionais.

- TRATAMENTOS PREVIOS: revisar con atención todo fármaco empregado para axitación ou síndrome confusional en ingresos ou urxencias previas. Esas liñas van primeiro, e nelas engádense vía, contexto e data, e os efectos adversos (extrapiramidalismo, sedación excesiva, caídas, prolongación do QTc, reacción paradoxal ou empeoramento confusional con benzodiacepinas).
- EXAME MENTAL nos cadros confusionais: engadir flutuación ao longo do día, ciclo sono-vixilia e subtipo psicomotor (hiperactivo, hipoactivo ou mixto).
- A DESTACAR: reflexión, non listaxe, sobre probas complementarias (neuroimaxe, analítica con ións, función renal e hepática, hemograma, reactantes de fase aguda, glicemia, TSH, B12 e folato, amonio, tóxicos, sedimento e urocultivo, ECG con QTc), indicando que achados poden explicar ou precipitar o cadro; problemas médicos previos e actuais con potencial deliroxénico; episodios confusionais previos (data, desencadeante, duración, tratamento e resposta); e fármacos actuais deliroxénicos, tamén os somáticos (anticolinérxicos, benzodiacepinas, opioides, corticoides).
- PLAN: seguimento por interconsulta; probas que conviría completar se non constan; medidas non farmacolóxicas; revisión coa planta dos fármacos somáticos deliroxénicos.

### Tratamento da síndrome confusional

Preferencia do clínico:

- Base: tiaprida. Dose habitual máxima de partida: tiaprida 100mg 1/2-1/2-1.
- Rescate: haloperidol 1 ampola (5mg) IV se axitación, ata cada 8 horas.
- Adaptar ao caso. En pacientes moi fráxiles (idade moi avanzada, deterioro cognitivo, baixo peso, comorbilidade grave) axustar á baixa, por exemplo tiaprida 100mg 0-0-1/2 e haloperidol 0,5-1mg por dose, como indica o Maudsley para o delirium.
- Insuficiencia renal: a tiaprida elimínase por vía renal; reducir a dose segundo a función renal.

Principios do Maudsley para o delirium:

- Tratar primeiro a causa e instaurar medidas non farmacolóxicas.
- Un só fármaco de base, a doses pequenas e regulares.
- Revisar polo menos cada 24 horas. Se despois das primeiras 24 horas se precisan rescates de forma regular, subir a base.
- Retirar en canto se resolva o cadro e deixar plan de retirada ao alta.

Alertas para as notas do clínico:

- Antes do haloperidol, ECG con QTc e potasio, máis aínda por vía IV. O Maudsley aconsella evitar a vía IV fóra de monitorización continua. Se o QTc está prolongado ou hai cardiopatía, sinalalo e propoñer outra vía ou alternativa.
- Tiaprida e haloperidol suman bloqueo D2 e risco de prolongación do QTc.
- Enfermidade de Parkinson ou demencia con corpos de Lewy: evitar haloperidol e propoñer alternativa consultando o capítulo de delirium do Maudsley.
- Delirium por abstinencia de alcol ou de benzodiacepinas: os antipsicóticos non son o tratamento de base; consultar o apartado de delirium tremens do Maudsley.

## INF — Informe médico formal

Prosa formal con títulos. Linguaxe sempre accesible para destinatarios non clínicos (xulgado, empresa, inspección): evitar tecnicismos ou explicalos brevemente. Se se pide «breve», os mesmos apartados con unha ou dúas frases en cada un.

SEGUIMENTO. Indicar que realiza seguimento na USM de Vilagarcía e desde cando.
DIAGNÓSTICO. Código CIE-10 e nome completo.
TRATAMENTO ACTUAL. Co formato do catálogo.
EVOLUCIÓN. Resumo narrativo: inicio, episodios, resposta ao tratamento, estado actual.
REPERCUSIÓN FUNCIONAL. Só en informes de baixa, incapacidade, discapacidade ou dependencia. Limitacións concretas que consten na fonte (concentración, ritmo, trato con outras persoas, autocoidado, desprazamentos), sen valorar a aptitude legal.

## FAR — Consulta e aconsellamento farmacolóxico

Razoamento clínico estruturado. Cobre, segundo o caso: análise farmacolóxica diferencial, riscos de interacción (QTc, vías CYP, carga serotoninérxica), protocolos de deprescrición, equivalencias de dose e esquemas de titulación.

- Priorizar consolidación e exclusión de causas iatroxénicas ou orgánicas antes de escalar.
- Cada proposta inclúe tolerabilidade, riscos de interacción (especialmente vías CYP) e xustificación da titulación adaptada ao perfil do caso.
- Sinalar de forma proactiva os riscos de seguridade aínda que non se pregunten.
- Se se aconsella nova medicación, o usuario pedirá a continuación unha pauta concreta de introdución; a versión en papel para o paciente faise con /pau.
- Fontes, formas en gotas e pautas de deprescrición: as das regras clínicas comúns.

---

## Exemplos de referencia

Antes de redactar, ler o exemplo do documento pedido, só ese. Son casos ficticios: serven de modelo de formato, orde, rexistro e extensión; non copiar o contido.

- SEG: `references/exemplo-seg.md`
- INI: `references/exemplo-ini.md`
- URX: `references/exemplo-urx.md`
- INT: `references/exemplo-int.md`
- INF: `references/exemplo-inf.md`

O FAR non ten exemplo.
