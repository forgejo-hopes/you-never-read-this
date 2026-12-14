En octubre de 2022, Gitea anunció que había constituido una empresa. A los pocos días empezó la recogida de firmas para una carta abierta en nombre de la comunidad de Gitea. Dos meses después nació Forgejo. Esa es, probablemente, la historia que conoce la mayoría. En los comunicados y las entradas de su blog de los años siguientes, Forgejo presentó su nacimiento como la respuesta de la comunidad a la comercialización de Gitea y a lo que describía como la toma de control del proyecto por parte de una empresa. Insistía en la gestión comunitaria, la transparencia, la libertad del software y un desarrollo independiente de Gitea.

Quería saber hasta qué punto se sostenía ese relato. Así que volví a leer la carta abierta, las actas de las elecciones, la lista de firmantes y los comunicados de ambos proyectos. También repasé sus historiales de Git. Lo que descubrí distaba mucho de la historia que conoce la mayoría. Empecemos por el principio.

## Parte I — Cómo empezó todo

### ¿Por qué constituyó Gitea una empresa?

Al llegar a su sexto año, Gitea ya había probado con recompensas, donaciones y subvenciones. ¿De qué otra forma podría encontrar ingresos estables para las personas que mantienen el software?

[El anuncio de Gitea del 25 de octubre de 2022](https://blog.gitea.com/open-source-sustainment/) ofreció un ejemplo práctico. Algunas empresas estaban dispuestas a pagar por soporte, pero tenían normas internas que les impedían contratar a individuos. Una empresa podría firmar esos contratos y pagar a los mantenedores para que realizaran el trabajo. Gitea afirmó que ya había ofrecido empleos a tiempo parcial a varios mantenedores y que esperaba convertirlos en empleos a tiempo completo.

La misma publicación decía que Lunny Xiao ya había transferido los dominios y las marcas de Gitea a la nueva empresa. En los días siguientes surgieron 2 preguntas. ¿Necesitaba Gitea una empresa para pagar a sus desarrolladores? Y, aun si fuera así, ¿por qué debería la empresa quedarse con el nombre de Gitea?

### ¿Que quedaran 50.000 € sin reclamar significa que a Gitea le sobraba el dinero?

El 31 de octubre de 2022, Loïc Dachary ofreció una explicación muy distinta en [su blog personal](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Afirmó que le habían pagado por su trabajo en Gitea desde el principio. Según su visión, el proyecto no tenía problemas para pagar a los desarrolladores. Argumentó que los mantenedores principales tenían tanto dinero que podían permitirse renunciar a 50.000 €. Acusó a los accionistas de utilizar la sostenibilidad como tapadera para una campaña destinada a maximizar los beneficios.

Recordad el nombre de Loïc Dachary. Volveremos a él cuando lleguemos a las firmas. Primero, sigamos el rastro de los 50.000 €.

Hice clic en la cifra de 50.000 € de la entrada del blog de Dachary. Me llevó a [su informe de subvención del 3 de octubre de 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). El informe no indica ninguna cantidad. Sí explica por qué el trabajo se estancó.

Entonces, ¿de dónde ha salido esa cifra? Seguí los enlaces del informe hasta llegar a la aplicación. En agosto de 2021, el [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) detallaba un plan para solicitar 50.000 € a NLnet para la federación. Supongamos que tienes una cuenta en un sitio y detectas un error en un proyecto alojado en otro. La idea es permitirte reportar el error y unirte a la discusión usando tu cuenta actual, sin tener que registrarte de nuevo. El [borrador del plan de trabajo](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) utilizaba el mismo presupuesto. La [página del proyecto en NLnet](https://nlnet.nl/project/Gitea/) confirma la subvención, pero no indica cifras sobre el importe concedido o desembolsado.

Los destinatarios previstos no estaban seguros de poder dedicarle tiempo. Las ofertas para ayudar a incluir a otros desarrolladores en la subvención no recibieron respuesta hasta que esta expiró. Aquí viene lo extraño: algunos desarrolladores de hecho [lograron que se fusionara parte del trabajo preparatorio](https://github.com/go-gitea/gitea/pull/19133) como voluntarios, mientras que las tareas específicas cubiertas por la subvención permanecieron intactas. Esta subvención expiró el 1 de octubre de 2022.

Me gustaría saber por qué nadie respondió a aquellas ofertas de ayuda. Pero supongamos que el papeleo se hubiera tramitado y se hubiera completado hasta la última de las tareas. **¿Quién le pagaría a alguien al año siguiente para corregir bugs, revisar patches y responder a solicitudes de soporte?**

Gitea esperaba que los contratos de soporte ayudaran a cubrir ese trabajo. Si eso funcionaría era una pregunta legítima. El propio informe de Dachary documenta problemas para encontrar personas con tiempo disponible y para obtener una respuesta. No da ninguna indicación de que alguien haya rechazado la subvención por tener ya suficiente dinero. Nos dice aún menos sobre si los accionistas estaban ocultando un ánimo de lucro.

### Una carta abierta a los responsables electos de Gitea

Volvamos al 27 de octubre. La carta abordaba la otra cuestión planteada por el anuncio de la empresa. ¿Qué pasaría con los dominios y la marca de Gitea?

La [carta abierta de octubre de 2022](https://gitea-open-letter.coding.social/) comienza con “Dear Gitea Owners” (“Queridos propietarios de Gitea”). Va dirigida a [Lunny Xiao, Matti Ranta y Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). En Gitea, “owner” (“propietario”) era un rol del proyecto que se sometía a elección cada año. Esos 3 habían sido elegidos para ejercer en 2022.

La primera frase comienza con “In the name of the Gitea Community who elected you last year” (“En nombre de la comunidad de Gitea que os eligió el año pasado”) y continúa dando la bienvenida a la creación de una empresa con fines de lucro.

La segunda mitad es fácil de pasar por alto si has escuchado la historia contada como una pelea por la comercialización de Gitea. Los que escribieron la carta estaban bastante conformes con que los desarrolladores se ganaran la vida. Lo que les molestó fue descubrir, en [el anuncio de la nueva empresa](https://blog.gitea.com/open-source-sustainment/), que Lunny Xiao ya había transferido los dominios y las marcas comerciales de Gitea a esta. La carta planteaba tres exigencias.

1. Crear una organización sin ánimo de lucro propiedad de la comunidad de Gitea.
2. Transfiere la marca y los dominios de Gitea a ella.
3. Cambiar el nombre de la empresa para evitar confusiones con la organización sin ánimo de lucro.

La carta cerraba con un juicio sobre lo mal que se había recibido el anuncio. El 28 de octubre, [un mantenedor de Gitea que se autodenomina como tal](https://news.ycombinator.com/item?id=33374148) coincidió en que el anuncio se había gestionado mal y calificó la carta de reacción exagerada. Los organizadores [dejaron constancia de esa objeción](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406) ellos mismos. Él tampoco podía hablar en nombre de todos los mantenedores. Su comentario demuestra con qué facilidad se agruparon dos preguntas distintas. ¿Estabas descontento con el anuncio? ¿Querías que se cambiara el nombre de la empresa?

#### ¿Desde cuándo eran los dominios y la marca propiedad de la comunidad?

[Según Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), él fue el propietario personal tanto de `gitea.io` como de `gitea.com` desde el principio. A medida que el proyecto crecía, registró la marca comercial de Gitea para proteger su marca.

Para cuando apareció la carta, Gitea era un proyecto de código abierto popular con más de mil colaboradores. Los organizadores querían que los dominios y la marca comercial se transfirieran a una organización sin ánimo de lucro que aún no existía. Incluso querían que Gitea Ltd cambiara su nombre.

¿Cuándo, exactamente, pasó la comunidad a ser propietaria de esos activos? ¿Cuando el proyecto recibió su primera contribución externa? ¿Cuando se unió el primer mantenedor? ¿Cuando el recuento de estrellas en GitHub alcanzó un número determinado?

Seguí la primera nota al pie de la carta hasta las [directrices de contribución vigentes en aquel momento](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Efectivamente, se pedían elecciones anuales y un traspaso a los nuevos responsables del proyecto elegidos. No logré encontrar ninguna cláusula que obligara a Lunny a entregar sus dominios y su marca registrada, de propiedad personal, junto con dicho traspaso.

¿Qué significaba "ownership" (propiedad) en este contexto? Volví al [primer borrador de Lunny](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) el 4 de noviembre de 2016. Los propietarios salientes tenían que ceder el poder a sus sucesores. La frase siguiente decía que si un propietario incumplía las reglas de contribución, los colaboradores podrían hacer un fork del proyecto y continuar.

Así que la primera persona en mencionar un fork en este documento fue el propio Lunny. [Un revisor sugirió](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) que, en su lugar, los demás propietarios revocaran el estatus del propietario infractor. [La versión fusionada ese día](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) ya incluía ese cambio. Un mes después, cuando Gitea [explicó su propia separación de Gogs](https://blog.gitea.com/welcome-to-gitea/), las preguntas que planteó fueron quién podía escribir en el repositorio y quién decidía qué contribuciones aceptar.

Fue el [PR #631](https://github.com/go-gitea/gitea/pull/631), fusionado el 10 de enero de 2017, lo que [cambió la redacción](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) de "ceder el poder" a "renunciar a la propiedad". Esa fue la redacción que los firmantes de la carta encontraron en 2022. Sin embargo, si se lee hasta el final de la frase, los destinatarios siguen siendo los propietarios recién elegidos. La cláusula no nombra ni los dominios ni la marca comercial, y no designa ninguna organización sin ánimo de lucro para recibirlos.

Los proyectos de código abierto ya han puesto a organizaciones sin ánimo de lucro a cargo de sus marcas y dominios anteriormente. En 2021, Mozilla [transfirió las marcas y los activos de infraestructura de Rust a la recién creada Rust Foundation](https://rustfoundation.org/media/hello-world/).

Así que la propuesta de crear una organización sin ánimo de lucro me pareció algo perfectamente normal.

Lo que me llamó la atención fue el cambio de verbo. En la [carta abierta](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) se pedía que se transfirieran los dominios y la marca («transferred»). En [un borrador del mensaje para difundir la carta](https://codeberg.org/forgejo/gitea-open-letter/issues/5), los organizadores pedían que se devolvieran («given back»).

**Entregar algo a la comunidad y devolvérselo son dos cosas distintas.**

Una es una propuesta sobre quién debería ostentar esos activos de ahora en adelante. La otra te deja la impresión de que la comunidad fue dueña de ellos en algún momento y alguien se los arrebató.

He revisado el [anuncio de lanzamiento de Gitea](https://blog.gitea.com/welcome-to-gitea/), los [registros de las elecciones](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) y las [guías de contribución](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Sigo sin encontrar ningún registro de que la comunidad fuera propietaria de esos dominios y de la marca, ni de que se le pidiera a Lunny que los custodiara en su nombre.

#### ¿Respondió Gitea o no?

El 30 de octubre, Lunny y techknowlogick [escribieron en el blog oficial de Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) que la transferencia se había llevado a cabo y que los responsables del proyecto seguirían votando sobre la financiación y el rumbo del mismo. Su publicación abordaba las preocupaciones de la comunidad. En ningún momento mencionaron la carta, a los intermediarios ni una decisión de los accionistas sobre las 3 demandas.

El relato de los intermediarios proviene de la [actualización del 30 de octubre de los organizadores de la carta](https://gitea-open-letter.coding.social/updates/). **Dijeron** que se habían mantenido conversaciones y que los accionistas no estaban de acuerdo con las exigencias. No he encontrado ninguna declaración de Gitea que confirme ese relato de las charlas.

En la [declaración de cierre](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md), los propios organizadores reconocieron que se habían mantenido conversaciones. Sin embargo, "the shareholders of Gitea Ltd do not agree to the demands" ("los accionistas de Gitea Ltd no están de acuerdo con las demandas") se había convertido en "Gitea Ltd decided to ignore the demands" ("Gitea Ltd decidió ignorar las demandas"). Que los accionistas rechacen las demandas es una cosa. Ignorarlas es otra muy distinta.

¿Respondió la publicación a las 3 exigencias punto por punto? No. Pero Gitea abordó públicamente quién ostentaba los dominios y la marca registrada y quién decidiría el rumbo del proyecto. Los organizadores incluso enlazaron a esa publicación en su declaración de cierre. **Sus propios registros de log muestran desacuerdo. Su declaración de cierre cita una respuesta pública. ¿Qué pruebas tenían de que la empresa “decided to ignore the demands” (decidió ignorar las exigencias)?**

Si sigues el enlace de la declaración final, acabarás en el blog oficial de Gitea. Sin embargo, para firmar la carta en nombre de la comunidad de Gitea, hubo que salir del propio repositorio de Gitea y buscar una organización llamada SocialCoding en otra plataforma.

## Parte II — ¿Quién habla en nombre de la comunidad de Gitea?

### ¿Por qué recoger firmas en Codeberg para hablar en nombre de la comunidad de Gitea?

Si hubieras querido poner tu nombre en la carta, [las instrucciones del 27 de octubre](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) te habrían enviado a Codeberg. Se te pedía que añadieras tu nombre a un archivo y abrieras un pull request en `SocialCoding/gitea-open-letter`. La lista se mantenía allí, fuera del repositorio de GitHub de Gitea. **No tenías que demostrar que hubieras contribuido jamás a Gitea.**

Si hubiera seguido a Gitea a través de su repositorio de GitHub y su foro oficial, ¿cómo habría sabido que un grupo llamado SocialCoding estaba recogiendo firmas en nombre de mi comunidad en otra plataforma?

Un detalle en [la invitación de borrador](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) me llamó la atención. El autor trabajaba con el código de Gitea todos los días, pero no tenía una cuenta de GitHub. Tenedlo en cuenta.

Eso explica por qué a una persona le podría costar abrir un pull request en GitHub. Pero los organizadores pedían apoyo en toda la comunidad de Gitea. ¿Cómo pensaban llegar a quienes solo seguían el proyecto en GitHub?

Los organizadores sí intentaron contactar con los colaboradores de Gitea. El [issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) pedía a la gente que contactara con colaboradores recientes antes del anuncio público. Clasificaba a los candidatos según sus commits de los últimos 3 meses, dejando fuera a personas que el autor creía que estaban implicadas en la empresa. El autor también sugirió contactar con antiguos participantes en las elecciones. Al día siguiente, el [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) pedía a los partidarios que difundieran la noticia y que impulsaran las publicaciones de los demás.

El plan de divulgación se redactó en octubre de 2022 y hacía referencia a las personas que habían votado en "las elecciones del año pasado". Esa votación tuvo lugar en [diciembre de 2021](https://github.com/go-gitea/gitea/issues/17872) y eligió a los responsables para 2022. El enlace en el plan, sin embargo, dirige a [la votación de diciembre de 2020](https://github.com/go-gitea/gitea/issues/13801). El "2021" de su título se refiere al periodo de mandato.

¿Cuánta gente respondió? La tarde del 28 de octubre, [un organizador informó](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) de haber recibido una única respuesta y dijo que se enviaría otro lote de correos electrónicos. [Alguien más se había ofrecido a ayudar a contactar con los colaboradores](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Ese era el informe de progreso de una sola persona, y nos dice muy poco sobre la respuesta general.

La lista de firmas nos ofrece un punto de comparación útil. Cuando los organizadores [añadieron “DRAFT”](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) la noche del 27 de octubre, [ya había seis nombres allí](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Para cuando [eliminaron ese encabezado](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) al día siguiente, [había nueve](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Las 3 demandas de la carta se mantuvieron invariables en todo momento.

Los organizadores tenían libertad para elegir el lugar y decidir a quién invitar primero. Pero, ¿cuántas personas no llegaron a ver la invitación? La lista nos dice quiénes optaron por firmar. No puede decirnos cuántos colaboradores se enteraron de la carta, cuántos la rechazaron o qué sintieron los demás.

### ¿Cuántos de los que votaron firmaron la carta?

La carta comienza invocando a la comunidad que eligió a los propietarios de Gitea el año anterior. Las votaciones siguen siendo públicas.

¿Quién pudo votar en la elección a la que se refiere la carta? La [guía de contribuyentes vigente en aquel momento](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) decía que todos los contribuyentes podían votar. Pero el primer párrafo del [aviso de las elecciones de diciembre de 2021](https://github.com/go-gitea/gitea/issues/17872) decía que solo los maintainers podían votar o presentarse a la elección.

En [las elecciones de diciembre de 2021](https://github.com/go-gitea/gitea/issues/17872), los votantes indicaron sus opciones en comentarios de GitHub. Conté 25 papeletas antes de que [se publicaran los resultados](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Una cuenta listó a los mismos 3 candidatos el [1 de diciembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) y el [29 de diciembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>¿Por qué hay 25 comentarios de voto y solo 24 cuentas?</summary>

He sumado los votos. Al contar los 25 comentarios, lunny y zeripath obtienen 23 votos cada uno y techknowlogick 22, exactamente los totales que anunció Gitea. Contando cada cuenta una sola vez, los resultados son 22, 22 y 21. El cuarto puesto tuvo 3 votos, así que las mismas 3 personas ganaron de cualquier forma. **Eso deja 24 cuentas de votación distintas.**

Contrastar esas cuentas con [la lista de mantenedores de aquel entonces](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) reveló una trampa. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) no figura en ella. Abre [el PR donde se añadió a sí mismo](https://github.com/go-gitea/gitea/pull/1229/files) y ahí está, bajo geek1011. Otro voto provino de [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Ese nombre [apareció en la lista en abril de 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), pero alguien lo saludó con un [“¡Bienvenido de nuevo!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). No puedo establecer su estatus el día de las elecciones basándome solo en esa lista. La misma precaución se aplica a la carta. Un nombre que no pueda cotejar podría pertenecer a alguien con trayectoria en el proyecto.

</details>

**De las 24 cuentas que emitieron su voto públicamente, solo pude vincular una con las firmas, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted votó por lunny, techknowlogick y zeripath, las 3 personas a las que la carta se dirigiría más tarde.

Diez meses después, cuando la carta circuló, [la lista de mantenedores](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) incluía a 52 personas. Pude vincular a dos de ellas con las firmas, [Gusted](https://github.com/go-gitea/gitea/pull/17581) y [noerw](https://github.com/go-gitea/gitea/pull/13997), es decir, el 3.85% del equipo. No encontré ningún voto de noerw en el hilo de la elección.

¿Y qué pasa con otro firmante, qwerty287? Gitea fusionó [34 de sus PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) en un año. Pero [unirse al equipo de mantenedores](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) implicaba solicitarlo o ser invitado y asumir las revisiones de código. Ningún número de parches fusionados te mete automáticamente en ese equipo. No he podido encontrar a qwerty287 en la lista.

Incluso si todos los colaboradores hubieran votado, la elección solo habría decidido quién dirigiría Gitea el año siguiente. Diez meses después, la carta pedía que los dominios y las marcas registradas pasaran a una organización sin ánimo de lucro. Podrías contar cada voto de esa elección y aun así no tener ni idea de cuántos colaboradores respaldaban esa exigencia.

Los organizadores lo expresaron bastante bien en su [borrador de invitación](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827). Un grupo de desarrolladores y usuarios de Gitea había redactado una carta. Eso encaja con la evidencia. **“A group of Gitea developers and users wrote this letter” (“Un grupo de desarrolladores y usuarios de Gitea escribió esta carta”) y “we write in the name of the Gitea Community” (“escribimos en nombre de la Comunidad Gitea”) son dos afirmaciones distintas. La primera nos dice quién la escribió. La segunda exige una explicación sobre quién les autorizó a hablar en nombre de la comunidad.**

### ¿Participar en el 16,34 % de los commits da derecho a hablar en nombre de todos los colaboradores?

El [archivo del 29 de octubre](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) muestra 44 nombres. La [lista final](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) tiene 49. [Gitea informó](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) de más de 1.000 colaboradores en aquel momento. Incluso si cada firma proviniera de un colaborador distinto, eso es **menos del 4,9%** de ellos.

Aquí hay una objeción legítima. ¿Qué pasaría si solo un puñado de mantenedores hubiera firmado, pero las personas de la carta hubieran hecho la mayor parte del trabajo?

Un recuento de cabezas pasa por alto algo importante. Algunos de esos nombres pertenecían a personas que escribían código para Gitea semana tras semana. Me gustaría saber qué pensaban sobre el futuro del proyecto.

En todo el grupo, 12 entradas coinciden con los créditos de autor o coautor en el [historial de Gitea previo a la carta](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Ese historial por sí solo no puede decirnos quién más ayudó con la traducción, las pruebas o el debate. Esos nombres aparecen en 369 de los 9.698 commits que no son de merge desde la bifurcación de Gogs, es decir, un 3,80%. Si reducimos la ventana al año anterior a la carta, la proporción en la rama principal sube a **302 de 1.848 commits, o el 16,34%**.

¿Qué tan extendido estaba ese trabajo entre los firmantes?

| En el año anterior a la carta | Commits | Cuota de los 1.848 commits totales |
| --- | ---: | ---: |
| Al menos un firmante coincidente | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Al menos uno de Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) o [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Otros firmantes, sin ninguno de esos tres | 30 | 1.62% |

Gusted figura como autor en 198 commits y como coautor en otros 27. Contando cada commit compartido una sola vez, **nueve de cada diez de los 302 commits atribuidos a los firmantes involucraban al menos a una de esas tres personas.**

<details>
<summary>¿Cuánto aportaron los nueve primeros firmantes? ¿Y si contamos las PR fusionadas?</summary>

¿Recordáis los 9 nombres que ya figuraban en la carta cuando desapareció el encabezado “DRAFT”? Solo esos 9 representaron 255 de los 1.848 commits del año anterior, es decir, un 13.80%. A medida que la lista pasó de 9 nombres a 49, el número de commits que pude vincular aumentó de 255 a 302.

Las 40 entradas posteriores coincidían con 54 commits. ¿Por qué el total solo aumentó en 47? Siete commits tenían a alguien de cada grupo. Tome [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Su autor, Gusted, era el octavo en la carta. Un coautor, Felipe Sologuren, era el decimoquinto. Ambos contribuyeron. El commit se cuenta una sola vez.

Los pull requests cuentan una historia muy similar. Durante ese año, GitHub registró [2.112 PRs fusionados](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) en las ramas de Gitea. [Gusted abrió 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 abrió 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) y [noerw abrió 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). En conjunto son 304, o el 14.4%. Un backport puede tener su propio PR, por lo que estas cifras cuentan algo distinto a los commits en la rama principal.

</details>

Si quisiera saber si Gusted conocía bien la base de código de Gitea, esos 225 commits serían una prueba bastante convincente. Pero, ¿cuántas personas querían que la empresa cambiara su nombre? **La firma de Gusted me dice dónde se posicionaba una persona. Podría leerme los 225 commits y aun así no aprender nada sobre la postura de una segunda persona ante esa cuestión.**

Así que, cuando leo “In the name of the Gitea Community” (“En nombre de la comunidad de Gitea”), sigo teniendo una duda. ¿Cómo es que trabajar en el 16.34% de los commits les otorga a los firmantes el derecho de hablar en nombre de todos los colaboradores? Puede que algunas de las personas que no firmaron estuvieran de acuerdo. Otras pueden haber discrepado. Para averiguarlo, tendríamos que preguntárselo.

Tras contar los commits, volví al principio de la lista. ¿Recordáis al blogger que dijo que a Gitea le sobraba el dinero?

[La primerísima firma](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) fue la de Loïc Dachary. Él también había escrito [el primer borrador](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Después me topé con una entrada más antigua en su blog titulada [“Por qué borré mi cuenta de GitHub”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### ¿Cómo pudo seguir contribuyendo a Gitea tras borrar su cuenta de GitHub?

Esa publicación era de 2018. ¿Quizá había abierto otra cuenta? Encontré [una respuesta que le escribió a Lunny el 14 de junio de 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Dijo que podría haberse perdido los últimos avances porque no tenía una cuenta de GitHub.

Eso me sonaba familiar. El borrador de la invitación en Codeberg ahora lista a su autor como Ghost, así que una expresión similar no servirá para identificar al escritor.

Tomemos el propio perfil de Codeberg de Dachary. Tanto la [instantánea de marzo de 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) como la [instantánea del 23 de agosto de 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) muestran a Loïc Dachary y una fecha de registro del 15 de abril de 2021. Cuando consulté [el mismo nombre de usuario](https://codeberg.org/api/v1/users/dachary) en diciembre de 2026, la fecha de creación de la cuenta era el 4 de octubre de 2026.

Su [propuesta de enero de 2024 para cambiar las membresías de su equipo](https://codeberg.org/forgejo/governance/pulls/66) ahora lista a Ghost como su autor. [El commit de Git](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) todavía lleva el nombre de Loïc Dachary. Los nombres de usuario actuales por sí solos no pueden decirme quién escribió la invitación o quién utiliza ahora ese handle de Codeberg.

Entonces, ¿cómo consiguió meter código en Gitea? Encontré el [nombre de Dachary en el propio historial de Git de Gitea](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Menos de 3 semanas después de su respuesta a Lunny, Gitea fusionó un commit que añadía tests para la migración de repositorios. En la última línea del mensaje encontré `Co-authored-by: Loïc Dachary`.

He vuelto a revisar el historial de Gitea antes de la carta. **Doce commits** lo mencionaban como coautor.

<details>
<summary>¿A qué pull requests corresponden los 12 créditos de coautoría de Dachary?</summary>

Estos commits de la rama principal de Gitea incluían a Dachary bajo `Co-authored-by` hasta el 26 de octubre de 2022. Agruparlos por la cuenta que abrió cada pull request muestra cómo llegó el trabajo a GitHub.

- Cinco abiertos por realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Siete abiertos por singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

En el caso de la PR #18124, Dachary figura en el campo Signed-off-by, pero no como coautor. Ese commit queda fuera de los doce. Varias personas pueden contribuir a una misma pull request, y el recuento no nos dice cuánto cobró nadie.

</details>

La respuesta estaba justo ahí, en [#20121](https://github.com/go-gitea/gitea/pull/20121), el pull request detrás de aquel commit de julio. La cuenta que lo abrió fue realaravinth. La primera frase le da crédito a Dachary en ForgeFriends, y la siguiente enlaza al cambio original. Apunta a la [propia instancia de GitLab de ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Retrocedí unos meses. En [#18124](https://github.com/go-gitea/gitea/pull/18124), realaravinth dice explícitamente que está enviando el parche en nombre de Dachary. En [el commit fusionado](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22), el nombre de Dachary aparece bajo `Signed-off-by`. Un simple recuento de los créditos de coautoría pasaría por alto ese detalle.

Así que alguien más le había estado abriendo *pull requests*. Busqué a realaravinth y me encontré de nuevo con [la lista de firmas](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **El primer nombre era Loïc Dachary, quien escribió el *patch*. El segundo era Aravinth Manivannan, quien lo envió.**

#### ¿Qué era ForgeFriends?

ForgeFriends pretendía permitir que desarrolladores de distintas plataformas trabajaran juntos en el mismo código, issues y parches. En el [foro de Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406), Dachary explicó cómo aquello le llevó a trabajar en el formato de migración y en el mirroring de proyectos de Gitea.

¿Utilizó ForgeFriends Gitea para alojar su código? Acabo de rastrear el parche hasta GitLab. Un [anuncio de un seminario web de enero](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) explicaba que ForgeFriends utilizaba Gitea como una biblioteca de software. El autor, Arnold Schrijver, fue el cuarto firmante de la carta. Él también realizó [el commit inicial en el repositorio de la carta](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Volví a consultar [la lista de firmas](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). Varios de los 8 primeros nombres me resultaban familiares.

- Primero, Loïc Dachary. Escribió código para ForgeFriends y trazó sus [planes de desarrollo](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- En segundo lugar, Aravinth Manivannan. Él [envió parches a Gitea en nombre de Dachary](https://github.com/go-gitea/gitea/pull/18446).
- Cuarto, Arnold Schrijver. Él [ayudó a organizar ese seminario web](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Quinto, Anthony Wang. Los enlaces en los informes de ForgeFriends de [marzo](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) y [junio](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) me llevaron a [un commit de Gitea para la federación](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) con el mismo nombre. No pude vincular directamente ambas cuentas, así que lo dejé fuera del recuento.
- Octavo, Gusted. Él [evaluó una librería para la federación](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) y apareció en la [discusión de julio sobre una nueva solicitud de subvención](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Todo esto ocurrió antes de que Gitea anunciara la empresa. Cuatro de los primeros 8 firmantes ya habían participado en el desarrollo, eventos o discusiones sobre financiación de ForgeFriends.

**Pensaba que estaba verificando las firmas de una carta de la comunidad de Gitea. ¿Cómo he acabado leyendo algo que suena como un informe mensual de ForgeFriends?**

Lo que finalmente dejó clara la relación fue [la estrategia de desarrollo de Dachary, publicada el 28 de agosto](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Atribuyó a realaravinth y singuliere el haber enviado parches para él. Y describió a ForgeFriends con mayor precisión como **un fork de larga duración de Gitea**.

La [guía de mantenimiento](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) dejaba claro qué significaba aquello. Cada vez que ForgeFriends integraba código nuevo de Gitea, tenía que volver a aplicar sus propios cambios. Según el [informe del 21 de octubre](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), eso ocurría cada semana. Consigue que acepten un parche *upstream* y tendrás un parche menos que mantener la semana siguiente.

¿Os suena de algo? En sus inicios, Forgejo también [se ponía al día con la rama de desarrollo de Gitea cada semana](https://gitea-open-letter.coding.social/updates/) de la misma manera.

Dachary esperaba lograr que la mayoría de los cambios se integraran en Gitea con el tiempo. Sin embargo, le resultó difícil conseguir que se aceptaran cambios arquitectónicos en el upstream. Así que ajustó sus planes, trasladando el trabajo sobre el formato de intercambio de datos F3 a un paquete separado para reducir la cantidad de cambios que Gitea tendría que aceptar.

Su evaluación fue más allá. Según su visión, incluso los pequeños pasos hacia un cambio arquitectónico eran inalcanzables a menos que un propietario o alguien con derechos de merge escribiera el código. Sin embargo, Gitea ya había realizado el primer paso que él citó allá por marzo. [Los issues importados ya podían conservar sus IDs originales](https://github.com/go-gitea/gitea/pull/18446). El [propio informe de ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) decía que 7 semanas de discusión eran algo bastante normal para un cambio que añadía una tabla a la base de datos. Recordar un ID estaba muy lejos de una sincronización bidireccional completa. ¿Dónde se estancaron los siguientes pasos?

#### ¿Qué ha pasado con esa tabla?

Busqué la tabla por nombre, `ForeignReference`. El siguiente lugar donde apareció fue en una discusión sobre una actualización de la base de datos.

El [6 de septiembre de 2022](https://github.com/go-gitea/gitea/issues/21086), un usuario informó de que su clúster MySQL requería que cada tabla tuviera una clave primaria. Una actualización de Gitea se había topado con tablas que no disponían de una. El [26 de octubre](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), el mismo usuario volvió para decir que seguía sin poder actualizar.

Al día siguiente, [Lunny nombró la tabla](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Era la que se había añadido en marzo para hacer el seguimiento de los números de issue en el sitio original. Tres minutos después, [wxiaoguang preguntó](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) para qué servía la tabla. Si todavía no dependía de ella nada y nadie sabía exactamente cómo usarla, ¿podrían eliminarla y volver a traerla cuando la necesitaran?

Unas ocho horas y media después, Dachary escribió [el primer borrador de la carta abierta](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). No sé si había visto aquel comentario. Lo que sí aprendí durante las siguientes semanas de debate fue en qué puntos el diseño empezó a dar problemas.

[wxiaoguang dio un ejemplo](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). El sitio A envía un *issue* al sitio B, que a su vez lo reenvía al sitio C. Cada sitio asigna sus propios números. Ahora B cierra. Si lo único que tiene C es el número que le asignó B, ¿cómo encuentra el *issue* original en A?

Uno de sus comentarios posteriores no se sostuvo cuando revisé el código. Dijo que Gitea [escribía en la tabla pero nunca la leía](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). En aquel momento, [cargar los detalles de un issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) sí [consultaba esa tabla](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Buscar el número de B seguiría sin decirle a C cómo reanudar la sincronización con A.

¿Quién quería mantener la tabla?

El 17 de noviembre, [Lunny explicó](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) que el trabajo futuro sobre la federación lo necesitaría. El 4 de diciembre, [zeripath publicó un parche](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) para añadir la clave primaria que faltaba. Ya el 23 de diciembre, [Lunny seguía sugiriendo](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) que primero fusionaran el arreglo y discutieran la eliminación de la tabla en un PR aparte.

Luego [otro test falló mientras se reconstruía la tabla](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [lo descartó ese mismo día](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo heredó [exactamente el mismo commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Echa otro vistazo a esos dos nombres, Lunny y zeripath.

**La carta abierta iba dirigida a [tres propietarios de Gitea](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Uno de ellos explicaba por qué la tabla seguía siendo necesaria. Otro ya había escrito un fix.**

### ¿Qué significó la nueva empresa de Gitea para ForgeFriends?

Me había puesto a buscar una explicación para esos 12 commits. Cuando volví al post de estrategia de agosto de Dachary, lo encontré analizando la empresa Gitea antes de que se anunciara públicamente.

Dachary dijo que había empezado asumiendo que Gitea estaba gestionada por voluntarios sin el respaldo de ninguna empresa. También escribió que un responsable del proyecto le había comentado en privado que se estaba recaudando fondos para crear una empresa de servicios basada en Gitea. **Para agosto, ya había oído hablar de planes para fundar una empresa.** No dijo que supiera que los dominios y la marca registrada irían con ella.

Un mes antes, había [presentado un proyecto independiente llamado Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) en el foro de Gitea. Invitó a los 3 propietarios del proyecto a considerar la integración de Gitea y describió un plan para dedicar el 25% de los ingresos a las dependencias, incluida Gitea. Hostea ofrecía hosting y servicios. ForgeFriends trabajaba en la colaboración entre plataformas.

Ese trasfondo cambió mi forma de leer la carta. Si tu propio trabajo depende de estar al día con Gitea cada semana, quién decide qué cambios se aceptan en el *upstream* importa muchísimo. Pero Dachary ya se había topado con estas dificultades antes del anuncio. El *timing* hace que sea difícil echarle toda la culpa a la comercialización.

#### ¿Quién pagó a Dachary?

Eso me devolvió a la pregunta que dejé pendiente tras su entrada de blog del 31 de octubre. Dachary afirmó que le habían pagado por su trabajo en Gitea desde el principio. Teniendo en cuenta el origen de esos parches, me pregunté qué encontraría en los registros de financiación de ForgeFriends.

Su [desglose de financiación del 9 de enero de 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) detalla sus planes para el año. Quería trabajar a tiempo completo en ForgeFriends. Su empleador, Easter Eggs, podría cubrir unos 6 meses de su salario. Él planeaba pagar [los otros 6 meses él mismo](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). El [informe de febrero](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) del proyecto describió esto como financiación indirecta.

¿De dónde sacó el dinero su empleador? Dachary citó el crédito fiscal por investigación (CIR) de Francia y una subvención de NLnet para [almacenar eficientemente nuestro patrimonio de software](https://nlnet.nl/project/SWH-Retrieval/). Parte del trabajo sobre formatos de intercambio de datos coincidió con ForgeFriends. Esa subvención era independiente de los 50.000 € mencionados en su entrada de blog de octubre.

Así que sí, él contribuyó a Gitea. Sus planes de financiación no nos dicen quién pagó cada patch. **Incluso si su empleador estuvo encantado de pagarle por ese trabajo, ¿qué nos dice eso sobre la capacidad de Gitea para mantener a los maintainers en nómina?**

## Parte III — Cómo una carta abierta dio lugar a un nuevo proyecto

### ¿Por qué seguía cambiando la página después de las primeras firmas?

Seguir al primer nombre de la lista me devolvió a la carta misma. Sabemos quién firmó. ¿Qué parte de lo que vemos hoy en la página estaba allí cuando ellos lo hicieron?

Normalmente, uno termina de redactar una carta abierta antes de pedirle a la gente que firme. Para cuando la mayoría de las firmas ya estaban recogidas, los pasajes más destacados de esta página ni siquiera se habían escrito.

Yo empezaría por la [instantánea del 29 de octubre](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [La página de hoy](https://gitea-open-letter.coding.social/) se abre con un anuncio de que Forgejo ya está en marcha.

Volví a [la última versión de la carta antes de que los organizadores añadieran su decisión de hacer un fork](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Ya contaba con **47 firmas**. Pedía a los propietarios de Gitea que crearan una organización sin ánimo de lucro gestionada por la comunidad, que le transfirieran la marca y los dominios, y que cambiaran el nombre de la empresa. En ningún momento se pedía a nadie que respaldara un fork.

[El 30 de octubre, los organizadores redactaron una declaración de cierre aparte](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). La carta había fracasado, dijeron, y la única opción que quedaba era hacer un fork bajo un nuevo nombre. Al día siguiente, [colocaron esa declaración por encima de la carta](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). El 16 de noviembre [anunciaron el nombre Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) y [dejaron constancia del acuerdo de Codeberg para alojar el proyecto](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). El 15 de diciembre [pusieron el anuncio de lanzamiento por encima de la declaración de cierre](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Incluso en [la versión final](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md), la invitación para firmar seguía pidiendo a la gente que apoyara "esta carta abierta".

El [primer informe mensual](https://forgejo.org/2022-12-26-monthly-update/) de Forgejo ofrece una fecha precisa para el anuncio, el 15 de diciembre de 2022. Los relatos del [segundo](https://forgejo.org/2024-10-monthly-update/) y [tercer](https://forgejo.org/2025-10-monthly-report/) aniversario sitúan el evento en octubre y enlazan a la carta abierta.

**Creo que es una forma muy astuta de presentar una carta abierta.**

Las 3 exigencias siguen ahí, y las firmas están exactamente donde estaban. Pero si abres la página hoy, lo primero que ves es el anuncio del lanzamiento de Forgejo. Si bajas, te encuentras con la decisión de hacer el fork. Solo entonces llegas a la carta original y a esos 49 nombres.

Si no hubiera revisado el historial de Git, ¿cómo habría sabido que 47 de esos nombres ya estaban allí antes de que alguien decidiera hacer el fork?

Es fácil pasar de una afirmación a otra en este punto. "Estas personas le pidieron a Gitea que transfiriera los dominios y la marca a una organización sin ánimo de lucro" puede convertirse fácilmente en "Estas personas respaldaron nuestra decisión de iniciar Forgejo".

Las firmas respaldan la primera afirmación. ¿Qué respalda la segunda?

Si el objetivo era mantener a los lectores al tanto, ¿por qué no poner las actualizaciones debajo de las firmas y firmarlas con los nombres propios de los organizadores? Así sabríamos de un vistazo quién respaldaba qué.

**No puedes tomar mi firma hoy y decidir qué más se añade encima mañana.**

### ¿Cómo pasó la «toma de control» a darse por hecha?

El 15 de diciembre, [Forgejo se lanzó](https://forgejo.org/2022-12-15-hello-forgejo/) bajo el cuidado de Codeberg e.V., que custodiaría sus dominios y marcas comerciales. El anuncio afirmaba que la carta había “remained unanswered” (“permanecido sin respuesta”). Si los organizadores conocían la postura de los accionistas, tal como indica su informe de octubre, ¿por qué omitirlo? Los lectores podrían llevarse fácilmente la impresión de que se había producido un silencio. Si alguien envió una respuesta formal a la carta es una cuestión aparte.

La [declaración de cierre](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) va más allá. Afirma que Gitea confirmó que la empresa tenía el control absoluto del proyecto («total control»). Si sigues la cita, acabas en la respuesta de Gitea del 30 de octubre. La transferencia otorgó a la empresa un poder considerable sobre la marca. El post también decía que los propietarios del proyecto seguirían votando. No respalda la atribución de una afirmación de control total a Gitea.

La redacción cambió en cuestión de horas. A las 10:47 CET del 30 de octubre, las [notas de trabajo de los organizadores](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) trataban el control empresarial y la financiación de capital riesgo como una contingencia para la cual planificar. A las 17:02 CET, la conclusión afirmaba que el control había sido confirmado. El [registro del mismo día](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) dice que los accionistas no estuvieron de acuerdo. Ese es el intercambio que vimos antes. No estar de acuerdo con alguien, ignorarlo y tomar el control de un proyecto son tres afirmaciones distintas. El post tampoco estableció la existencia de financiación de capital riesgo.

Aquí es donde el rastro de las citas se pone interesante. [La publicación de lanzamiento de Codeberg](https://blog.codeberg.org/codeberg-launches-forgejo.html) reconoció la segunda publicación de Gitea, pero enlazó a la carta abierta para sustentar la afirmación de la toma de control. [El primer informe mensual de Forgejo](https://forgejo.org/2022-12-26-monthly-update/) decía que Gitea Ltd había confirmado la toma de control. Su enlace te devuelve a la conclusión de los organizadores. [Un año después](https://forgejo.org/2023-11-monthly-update/), la toma de control era simplemente parte de la frase inicial. La [página de comparación](https://forgejo.org/compare-to-gitea/) va más allá, atribuyendo las decisiones a la búsqueda de beneficios sin identificar ninguna decisión concreta allí. Sigue los enlaces hasta el principio y seguirás acabando en la interpretación disputada de la publicación del 30 de octubre.

Entonces me topé con otro pasaje en ese mismo informe mensual.

Según el propio relato de Forgejo, Codeberg acaba controlando Forgejo. Y sin embargo, se espera que Forgejo decida por sí misma cómo se gobierna.

Un momento.

Así que Codeberg puede tener el control último y Forgejo puede seguir gobernándose a sí mismo.

¿Por qué no pudo Gitea Ltd mantener los dominios y la marca comercial mientras los propietarios electos de Gitea seguían votando sobre el rumbo del proyecto?

Lo que Gitea confirmó realmente en esa entrada de blog tan citada fue que los dominios y la marca registrada habían sido transferidos a la empresa.

**Entonces, ¿quién dijo que la empresa tiene ahora el control total del proyecto?**

#### ¿Llevó a cabo Gitea todavía una elección aquel diciembre?

Si la empresa hubiera tomado el control total, ¿qué habría pasado con las elecciones anuales?

[Gitea publicó los resultados el 3 de febrero de 2023](https://blog.gitea.com/quarterly-23q1/). Las 3 personas que recibieron la carta lideraron la encuesta de nuevo en diciembre de 2022. techknowlogick obtuvo 16 votos, Lunny 13 y zeripath 10. Sin embargo, en [la nueva lista](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), los 2 primeros aparecen bajo nombramientos corporativos.

La explicación se encuentra en la mitad inferior del [recuento de la primera ronda](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Además de elegir personas, los votantes respondieron a dos preguntas. ¿Debería aprobarse la nueva propuesta de gobernanza? 18 a favor, uno en contra, cinco abstenciones. Si como resultado se liberaran escaños electos, ¿deberían ocuparlos los siguientes candidatos en la lista? 20 a favor, uno en contra, tres abstenciones.

Los 3 propietarios electos dieron paso a un Comité de Supervisión Técnica de 6 personas. La comunidad eligió a 3 miembros y la empresa designó a otros 3. Lunny y techknowlogick pasaron a los puestos de la empresa. zeripath conservó un puesto de la comunidad. El siguiente en la lista fue 6543 con 9 votos. Dos candidatos empataron con 6 para el último puesto. [En la segunda vuelta](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser ganó por 12 a 5 con una abstención.

Esta vez la votación fue secreta. Gitea afirmó que un observador añadió votos tardíos a los totales de la primera vuelta. Podemos comprobar la aritmética en las tablas, pero no podemos volver a contar los votos individuales como pudimos hacer el año pasado. Lo que es más importante, **esos 18 votos aprobaron la propuesta de gobernanza. Nada en ese recuento pedía a los votantes que aprobaran la transferencia de los dominios y la marca comercial.**

Ahora consideremos la [página de comparativa de Forgejo](https://forgejo.org/compare-to-gitea/), que afirma que la empresa controla el proyecto mediante la propiedad de los dominios y la marca comercial. La empresa ciertamente obtuvo 3 asientos garantizados. Pero la [regla de votación de Gitea para el roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) otorgaba un peso ligeramente mayor a los asientos de la comunidad. Bajo esa regla, los 3 votos de la empresa no podrían imponer una propuesta frente a las objeciones de los 3 miembros de la comunidad. Eso es lo que implica la regla. No he podido encontrar ninguna votación nominal publicada que muestre un empate de 3 a 3 en el roadmap siguiendo esa lógica. Quién ostenta la marca comercial y quién puede aprobar una propuesta de roadmap son cuestiones distintas.

<details>
<summary>¿Cuándo se produjo el primer empate en las elecciones de Gitea?</summary>

[El anuncio de las elecciones de Gitea para 2026](https://blog.gitea.com/toc-election-2026/) afirma que es la primera vez que dos candidatos empatan. Sin embargo, [el informe trimestral anterior](https://blog.gitea.com/quarterly-23q1/) describe una segunda vuelta tras un empate. Hay una distinción. La elección anterior elegía a los propietarios, y el nuevo estatuto convirtió el resultado en una contienda por los puestos en el comité. En 2026, los candidatos se presentaban al comité desde el principio.

Una vez más, dos candidatos obtuvieron 6 votos cada uno. Esta vez, un script rompió el empate. En [la sesión que publicó delvh](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox apareció antes que Christopher en la lista. Ganó TheFox. Como señaló delvh, la regla de ordenación alfabética se añadió después del sorteo.

Repetí el sorteo con la misma semilla. El orden de la captura de pantalla da como ganador a TheFox. Si pongo primero a ChristopherHX, tal como exige [la regla escrita posteriormente](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198), ChristopherHX gana. [Una segunda captura de pantalla](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) muestra a ChristopherHX aceptando el resultado. Lee ambos registros juntos y verás por qué seguir las instrucciones publicadas hoy da un ganador diferente.

</details>

### ¿Cuándo empezaron a planear el fork?

La declaración de cierre presentó una secuencia de hechos. Gitea no había aceptado las exigencias, por lo que un fork era la única opción que quedaba. ¿Cuándo habían empezado los organizadores a discutirlo?

En [uno de los hilos de planificación de Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), alguien tuvo la amabilidad de listar las propuestas por fecha. La introducción de [el borrador más antiguo](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) dice que Loïc Dachary escribió la mayor parte del plan del hard fork el **29 de octubre**, antes de que Gitea publicara su segundo post en el blog. A la mañana siguiente, [la página de estado de la carta abierta](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) todavía indicaba que los organizadores estaban esperando una respuesta.

No tiene nada de inusual tener un plan de contingencia. De hecho, [la actualización del 31 de octubre](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) dice que dejarían de lado la propuesta de hard fork del día 29. Lo que le [pidieron a Codeberg que alojara el 3 de noviembre](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) fue un soft fork que seguiría rastreando a Gitea.

Lo que me llamó la atención fue [un documento de planificación compartido](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) enlazado desde [la actualización de la tarde del 30 de octubre](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Me había estado preguntando cuánto influyeron las necesidades de ForgeFriends en la decisión de hacer un fork. Alguien había planteado una pregunta más directa.

> ¿Cuál es vuestro objetivo con el fork?

En [la versión guardada a las 11:03 p.m. CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), la entrada firmada por “loic” describe su deseo de contar con un proyecto activo y con una gobernanza sana donde pudiera impulsar la federación. Había estado manteniendo un fork de Gitea en ForgeFriends para sí mismo y para un puñado de personas más, en gran medida porque no podía usar GitHub. Terminó con esta frase.

> "Mi objetivo siempre ha sido trasladar el desarrollo hacia el upstream y puedo hacerlo con el fork de Gitea".

Unas líneas más abajo, [el plan de personal](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) detalla que loic dedicaría dos días y medio a la semana a pasar de ForgeFriends al nuevo fork. Más abajo, el borrador incluía la fusión de las funciones de federación en el calendario para el 3 de diciembre. Ese era el plan. ¿Cuándo podría alguien utilizarlas realmente?

### ¿A dónde fueron a parar el trabajo y la financiación tras el fork?

Empecemos por el código. En octubre, ForgeFriends todavía informaba sobre su sincronización semanal con Gitea. Para el [16 de noviembre](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/), el equipo ya estaba debatiendo un cambio a Forgejo. El informe ofrecía 2 razones. Los colaboradores tendrían menos fricción con servicios como GitHub, Crowdin y Discord. Y Forgejo le daba a la federación la prioridad que ForgeFriends quería.

[La retrospectiva del pasado junio](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) sitúa el cambio en diciembre de 2022.

El 7 de junio de 2023, alguien preguntó sobre el progreso del foro francés CHATONS. [Dachary respondió](https://forum.chatons.org/t/federation-de-forges/1869/40) que todavía no había nada que la gente pudiera usar. Estimó que poner en marcha Forgejo había desviado unos 9 meses de esfuerzo. En su opinión, el desvío valió la pena. Calculó que si se hubieran quedado con Gitea, muchas otras funciones habrían tenido prioridad sobre la federación. Ahora había un proyecto que la convertía en prioridad, y pensaba que eso ahorraría años.

Pensé que tendría que hurgar en el código de Forgejo para encontrar rastros de ForgeFriends. Entonces leí el [informe de Forgejo de mayo de 2024](https://forgejo.org/2024-05-monthly-update/). Para entonces, Forgejo incluso estaba alojando el sitio web de ForgeFriends. Había configurado organizaciones separadas para ForgeFriends y F3, y había asignado máquinas a ambas para ejecutar trabajos automatizados. El 14 de junio, Forgejo [fusionó el primer driver de F3](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Esta vez he comprobado los créditos. En enero, [Dachary escribió](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) que planeaba centrarse en F3 y ayudar a implementar el driver de Forgejo. Cuando [el driver aterrizó en junio](https://codeberg.org/forgejo/forgejo/pulls/3590), [el campo del autor de Git](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) decía Earl Warren.

¿Dónde aparecía el nombre de Dachary? En la segunda línea del [archivo que gestiona las incidencias](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Los 43 archivos Go del [directorio del controlador](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) incluían avisos de copyright para ambos hombres. Esas líneas no podían decirme cuánto había escrito cada uno. Sí demostraban lo fácil que era pasar por alto un nombre si solo se consultaba el campo de autor de Git.

<details>
<summary>¿Cómo circuló el código entre ForgeFriends y Forgejo?</summary>

¿Qué pasó con el repositorio de ForgeFriends? Para enero de 2025, [ForgeFriends tenía una API para espejar un archivo F3 remoto localmente](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). El 18 de marzo, [Forgejo actualizó gof3 a la versión 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). En el [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258), Earl Warren dijo que había tomado el cambio de ForgeFriends pero que había dejado fuera la API de espejado. Consideró que era demasiado arriesgado traerlo.

El commit original al que Warren enlazó ya no está disponible en esa dirección. Pero observad el orden de los acontecimientos en una rama superviviente de ForgeFriends. Contiene el mismísimo commit que Forgejo acababa de fusionar, seguido unos commits más tarde por [la API de mirroring en el lado de ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) y, después, por [una actualización de la 3.10.6 a la 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). Los proyectos compartieron la actualización mientras tomaban decisiones distintas sobre el lanzamiento de la funcionalidad.

En junio, Warren [actualizó las herramientas de línea de comandos](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) y volvió a dar crédito a ForgeFriends como la fuente.

</details>

En enero de 2026, un desarrollador identificado como limiting-factor estaba [trabajando en el reflejo de cambios hacia la forja original en ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). El 18 de agosto, el mismo nombre apareció en [el commit que eliminaba gof3 y el código relacionado de Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). La explicación fue sencilla. El código no estaba listo para producción. El trabajo podía continuar en un pull request separado hasta que hubiera una razón para lanzarlo.

Eso me hizo recordar la evaluación de Dachary sobre Gitea. Incluso Forgejo, que convirtió la federación en una prioridad, retuvo parte de este trabajo para no lanzarlo. **¿Qué cambios en Gitea se estancaron porque el código necesitaba más trabajo y cuáles se estancaron por quién los escribió?**

#### Otros 50.000 €

En [la página de actualizaciones del 2 de diciembre de la carta abierta](https://gitea-open-letter.coding.social/updates/), me volví a topar con los 50.000 €. El mismo financiador, NLnet. El mismo objetivo, la federación. Esta vez, se redirigía a los lectores a las ramas de características de Forgejo para seguir el trabajo.

Un momento. ¿No había expirado la subvención el 1 de octubre? ¿Cómo es posible que acabara de empezar en diciembre?

Volví al informe de subvención de Dachary. La pista estaba en un comentario posterior. Antes de que expirara la primera subvención, el equipo había solicitado una segunda. Al seguir el enlace en su respuesta, obtuve el nuevo número de proyecto, **2022-08-067**.

La [discusión sobre la solicitud del 28 de julio](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) seguía tratando sobre la incorporación de la federación a Gitea. Dachary enumeró a Gusted, Dodecahedron, 6543 y a sí mismo. Ya nos habíamos topado con Gusted en el hilo de las elecciones y en la carta. El [aviso del 24 de octubre](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) decía que el proyecto había superado la revisión. La cuantía seguía abierta a debate. Al día siguiente, Gitea anunció su empresa y Dachary [compartió la noticia de la aprobación de la solicitud](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) en el foro. Dos días después, la carta abierta empezó a recoger firmas.

Fíjense en las fechas. El 16 de noviembre, ForgeFriends ya discutía públicamente una transición hacia Forgejo. El 30 de noviembre, Dachary firmó el [memorándum de entendimiento](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) para el grupo que aún se llamaba Gitea. [El 1 de diciembre informó de haber recibido el documento refrendado por NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Al día siguiente, el sitio web de la carta vinculaba ese trabajo con Forgejo.

Busqué el número del proyecto para ver cómo se conectaba una aplicación a nombre de Gitea con Forgejo. [Cuando Forgejo publicó el memorando](https://codeberg.org/forgejo/sustainability/pulls/50), enlazó tanto la discusión original de la aplicación como la página del proyecto de NLnet. El memorando pedía la federación en Gitea. Los entregables podrían incluir cambios fusionados en Gitea, sus dependencias y herramientas de terceros, o nuevos paquetes de Go. Como firmante del grupo, Dachary era responsable de notificar los cambios a NLnet.

La propia web de NLnet también cambió. [En septiembre de 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) todavía mencionaba a Gitea. [Para febrero de 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) ya mencionaba a Forgejo. La [antigua dirección del proyecto](https://nlnet.nl/project/Federated-Gitea/) ahora redirige a [la página de Forgejo](https://nlnet.nl/project/Federated-Forgejo/). No he podido encontrar ninguna enmienda escrita por separado que detallara qué acordaron las partes y cuándo. El simple cambio de nombre no me da motivos para alegar un uso indebido de los fondos.

#### ¿Qué pasó con los otros 47.500 €?

[NLnet reserva la financiación](https://nlnet.nl/entrust/faq/) y paga bajo demanda una vez cumplidos los hitos acordados. Según el [informe de cierre de Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), se pagaron 2.500 € por parte del trabajo en herramientas de moderación. **Los 47.500 € restantes, o el 95%, no se reclamaron.** Ese dinero, para empezar, nunca llegó a Forgejo. [La explicación de cierre](https://codeberg.org/forgejo/sustainability/pulls/68) dice que NLnet era libre de utilizarlo para otros proyectos. No he encontrado un desglose de a dónde fue a parar después.

¿Quién recibió los 2.500 €? El resumen no menciona ningún nombre, pero enlaza al [PR que permitió a los usuarios bloquear otras cuentas](https://codeberg.org/forgejo/forgejo/pulls/540). Eso me llevó de vuelta a Gusted, el octavo firmante. En enero de 2024, [Gusted escribió](https://codeberg.org/forgejo/sustainability/pulls/34) que la mayor parte del trabajo era voluntario y que NLnet había pagado por la función de moderación. [El mismo cambio](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) le puso una cifra: 2.500 €.

¿Dejar 47.500 € sobre la mesa significa que Forgejo tenía más dinero del que sabía cómo utilizar?

No lo creo. Una subvención no reclamada nos dice muy poco sobre la capacidad de un proyecto para pagar los salarios del año que viene. **¿Por qué, entonces, los 50.000 € no utilizados en la primera ronda fueron prueba de que los mantenedores de Gitea tenían dinero de sobra?**

<details>
<summary>¿Por qué hay otra solicitud de 50.000 €?</summary>

[Una discusión de solicitud aparte](https://codeberg.org/forgejo/sustainability/issues/1) distingue la subvención para federación, que ya había pasado la revisión, de una nueva propuesta para apoyar el desarrollo de Forgejo. El 1 de diciembre era la fecha límite. La solicitud revisada fue [presentada de nuevo el 25 de noviembre](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) como 2022-12-035. [Ese proyecto tiene su propia página](https://nlnet.nl/project/Forgejo/). La financiación que Dachary describió para su empleador, las 2 rondas de financiación para federación y esta solicitud no pueden sumarse como si fueran sus ingresos personales.

</details>

### La entrada del blog sobre los 50.000 € también estaba en los planes.

He vuelto a consultar [el borrador del plan de acción de la noche del 30 de octubre](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). Había un esquema para una entrada de blog que ya había leído.

El primer compromiso en el calendario, el 31 de octubre, era publicar un artículo sobre la sostenibilidad pasada, presente y futura de Gitea. Un punto de debate fue que se habían recaudado más de 50.000 € para salarios y se habían desperdiciado porque no había nadie disponible. El esquema incluso proporcionaba la conclusión. Gitea podía permitirse personal a tiempo completo. Lo que le faltaba era gente dispuesta a aceptar los puestos.

Al día siguiente, Dachary publicó [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [La actualización de ese día](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) también enlazaba a la entrada. ¿Recordáis los 50.000 € sin gastar al principio de este artículo? El día anterior a que apareciera la publicación, el borrador del plan de acción de los organizadores para el fork ya lo incluía como prueba de que Gitea tenía dinero suficiente.

Loïc Dachary escribió [el primer borrador de la carta](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) y [la declaración de cierre](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) que declaraba que no había alternativa a un fork. El 2 de diciembre, [remitió a los lectores a las ramas de características de Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) para seguir el trabajo sobre la subvención de 50.000 €. El 15 de diciembre, [colocó el anuncio de lanzamiento de Forgejo por encima de la carta](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[Las reglas de NLnet](https://nlnet.nl/entrust/faq/) permitían la participación de empresas. No encontré ningún indicio de que NLnet tuviera previsto retirar la financiación porque Gitea hubiera constituido una empresa. En cuanto a lo que Dachary esperaba conseguir con el fork, ya lo había dejado por escrito.

Eso me devuelve a la carta abierta. **Cuando los organizadores presentaron sus exigencias en nombre de la comunidad de Gitea, ¿en nombre de qué intereses estaban hablando?**

## Parte IV — Tras el lanzamiento de Forgejo

### ¿Había que ceder los derechos de autor para contribuir?

En octubre de 2023, comenzó otro desacuerdo entre los dos proyectos con un comentario en la cabecera de un archivo fuente.

El equipo de Forgejo envió un parche de seguridad a Gitea. Tres archivos del parche se abrieron con dos avisos de copyright: uno acreditaba a los autores de Gitea y otro a los de Forgejo. Un mantenedor de Gitea, techknowlogick, pidió que se eliminara la segunda línea.

Luego explicó el porqué. En [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833), dijo que estaba solicitando una “copyright assignment” (“cesión de derechos de autor”). Si yo hubiera enviado ese parche, habría tenido la misma duda que el contribuidor. ¿Desde cuándo corregir un error significa ceder los derechos de autor de mi código? ¿Dónde estaba escrita esa norma?

[El 5 de octubre, techknowlogick respondió en Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Dijo que quizá había usado el término equivocado. Intentaba explicar por qué Gitea utilizaba un aviso estándar para los archivos nuevos. Si cada persona que editara un archivo añadiera una línea, dijo, algunos archivos podrían empezar con más de 1000 líneas de comentarios.

El 9 de octubre, [el colaborador confirmó](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) que el autor original, Gusted, había dado permiso para eliminar el aviso de Forgejo. El colaborador lo hizo bajo protesta. [El commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) realizó el mismo cambio en los 3 archivos. Solo se eliminó la línea marcada con un signo menos.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Eso nos indica qué nombre permaneció en el archivo. Para averiguar si el autor cedió algún derecho, necesitamos saber qué aceptó el autor al contribuir con el código.

La [guía de Gitea en aquel momento](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) exigía un aviso de copyright de Gitea en los archivos nuevos. El [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) pedía a los colaboradores que confirmaran que tenían el derecho de enviar el código bajo la licencia aplicable. Ninguno de los 2 documentos les exigía transferir la propiedad a Gitea.

Tan solo 18 días después de que el mantenedor explicara qué había querido decir con su desafortunada elección de palabras, Forgejo anunció solemnemente en su [informe mensual](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) que contribuir con código a Gitea ahora requería la cesión de derechos de autor.

El informe detalló por qué el colaborador eliminó el aviso de copyright de Forgejo. No dijo ni una palabra sobre la aclaración del mantenedor.

Aquí está la parte curiosa. Si seguís el enlace que Forgejo puso en las palabras “require a copyright assignment” (requieren una cesión de derechos de autor), encontraréis [la propia aclaración del mantenedor](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) allí mismo, en la discusión.

**Las palabras del mantenedor dieron a los colaboradores motivos de sobra para preguntarse si Gitea había cambiado su política. El informe de Forgejo dio por sentada esa cuestión.** La [página de comparación](https://forgejo.org/compare-to-gitea/) repite la afirmación. Si esta es la política de Gitea, ¿qué cláusula de [los términos de contribución](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) exige que los autores cedan sus derechos de autor?

### ¿Cómo pasó «con prioridad» a ser «solo para clientes»?

En la [página de comparación de Forgejo](https://forgejo.org/compare-to-gitea/) me encontré con otra frase.

> Advance notice of security releases is for **customers only**.

Solo los clientes reciben avisos anticipados de las actualizaciones de seguridad.

Por suerte, también esta vez citaron la fuente. Abrí la [página de precios de Gitea archivada el 24 de noviembre de 2023](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) y encontré el servicio en cuestión.

> Priority security bug fix notifications

Notificación prioritaria de las correcciones de seguridad.

**«Priority», con prioridad. «Customers only», solo para clientes.**

Creo que no hace falta explicar la diferencia.

Cualquiera puede consultar [los avisos de seguridad de Gitea](https://github.com/go-gitea/gitea/security/advisories) en GitHub y [suscribirse a las notificaciones de nuevas versiones](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Tres días después de que se archivara la página de precios, Gitea [publicó las versiones 1.21.1 y 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) y detalló las correcciones de seguridad.

De paso, le dio las gracias al equipo de Forgejo.

Claro que recibir el aviso el día del lanzamiento y recibirlo con antelación son dos cosas distintas. ¿Con cuánta antelación se avisaba a los clientes de pago? ¿De verdad nadie más podía enterarse antes? No encontré respuesta a ninguna de las dos preguntas en la página de precios que citaba Forgejo.

### ¿Sigue valiendo un «me gusta» si cambia la propuesta?

¿Recordáis la carta abierta, donde los nombres permanecían fijos mientras aparecía más texto sobre ellos? Cuando Forgejo tuvo que decidir si realizar un fork, alguien planteó de hecho la cuestión de si volver a las personas que ya habían dado su consentimiento. Fue Earl Warren, quien [escribió la propuesta](https://codeberg.org/forgejo/governance/issues/58).

El 14 de enero de 2024, Warren pidió a la gente que diera un pulgar arriba a la propuesta si estaba de acuerdo y que dejara un comentario si tenía dudas. [Un colaborador de Shields.io](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) explicó que el mismo código podría obtener datos para las insignias tanto de Gitea como de Forgejo. ¿Acabarían manteniendo 2 integraciones? El 21 de enero, Warren [añadió un compromiso para intentar mantener las APIs compatibles](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) y lo consultó con la persona que había planteado el problema. [Eso resolvió su duda](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

¿Qué pasa con las personas que ya le habían dado su visto bueno? [Warren les dijo a otros 2 desarrolladores](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) que, por ahora, solo ellos 3 tendrían que cumplir con ese compromiso. Todos los demás saldrían beneficiados, así que no vio necesidad de pedir a los partidarios anteriores que volvieran a leer la propuesta. Invitó a los 2 desarrolladores a decir si estaban en desacuerdo.

La [guía de toma de decisiones](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) de Forgejo sugiere preguntar a todo el mundo si puede aceptar la propuesta revisada. [Aclara desde el principio](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) que el procedimiento es opcional. Por suerte, Warren registró las adiciones al final de la propuesta. Podemos cotejar esas fechas con los [marcas de tiempo de las reacciones](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

De los 41 pulgares arriba que pude ver, 10 eran anteriores al compromiso del 21 de enero. Para cuando Warren [añadió planes para rastrear los commits de Gitea el 26 de enero](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), la cifra había subido a 14, incluyendo aquellos 10 iniciales. Es muy posible que esos primeros partidarios hubieran leído y estado de acuerdo con cada cambio. **Pero ¿cuántas personas leyeron la versión final y dijeron que sí? Contar pulgares arriba no te lo dirá.**

Hubo otro cambio que podrías pasar por alto incluso si volvieras atrás y leyeras toda la propuesta de nuevo.

La [instantánea del 18 de enero](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) distinguió la práctica de la implementación. Los desarrolladores podrían probar el nuevo flujo de trabajo a partir del 14 de enero. El acuerdo se documentaría, como pronto, el 14 de febrero. La fusión final de todas las ramas de características esperaría hasta la próxima versión principal o hasta el 1 de marzo, lo que ocurriera primero. La [instantánea del 9 de febrero](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) seguía ofreciendo el mismo cronograma.

Despládate por esa misma página. En un [comentario del 6 de febrero](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115), Warren dijo que había preguntado en el chat de desarrollo y que no había recibido objeciones. Consideró que el acuerdo era definitivo. La implementación podía comenzar de inmediato, dejando los tiempos en manos de quienes realizaran el trabajo. Cuatro días después, el [PR #2319 fusionó todas las ramas de características](https://codeberg.org/forgejo/forgejo/pulls/2319). El 1 de marzo aún estaba a semanas de distancia. El siguiente lanzamiento principal [se publicó el 23 de abril](https://forgejo.org/2024-04-release-v7-0/).

**Imagina leer la propuesta el 9 de febrero y pensar que tenías hasta la semana siguiente para dar tu opinión. El código se fusionó a la mañana siguiente.**

### ¿Aceptó Gitea únicamente los arreglos más triviales de Forgejo?

Bajo el apartado [“Timing” en la propuesta de hard fork](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58), Warren argumentó que había poca cooperación que perder. Solo los arreglos de errores más triviales de Forgejo habían llegado a Gitea, escribió. Las funcionalidades se estancaban, se reescribían o se rechazaban.

Su enlace de respaldo apuntaba a [sus propios pull requests en Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Lo seguí y encontré una funcionalidad que él mismo había escrito.

El 10 de septiembre de 2023, Warren abrió [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Su ejemplo mostraba una búsqueda de una cuenta de sistema, la que publica en nombre de trabajos automatizados, que devolvía 83 usuarios. Quería que las aplicaciones externas pudieran buscar esa cuenta directamente. [La cronología del issue](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) muestra a Warren aplicando la etiqueta `enhancement/feature` ese mismo día. Cuatro días después, Forgejo cerró el issue con [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

El 13 de noviembre, Gitea fusionó el [PR #28013 de Warren](https://github.com/go-gitea/gitea/pull/28013). Él había incluido el ID del commit que aplicó mediante cherry-pick desde Forgejo. Descargué los parches de [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) y de [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) y los comparé. Los dos sitios abreviaron los IDs de los objetos Git en los encabezados del diff con longitudes distintas. Los cambios en ambos archivos, incluyendo los tests, eran idénticos. El 12 de diciembre, las [notas de la versión 1.21.2 de Gitea](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) lo incluyeron bajo la sección “Enhancements”.

También se podría calificar razonablemente como una corrección de errores. Pero ambos proyectos lo clasificaron como una mejora, y Gitea aceptó el parche sin cambios y lo lanzó. El 3 de febrero, Warren [repitió la afirmación sobre los arreglos triviales](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) en una discusión específicamente sobre la cooperación entre los dos proyectos.

Aquí lo que importa es quién fue a buscar el código. Warren llevó el parche a Gitea él mismo. Este ejemplo no nos dice nada sobre si los mantenedores de Gitea fueron a buscar parches en Forgejo. Pero la propuesta también planteaba 3 posibles resultados para las funcionalidades enviadas *upstream*. **¿Cuál describe su propia contribución? ¿Estancada, reescrita o rechazada?**

### ¿Cómo es que un arreglo conjunto acabó convirtiéndose en 2 pull requests?

¿Alguien ha tenido realmente problemas para trabajar con un mantenedor de Gitea debido a sus vínculos con Forgejo? En esa misma discusión, [algernon describió lo que le ocurrió](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Dijo que había dedicado un tiempo considerable a investigar un problema de base de datos, solo para ver cómo su trabajo era reescrito sin darle crédito porque tenía un contrato con Codeberg.

Git permite tener dos ramas cuyos nombres solo difieren en las mayúsculas. Algunas bases de datos tratan esos nombres como idénticos. El 29 de diciembre de 2023, el mantenedor de Gitea wxiaoguang [preguntó si podía trabajar en la solución junto a algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon aceptó](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Unas horas más tarde, [le dijo a wxiaoguang en el PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) que la invitación estaba en camino y que podía editar el código como mejor le pareciera.

Más tarde ese mismo día, la conversación dio un giro en otro sitio. En [una copia archivada del hilo de Forgejo](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), la respuesta de algernon cita a alguien quejándose de que sus comentarios no paraban de ser borrados. Si este también desaparecía, lo tomaría como una negativa a cooperar. algernon les pidió que trabajaran con él en GitHub para dejar lista la corrección para Gitea. Él se encargaría de la parte de Forgejo.

Al día siguiente, [wxiaoguang escribió en GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) que su comentario había sido borrado de nuevo y que no tocaría el parche. [Más tarde detalló](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) su deseo de mantener la distancia con Forgejo, subrayando que hablaba por sí mismo y que no podía hablar en nombre de la comunidad de Gitea. La cita que ha sobrevivido no puede decirnos quién borró qué comentarios. Su propia cuenta sí nos indica que los desacuerdos técnicos por sí solos no explican por qué ambos tomaron caminos separados.

El 10 de enero, algernon cerró [#28651](https://github.com/go-gitea/gitea/pull/28651) él mismo. Poco más de cuatro horas después, Lunny fusionó [el #28662 de wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). El commit de fusión no incluía a algernon como coautor. Las implementaciones también diferían. Por ejemplo, algernon dejó explícitamente fuera del alcance Microsoft SQL Server. La segunda propuesta lo incluía.

Entonces, ¿qué versión acabó utilizando Forgejo? El 21 de enero, [algernon informó de vuelta](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) que la solución de Gitea parecía abordar el problema, aunque seguía teniendo reservas sobre la cobertura de las pruebas. Para el día del fork, las [comprobaciones de la colación de la base de datos de Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) eran byte por byte idénticas a [el archivo que Gitea había fusionado](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Dos desarrolladores acordaron escribir un único fix juntos. Acabaron escribiendo 2. Y ambos proyectos terminaron utilizando el mismo.**

### ¿A dónde se ha ido la otra respuesta?

Hay otro intercambio sobre los comentarios eliminados en la propuesta del *hard fork*. Para seguirlo, necesitas tener dos pestañas abiertas.

El 3 de febrero de 2024, [CactiChameleon9 le preguntó a Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) si la afirmación de que Gitea solo aceptaba correcciones triviales era una exageración. La mayoría de los pull requests cerrados que había revisado parecían tener explicaciones razonables. [Warren dio dos ejemplos](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) y remitió a los lectores a una discusión aparte sobre la cooperación entre los proyectos.

CactiChameleon9 le siguió hasta allí. En [su respuesta en el segundo hilo](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), admitió que no había revisado cada PR. Luego, volvió a enlazar una respuesta del hilo original y afirmó que coincidía con lo que había visto. Una edición posterior señalaba que la respuesta había sido moderada. Si sigues ese enlace, [la propuesta archivada](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) muestra un aviso de eliminación donde cabría esperar encontrar la respuesta.

Otro participante, [KN4CK3R, resumió el problema](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Alguien planteó una pregunta. Warren respondió A, otra persona respondió B, y entonces B desapareció. [Cyborus replicó](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) que la publicación fue eliminada porque su autor estaba baneado, independientemente de lo que dijera el mensaje. Al día siguiente, [Codeberg informó de más eliminaciones](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) por publicar repetidamente el mismo mensaje en desafío a un baneo del proyecto. El equipo de moderación de Forgejo recibió una copia.

[En el segundo hilo, Warren escribió](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) que un mantenedor de Gitea baneado a finales de 2023 había publicado en ambos sitios. Para él, aquello era en sí mismo una señal de lo mal que se había roto la cooperación. Pero volvamos a la persona que hizo la pregunta. **¿Con qué estuvieron de acuerdo?** Entre las 2 pestañas podéis leer su respaldo y el motivo de la eliminación. Lo único que no podéis leer es la respuesta que respaldaron.

### ¿Qué entendía Forgejo por «desarrollado de forma independiente» (developed independently)?

Antes de [anunciar el hard fork en febrero de 2024](https://forgejo.org/2024-02-forking-forward/), Forgejo [seguía la rama de desarrollo de Gitea cada semana](https://gitea-open-letter.coding.social/updates/). Lo que cambió fue la forma de hacerlo. Anteriormente, Forgejo reaplicaba sus cambios sobre el código más reciente de Gitea. Ahora seleccionaba cambios individuales para integrarlos. Quién elige los parches y quién los escribió son dos cuestiones distintas.

Así es como Forgejo se describía en su [página de comparativa del 2 de diciembre de 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> A principios de 2024, Forgejo se desarrolla de forma independiente a Gitea, como un "hard-fork".

Desplázate hacia abajo en esa misma página hasta una pregunta sobre dónde enviar un parche. La respuesta dice que los colaboradores de Forgejo revisan regularmente Gitea en busca de commits para traerlos de vuelta.

¿Con qué frecuencia? [El informe de marzo](https://forgejo.org/2024-03-monthly-update/) fue bastante específico. **Cada semana. Dos personas compartían el trabajo y el equipo había desarrollado una herramienta para automatizar parte del mismo.**

Pensé que la segunda frase podría haberse añadido después. [El historial del sitio web](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) muestra que ambas se escribieron al mismo tiempo. El 8 de febrero fue la fecha del autor. El cambio [se integró en la rama principal del sitio web el 15 de febrero](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). En [esa versión de la página](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), la línea 57 decía que el desarrollo era independiente. La línea 73 decía que los colaboradores revisaban Gitea regularmente en busca de commits para traerlos.

Diez meses después, [el 11 de diciembre](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), un lector lo citó y sugirió que se explicaran ambas partes de la historia. Forgejo era un proyecto independiente y fusionaba cambios de Gitea de forma selectiva. [La respuesta de aquel día](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definió el desarrollo independiente como la libertad de decidir cómo cambiar el código sin pedir permiso a nadie.

Si el punto era “we make our own technical decisions” (“nosotros tomamos nuestras propias decisiones técnicas”), ¿por qué decía el sitio web “developed independently of Gitea” (“desarrollado independientemente de Gitea”)? Para enterarse del flujo constante de parches provenientes de Gitea, los lectores tuvieron que llegar hasta una pregunta sobre dónde enviar un pull request.

Dos días después, Forgejo [eliminó la frase](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). La [explicación de la edición](https://codeberg.org/forgejo/website/pulls/514) atribuye explícitamente el cambio a [aquella discusión](https://codeberg.org/forgejo/discussions/issues/251) y describe cómo el uso de la misma palabra para la gobernanza técnica y las dependencias de código podría confundir a los lectores. Para el [14 de diciembre](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/), la página indicaba que las bases de código habían comenzado a divergir.

**Sería un error decir que Forgejo nunca reveló de dónde procedían los parches. Pero si ambas afirmaciones estuvieron en la página desde el principio, ¿por qué dejar que los lectores las unan por su cuenta? Forgejo decidió por sí mismo qué cambios tomar de Gitea cada semana.**

<details>
<summary>¿Por qué fechar el hard fork en febrero de 2024?</summary>

El [segundo relato del aniversario](https://forgejo.org/2024-10-monthly-update/) sitúa el hard fork en marzo de 2023, el [tercero](https://forgejo.org/2025-10-monthly-report/) en marzo de 2024. Yo utilizo **febrero de 2024** porque [el informe de ese mes](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) describía el cambio como completado y [las notas de la versión v7](https://forgejo.org/2024-04-release-v7-0/) también lo sitúan en febrero.

</details>

### Las mismas ocho líneas. ¿Por qué figura otro autor?

Para ver qué le ocurrió a un parche en su trayecto de Gitea a Forgejo, elegí uno lo suficientemente pequeño como para revisarlo a simple vista.

En marzo de 2024, wxiaoguang escribió una pequeña utilidad mientras trabajaba en una prueba de webhook para Gitea. Se llama `IfZero`. Devuelve un valor por defecto cuando el valor suministrado es cero. 8 líneas, incluyendo el comentario.

```go
// IfZero returns "def" if "v" is a zero value, otherwise "v"
func IfZero[T comparable](v, def T) T {
	var zero T
	if v == zero {
		return def
	}
	return v
}
```

Aquí tenéis [el commit original de Gitea](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Abrid [el commit de septiembre de Forgejo](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) y encontraréis esas mismas 8 líneas, hasta en la puntuación del comentario. El commit de Gitea también cambió un test. Forgejo solo tomó la función.

Ahora observemos los dos registros de Git.

| | Gitea | Forgejo |
|---|---|---|
| Autor | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

El mensaje de commit de Forgejo incluye `43de021…`, el ID del commit original de wxiaoguang. Se puede rastrear hasta la fuente. Pero si se cuentan las contribuciones por autor y coautor, como hice al principio de este artículo, **Earl Warren se lleva el mérito del commit de Forgejo. La persona que escribió las 8 líneas no recibe nada en ese recuento.**

Esta era la segunda vez que la función llegaba a Forgejo. En marzo, [el mensaje de commit del primer port](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) señalaba a wxiaoguang como el autor original. Ese cambio fue [revertido rápidamente](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Cuando la función regresó en septiembre, el mensaje incluía el ID del commit upstream en lugar del nombre. La función fue [eliminada de nuevo más tarde](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### ¿Significa portar un parche cambiar al autor?

Git tiene campos separados para la persona que escribió un cambio y la persona que lo realizó mediante un commit en el repositorio. Cuando una persona escribe el código y otra lo porta, hay espacio para ambos nombres.

Forgejo ha hecho exactamente eso. En [otro port de Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d), Eric Hawicz es el autor y Michael Jerger es el committer. Incluso el crédito de coautor para wxiaoguang del [commit original](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) ha sobrevivido.

¿Y qué pasa con las firmas digitales? [El informe de diciembre de 2024 de Forgejo](https://forgejo.org/2024-12-monthly-update/) explica que la persona que porta un parche puede firmar el nuevo commit con su propia clave. Una firma cubre un commit concreto. No puedes trasladarla a un commit distinto y esperar que se verifique. Git puede seguir registrando quién escribió la función de forma separada a quién firmó el nuevo commit. **Eso explica el cambio de firma. Deja el cambio de autor sin explicar.**

<details>
<summary>Dos adaptaciones más y un identificador que apunta al commit equivocado</summary>

Otros 2 ports requirieron más juicio. Cuando [el cambio del nombre de usuario reservado](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) llegó a [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), el porter descartó los cambios en 1 archivo de prueba porque los proyectos tenían reglas distintas sobre los puntos en los nombres de usuario. Para [los cambios del avatar](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [el port de Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) omitió la refactorización y tomó un test de otro PR. Ambos mantuvieron el commit ID de upstream. Ambos pasaron de wxiaoguang en el campo de autor a Earl Warren. En estos casos, el porter realizó trabajo adicional y los parches difieren.

Y a veces, incluso el hash es incorrecto. [Un arreglo de submódulos en Forgejo](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) enlaza al [commit combinado de Gitea](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa) correcto, para luego afirmar que solo tomó el primer parche, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). Ese enlace te lleva a un cambio sobre el inicio de sesión con un token, el padre del commit combinado. La [serie de cinco parches](https://github.com/go-gitea/gitea/pull/32571.patch) comienza en realidad con [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). Ahí es donde está el arreglo del submódulo.

</details>

¿Recordáis los dos avisos de copyright en el controlador F3? Se me pasó el nombre de Dachary en el campo de autor de Git, pero pude encontrarlo simplemente abriendo el archivo.

Volvamos a esas 8 líneas. La persona que seleccionó una función útil y la trasladó merece crédito. **¿Por qué tendría que llevarme el ID de un commit a otro repositorio para averiguar quién lo escribió?**

#### ¿Quién se llevó el mérito de esos 500 commits?

¿Recordáis la subvención para la federación que solo desembolsó 2.500 €? [El informe de cierre](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) también mencionaba una funcionalidad que ya se había integrado en el código. Ponías una estrella a un repositorio en un sitio y otro sitio podía detectar la actividad. El enlace me llevó a [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), abierto por Michael Jerger.

Meses antes, mientras discutía cómo dividir el pull request, Jerger había [preguntado cómo preservar la información de autoría original](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

El 6 de junio de 2024, Earl Warren [aprobó el PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) y lo fusionó en la rama de desarrollo. Más de 500 commits aterrizaron de golpe. Tal como [explicó aquel día](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), había elegido la opción de merge incorrecta y el resultado hacía que el historial fuera difícil de leer. Desactivó temporalmente la protección de la rama, retrocedió la rama al punto en el que estaba antes del merge, subió los cambios como un único commit y restauró la protección.

El propio Warren había [anunciado esas protecciones cuatro meses antes](https://codeberg.org/forgejo/discussions/issues/119). También [abrió un debate aparte](https://codeberg.org/forgejo/discussions/issues/173) para informar sobre la reversión. Comparé la versión aprobada con la final. Los hashes del árbol de Git coincidían exactamente. El código no había cambiado. Para cuando [se cerró el debate](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), ningún colaborador había informado de verse afectado.

¿Qué pasó con los nombres por los que Jerger había preguntado?

[El commit que permaneció en la rama](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) lista a Earl Warren tanto como autor como committer. Si expandes el mensaje, aún puedes leer 527 entradas del historial original. Apartando 21 merges, las 506 entradas restantes contienen cinco nombres. Michael Jerger es responsable de 253 de ellos. El nombre de Warren aparece en 2 merges.

Apliquen el método que utilicé al principio de este artículo, contando cada commit una sola vez por autor o coautor, y Warren recibe 1 crédito por este cambio. Los otros 5 no reciben ninguno. Sus nombres aparecen en el cuerpo del mensaje, pero ninguno figura en un trailer `Co-authored-by`. Cuando Forgejo [añadió posteriormente coautores a sus estadísticas de contribuyentes](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), ese fue el campo que leyó.

Un detalle importa aquí. Warren rehizo este merge manualmente desde la línea de comandos. La [interfaz web](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) de Forgejo ya podía completar los nombres de los coautores, aunque [la configuración por defecto](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) solo cubría 50 commits. Un historial tan largo habría requerido, de todos modos, una revisión manual.

Un año después, me topé con los mismos dos nombres en [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) y [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Esta vez Jerger era el autor de los 3 commits y Warren el committer. Revisé los 8 commits de Gitea marcados explícitamente como cherry-picked en esos mensajes. Cada autor original aparecía en la lista de co-authors correspondiente.

Entiendo por qué alguien querría hacer un squash de más de 500 commits en uno solo. **Pero si en el mensaje había espacio para las 527 entradas del historial original, ¿por qué no hubo una línea de crédito para cada una de esas 5 personas?**

### El aviso de licencia que desapareció

Un lector puede rastrear un parche a través de Git. Alguien que descargue un archivo fuente puede que nunca abra el registro de commits. ¿Qué avisos de copyright y de permisos viajan realmente con el código?

Hay una razón por la que el cambio ocurrió cuando ocurrió. En [junio de 2023](https://forgejo.org/2023-06-copyleft/), Forgejo afirmó que cada archivo mantendría su propia licencia cuando el proyecto en su conjunto realizara el cambio. [El acuerdo adoptado en octubre](https://codeberg.org/forgejo/governance/pulls/24) se decidió por GPLv3 o posterior, con el cambio de licencia previsto para cuando una contribución así lo requiriera.

El 26 de julio de 2024, Warren envió [un cambio para limpiar las imágenes de los contenedores](https://codeberg.org/forgejo/forgejo/pulls/4698). [Le dijo a un revisor](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) que estaba a la espera del cambio de licencia. Si eso tardaba demasiado, volvería a la licencia MIT. El 22 de agosto, [el cambio de licencia](https://codeberg.org/forgejo/forgejo/pulls/4737) se implementó primero. El código de limpieza llegó poco más de un minuto después.

En agosto de 2024, [Forgejo anunció el cambio a GPLv3 o posterior](https://forgejo.org/2024-08-gpl/). Sus propias [notas de la versión 9](https://forgejo.org/2024-10-release-v9-0/) indicaban que la mayor parte del código seguía bajo licencia MIT. Eso hace que valga la pena preguntarse qué recibió realmente alguien que descargó la versión 9.

[La licencia MIT de Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) permite la modificación y la sublicencia. También establece que los avisos de copyright y de permiso **deberán incluirse** en las copias o en partes sustanciales del software. Mantener dichos avisos es una condición de la licencia.

[El antiguo archivo raíz](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) situaba los nombres de los autores de Forgejo, Gitea y Gogs directamente encima de los términos MIT. [El commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) sustituyó ese archivo por la GPL. El [archivo fuente de Forgejo 9.0.0](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) todavía contiene **1.119 archivos Go** que presentan avisos de copyright de Gitea y que son idénticos byte a byte a archivos en las mismas rutas en [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). De esos, 1.115 dicen explícitamente MIT.

La licencia MIT no establece que los avisos deban figurar en el archivo `LICENSE` en la raíz del repositorio. Forgejo podría haber adoptado la GPL y mantenido los avisos originales de copyright y de permiso MIT juntos en un archivo separado, con una nota que explicara qué código cubren.

Descargué las versiones oficiales de los lanzamientos de código fuente para la [versión 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) y la [versión 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Ambas incluyen un archivo que no obtendrás al descargar el tag del repositorio, `public/assets/licenses.txt`. Es a donde te dirige el [enlace de Licencias en el pie de página](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28). ¿Habían movido el aviso antiguo allí?

Busca ese archivo en la versión 9 "The Gitea Authors" (Los autores de Gitea) y obtendrás 3 resultados. Fíjate en los encabezados que aparecen encima. Uno es para actions-proto-go, otro para el Gitea SDK y otro para un paquete en nektos/act. La versión 8 tenía una cuarta entrada, para el [módulo LFS de Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

¿Por qué desapareció uno? El mismo commit que cambió la licencia añadió `--ignore code.gitea.io/gitea` al [comando que recopila las licencias](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) y [puso el texto GPL de Forgejo primero](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren explicó](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) que la herramienta tenía problemas con dos proyectos que usaban el mismo nombre de paquete de Go bajo licencias distintas. [El propio archivo de licencia de LFS](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) sigue dando crédito tanto a Gitea como a los contribuyentes de LFS. Es byte a byte idéntico en ambas versiones. Lo que desapareció fue su entrada en la lista.

<details>
<summary>De la versión 8 a la 17.0.3, ¿en qué archivos de código fuente busqué el aviso original?</summary>

Luego busqué el aviso completo desde la raíz del repositorio de Gitea, ignorando espacios, puntuación y mayúsculas. En la versión 8, la única coincidencia fue el `LICENSE` de la raíz. En la versión 9, no encontré ninguna coincidencia ni en el archivo de la etiqueta ni en la versión oficial de la fuente con la lista generada.

¿Alguien lo ha vuelto a poner? He realizado la misma comprobación en dos lanzamientos oficiales publicados el 10 de diciembre de 2026, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) y [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Ninguno contenía una copia intacta del aviso original. Ambas versiones de la página enumeraban “The Gitea Authors” (Los autores de Gitea) dos veces, bajo actions-proto y el SDK.

</details>

**Entonces, ¿dónde se encuentra exactamente el aviso de la propia licencia MIT de Gitea?**

Hay un ejemplo más pequeño en [un test de Gitea](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [copió el test en un archivo existente](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) sin trasladar la línea de copyright de Gitea del archivo origen. Esta vez, el crédito del autor de Git sobrevivió.

**Forgejo puede adoptar la GPL para su propio proyecto. Siempre que distribuya copias o partes sustanciales de Gitea, seguirá teniendo la obligación de incluir los avisos originales de copyright y las licencias MIT.**

Hay menos margen de interpretación en las etiquetas de las licencias. En [un árbol posterior de Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 archivos Go utilizan identificadores ausentes en la [lista de SPDX](https://spdx.org/licenses/). Sesenta dicen [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), uno dice [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go) y [uno añade un punto](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). La ortografía estándar para la versión 3 o posterior es [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### ¿Cómo es posible que una librería desaparezca de la lista de licencias?

En diciembre de 2025, el desarrollador de Forgejo Gusted [planteó una cuestión práctica](https://codeberg.org/forgejo/discussions/issues/431). Algunos archivos en Forgejo habían pasado por las manos de desarrolladores de Gogs, Gitea y Forgejo. ¿Debería cada lector tener que rebuscar en el historial de Git para averiguar qué código estaba leyendo y qué licencia se aplicaba?

Seis meses después, mientras investigaba la licencia de una librería ajena al asunto, descubrió un vacío en la lista generada automáticamente.

Abre la [lista de dependencias de Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) junto con [su inventario de licencias de Go](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Busca exif-terminator, una librería utilizada para eliminar metadatos de las fotos de avatar. Está en el primer archivo pero falta en el segundo. He comprobado desde la 13.0.0 hasta la 13.0.5, desde la 14.0.0 hasta la 14.0.5 y desde la 15.0.0 hasta la 15.0.3. **Las 16 versiones presentaban la misma omisión.**

<details>
<summary>La biblioteca faltaba en las listas de 16 versiones. ¿Por qué no se vio el aviso de la herramienta al compilar?</summary>

[El comando de compilación](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) descartaba la salida de error de la herramienta y permitía que la compilación continuara incluso si el comando fallaba. Ese comportamiento [era anterior al cambio a la GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). El 16 de junio de 2026, [Gusted volvió a activar la salida](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). La herramienta reconoció la librería y la incluyó en la lista de prohibidas. Al día siguiente, Forgejo [fusionó un cambio para eliminar la funcionalidad](https://codeberg.org/forgejo/forgejo/pulls/13105). Para la versión [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod), la librería también había desaparecido de la lista de dependencias.

También he desempaquetado las versiones oficiales de las fuentes para [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) y [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). Las 3 incluían el propio archivo de la licencia AGPL de la librería. Ninguna mencionaba la librería en la página de licencias.

</details>

¿Acaso el hecho de que una herramienta marque una librería como prohibida resuelve la cuestión legal? La [Sección 13 de la GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) permite expresamente combinar una obra con código AGPLv3, siempre que se cumplan los requisitos aplicables de interacción en red. **Lo que sí podemos verificar es que los lectores no pudieron encontrar la librería en la página de licencias, y que el proceso de compilación mantuvo la advertencia de la herramienta fuera de la vista de los desarrolladores.**

## Parte V — La misma vara de medir

Lo que molestó a los firmantes de la carta en 2022 fue enterarse de lo que había pasado con el nombre de Gitea solo cuando la transferencia ya se había completado. Creo que tenían razón. Me gustaría que se prestara el mismo cuidado a los nombres vinculados al código. Alguien que descargue Forgejo debería ser capaz de abrir un archivo y ver el trabajo de quién ha recibido y bajo qué términos.

La carta pedía a Gitea que respetara a la comunidad y explicara las decisiones importantes de forma abierta. Me gustaría que los organizadores nos dijeran quién les pidió que hablaran en nombre de la comunidad. ¿Cuántas personas firmaron las declaraciones añadidas por encima de sus nombres?

Desde la carta abierta hasta el archivo de código fuente, lo que me importa es qué nombre acompaña a qué palabras y a qué trabajo. Quienes firman una carta deberían saber bajo qué nombre aparecerán. Quienes escriben código deberían poder encontrar sus nombres junto a él.

**Si en 2022 era razonable pedírselo a Gitea, ¿por qué no pedirle lo mismo a Forgejo hoy?**

---

**Posdata**

He utilizado ampliamente GPT y otras herramientas de IA para investigar, analizar la información, redactar y traducir este artículo. Durante la investigación, estas herramientas detectaron y siguieron por iniciativa propia buena parte de las pistas, encontraron pruebas y plantearon muchas de las preguntas que se abordan aquí.

Si colaboráis con Forgejo y pensáis modificar el código, la documentación, los anuncios o la página de comparación a raíz de lo que habéis leído aquí, leed primero vuestro propio [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Sobre todo el primer punto.

> This includes content that you authored but was motivated by a suggestion of AI.

Aunque lo hayáis escrito todo de vuestro puño y letra, si la idea surgió de una sugerencia de la IA, tenéis que decirlo.

**No lo olvidéis.**
