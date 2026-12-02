# Capítulo VIII: Experiment-Driven Development

## 8.1. Experiment Planning

En esta sección el equipo de Avisum organiza lo que sabe, cree y desconoce de su solución para convertirlo en preguntas listas para experimentar. Siguiendo el enfoque de Experiment-Driven Product Development (XDPD), el foco está en **generar y priorizar preguntas, no soluciones**: en lugar de probar si el botón de alerta o el conteo de pasajeros "funcionan", se prueban las premisas que sostienen cada idea. El punto de partida es la evidencia de los capítulos I a III (Lean UX, entrevistas, Needfinding y requerimientos) y el estado de implementación de los capítulos V a VII.

### 8.1.1. As-Is Summary.

A continuación se resume el material bruto de partida al cierre del Sprint 1, con el objetivo de generar preguntas y no soluciones. La Tabla 1 reúne lo que el equipo ya sabe con respaldo en evidencia propia, y la Tabla 2 lo que aún no se ha validado.

| # | Hallazgo | Evidencia | Sección del informe |
|---|---|---|---|
| 1 | Los conductores enfrentan cobros de cupo de forma cotidiana a semanal y trabajan jornadas de entre 14 y más de 18 horas, con mayor sensación de riesgo en horario nocturno. | Entrevistas a 3 conductores (jornadas de 4:00–22:00, 4:30–21:00 y 6:00–20:00). | 2.2.2, 2.2.3 |
| 2 | Pedir ayuda hoy depende del celular personal del conductor o de un número de la empresa que no siempre responde a tiempo. | Los 3 conductores entrevistados coinciden; dos señalan que llamar mientras conducen es lento o peligroso. | 2.2.2 |
| 3 | Las empresas suelen enterarse de los incidentes por llamadas y, en algunos casos, cuando el hecho ya ocurrió. | Entrevistas a 3 representantes de empresas (2 lo mencionan de forma explícita). | 2.2.2, 2.3.2 |
| 4 | La verificación del conductor es manual o documental y admite suplantación o personas no autorizadas. | Los 3 representantes de empresas lo reconocen. | 2.2.2 |
| 5 | Los seis entrevistados valoran una solución tecnológica. Los conductores declaran alta disposición a usar una app con validación por QR; las empresas señalan como barreras el costo, la capacitación y la falta de apoyo institucional. | Análisis de entrevistas y User Personas. | 2.2.3, 2.3.1 |
| 6 | Las historias del Sprint 1 figuran como realizadas: alerta con confirmación de recepción, clasificación por gravedad, verificación de identidad, conteo con sensor, seguimiento GPS, panel de la central, historial y API REST. Cuentan con pruebas unitarias y de integración, y despliegue en Render y Vercel. | Sprint Backlog, Testing Suites y pipelines de despliegue. | 5.2.1, 6.1, 7.1–7.3 |


_Tabla 1. Lo que el equipo sabe hoy - Elaboración propia._

| # | Lo que aún no sabemos o no hemos validado | Por qué importa |
|---|---|---|
| 1 | Ninguna funcionalidad ha sido usada por conductores o empresas en operación real. Lo recogido es disposición declarada, no comportamiento observado. | Decir que se usaría una app no garantiza que se use bajo presión, de noche o durante un cobro de cupo. |
| 2 | Las 6 entrevistas se realizaron en Lima y Callao. No hay voces de conductores o empresas del norte del país, donde el problema también está descrito. | La muestra es pequeña y puede no representar a todo el segmento objetivo. |
| 3 | No existe una línea base del tiempo que tarda hoy una empresa en enterarse de un incidente y reaccionar. | "Reducir el tiempo de respuesta" es el principal Business Outcome (1.2.2.2) y no podemos afirmar una mejora sin una referencia. |
| 4 | Las pruebas actuales verifican el código del backend, no el comportamiento del sistema con red móvil real, vehículo en movimiento o puerta con pasajeros. | Una alerta o un conteo que funcionan en pruebas pueden fallar en las condiciones reales de ruta. |
| 5 | El precio de S/ 99 por unidad al mes, con 20 % de descuento desde 3 unidades (2.1.1), no se ha contrastado con ninguna empresa. | Sostiene el modelo de ingresos y el interés de las empresas en adoptar la solución. |
| 6 | No se sabe quién atiende el panel dentro de la empresa, en qué horarios ni con qué protocolo. | Una alerta enviada con éxito no sirve si nadie la ve y actúa a tiempo. |


_Tabla 2. Vacíos de conocimiento al cierre del Sprint 1 - Elaboración propia._

### 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims.

Se recopilan las fuentes de inspiración de las preguntas, identificadas con un código para rastrear de qué material proviene cada pregunta. Las ideas se tratan como puntos de partida para descubrir sus premisas, no como algo que se vaya a experimentar en sí mismo.

**Ideas**

| ID | Idea | Premisa subyacente que habría que probar | Origen |
|---|---|---|---|
| I-01 | Botón de alerta discreto (silencioso) en la app del conductor. | El conductor puede activarlo sin que el agresor lo note y sin soltar el volante. | EP002, US03; entrevistas a conductores 2 y 3 |
| I-02 | Confirmación de recepción (ACK) de la alerta hacia el conductor. | Ver la confirmación reduce la incertidumbre y la alerta llega a la central más rápido que una llamada. | US19, 3.1 |
| I-03 | Verificación de identidad del conductor (QR o reconocimiento facial) antes de iniciar el servicio. | Los conductores la aceptan y no retrasa el inicio de jornada, que empieza de madrugada. | EP001, US01 |
| I-04 | Conteo automático de pasajeros con sensor en la puerta. | El sensor cuenta con precisión suficiente en condiciones reales y el dato ayuda a gestionar emergencias. | EP003, US06, US35 |
| I-05 | Panel centralizado con ubicación, estado y alertas clasificadas por gravedad. | La empresa entiende y decide con la información del panel más rápido que hoy. | US21, US26, US28 |


_Tabla 3. Ideas - Elaboración propia._

**Claims (Afirmaciones)**

| ID | Afirmación | Quién la hace / fuente |
|---|---|---|
| C-01 | Los cobros de cupo son prácticamente cotidianos y se asumen como parte del trabajo. | Conductores 1 y 2 (2.2.2) |
| C-02 | Pedir ayuda en una emergencia es lento y complicado porque depende del celular personal. | Conductores 1 y 2 (2.2.2) |
| C-03 | Lo prioritario es una alarma silenciosa, porque una alerta visible puede empeorar la situación. | Conductora 3 (2.2.2) |
| C-04 | La verificación manual del conductor no garantiza control total y hay personas infiltradas. | Empresas 2 y 3 (2.2.2) |
| C-05 | La eficacia de la tecnología depende también del apoyo institucional y de la respuesta de las autoridades. | Empresa 2 (2.2.2) |
| C-06 | Cerca del 40 % de empresas de Lima y Callao pagan cupos y el 68 % de mujeres ha sufrido inseguridad o acoso en el transporte público. | Gremios y Defensoría del Pueblo, citados en 1.2.1 (fuentes secundarias) |


_Tabla 4. Claims - Elaboración propia._

**Assumptions (Suposiciones)**

| ID | Suposición | Origen |
|---|---|---|
| A-01 | Las empresas operadoras necesitan herramientas digitales para supervisar sus unidades y gestionar incidentes de seguridad. | Business Assumptions (1.2.2.2) |
| A-02 | Las empresas adoptarían y pagarían por la solución si mejora la trazabilidad (S/ 99 por unidad al mes). | 1.2.2.2 y 2.1.1 |
| A-03 | Los conductores que declaran disposición a usar la app la usarán, y activarán la alerta, en una emergencia real. | Entrevistas (2.2.3); no verificada |
| A-04 | Siempre hay alguien en la empresa con capacidad y protocolo para atender una alerta, incluso de noche. | Implícita en Hypothesis Statement 1 (1.2.2.3) |
| A-05 | Hay cobertura de datos móviles suficiente en las rutas de riesgo para enviar la alerta. | Implícita en US03, US04 y US36 |
| A-06 | Una alerta digital con confirmación mejora el tiempo de respuesta frente a la llamada telefónica. | Hypothesis Statement 1 (1.2.2.3) |
| A-07 | Los conductores perciben el seguimiento de ubicación y la validación de identidad como protección y no como vigilancia. | Preguntas 9–11 del diseño de entrevistas (2.2.1) |


_Tabla 5. Assumptions - Elaboración propia._

**Knowledge Gaps (Brechas de Conocimiento)**

| ID | Brecha | Relacionada con |
|---|---|---|
| K-01 | ¿Cuánto demora hoy una empresa en enterarse de un incidente y en actuar? No hay línea base. | Tabla 2 (#3), A-06 |
| K-02 | ¿Quién atiende los avisos en la empresa, con qué protocolo y en qué horarios? | Tabla 2 (#6), A-04 |
| K-03 | ¿Con qué precisión cuenta el sensor con puerta llena, hora punta o pasajeros que suben y bajan a la vez? | I-04, US35 |
| K-04 | ¿Qué celulares y planes de datos tienen los conductores y dónde se pierde la señal en sus rutas? | A-05 |
| K-05 | ¿Quién decide la compra (dueño de unidad o consorcio) y qué presupuesto maneja? | A-02, Tabla 2 (#5) |
| K-06 | ¿Qué pasa si el agresor detecta la alerta? ¿Hay situaciones en las que el conductor prefiera no usarla por miedo a represalias? | C-03, A-03 |


_Tabla 6. Knowledge Gaps - Elaboración propia._

### 8.1.3. Experiment-Ready Questions.

Las preguntas **impulsadas por creencias (belief-led)** ponen a prueba una suposición o premisa concreta. Las **exploratorias** recopilan conocimiento donde el equipo no tiene una creencia previa. Los umbrales numéricos de las tarjetas de la sección 8.1.5 son propuestas iniciales que el equipo ajustará antes de ejecutar.

| ID | Pregunta | Tipo | Material de origen |
|---|---|---|---|
| BQ-01 | ¿Es cierto que un conductor puede activar la alerta de forma discreta, sin soltar el volante ni que el agresor lo note? | Belief-led | I-01, C-03, A-03 |
| BQ-02 | ¿Es cierto que la alerta de Avisum llega a la central y es confirmada más rápido que el método actual (llamada telefónica)? | Belief-led | I-02, C-02, A-06 |
| BQ-03 | ¿Es cierto que una persona de la empresa puede ver, entender y decidir ante una alerta en el panel en un tiempo razonable? | Belief-led | I-05, A-04 |
| BQ-04 | ¿Es cierto que las empresas estarían dispuestas a pagar S/ 99 por unidad al mes? | Belief-led | A-02 |
| BQ-05 | ¿Es cierto que la verificación de identidad no retrasa el inicio de la jornada del conductor? | Belief-led | I-03, C-04 |
| BQ-06 | ¿Es cierto que el sensor cuenta pasajeros con una precisión aceptable en condiciones reales de ruta? | Belief-led | I-04, K-03 |
| BQ-07 | ¿Es cierto que los conductores perciben el seguimiento de ubicación como protección y no como vigilancia? | Belief-led | A-07 |
| EQ-01 | ¿Cómo se entera y cómo reacciona hoy una empresa ante un incidente, y cuánto demora cada paso? | Exploratoria | K-01 |
| EQ-02 | ¿Qué dispositivos y cobertura de datos tienen los conductores en sus rutas? | Exploratoria | K-04, A-05 |
| EQ-03 | ¿Quién decide la compra de una solución como Avisum y qué presupuesto maneja? | Exploratoria | K-05 |
| EQ-04 | ¿En qué situaciones un conductor no usaría el botón de alerta y por qué? | Exploratoria | K-06, C-03 |


_Tabla 7. Experiment-Ready Questions - Elaboración propia._

**Técnica de las Cinco Ws (y una H) aplicada a la idea del botón de alerta**

Se aplicó la técnica sobre la idea I-01 para descubrir premisas ocultas. Varias de las preguntas de la Tabla 7 surgieron de este ejercicio.

| W / H | Pregunta formulada | Premisa oculta descubierta | Pregunta derivada |
|---|---|---|---|
| **Who** | ¿Quién recibe la alerta en la empresa a las 4 a.m. o de noche y quién decide qué hacer? | Siempre hay alguien disponible y con autoridad para actuar. | BQ-03 |
| **What** | ¿Qué situaciones considera el conductor una emergencia que justifica pulsar el botón? | El conductor reconoce a tiempo el momento de pulsarlo y lo hace. | EQ-04 |
| **Where** | ¿En qué tramos de la ruta se pierde la señal móvil? | Hay datos móviles en las zonas donde más se necesita la alerta. | EQ-02 |
| **When** | ¿En qué momento puede pulsarlo sin ser visto: durante el cobro, antes o después? | El conductor tiene una mano libre y la pantalla no lo delata. | BQ-01 |
| **Why** | ¿Por qué una empresa pagaría por unidad cada mes por esta solución? | El valor percibido supera el costo y el precio es viable. | BQ-04, EQ-03 |
| **How** | ¿Cómo se atiende hoy un incidente y cómo sabremos si Avisum lo mejora? | Existe una referencia contra la cual comparar. | EQ-01, BQ-02 |


_Tabla 8. Cinco Ws y una H - Elaboración propia._

### 8.1.4. Question Backlog.

El backlog es una **lista priorizada de preguntas de investigación**, no de funcionalidades. Cada pregunta registra su **motivación (el "por qué")**, necesaria para justificar el esfuerzo del experimento, y se puntúa con cuatro criterios en una escala de 1 a 5: **Confianza** (qué tan seguros estamos de la respuesta; 1 = no tenemos idea), **Riesgo** (qué tan grave es que la creencia sea falsa), **Impacto** (cuánto cambia el producto o el negocio según la respuesta) e **Interés** (cuánto quiere el equipo saber la respuesta).

Como convención del equipo, la puntuación es **Confianza invertida + Riesgo + Impacto + Interés**, es decir (6 − Confianza) + R + I + In, con un máximo de 20: cuanto menos confiamos en la respuesta, más urge probarla. **En caso de empate se prioriza la pregunta con mayor Riesgo.**

| # | ID | Pregunta (resumen) | Por qué | C | R | I | In | Pts |
|---|---|---|---|---|---|---|---|---|
| 1 | BQ-02 | ¿La alerta llega y se confirma más rápido que una llamada? | Es el resultado de negocio central (reducir el tiempo de respuesta). Si falla, la propuesta de valor pierde sentido. | 2 | 5 | 5 | 5 | 19 |
| 2 | EQ-01 | ¿Cómo reacciona hoy una empresa ante un incidente y cuánto demora? | Sin línea base no se puede demostrar mejora. Es requisito previo de BQ-02. | 1 | 4 | 5 | 5 | 19 |
| 3 | BQ-01 | ¿Se puede activar la alerta de forma discreta sin soltar el volante? | Afecta la seguridad física del conductor: una alerta visible puede agravar la situación. | 2 | 5 | 5 | 4 | 18 |
| 4 | EQ-04 | ¿Cuándo no usaría el botón un conductor y por qué? | Un botón que no se usa por miedo no aporta valor, aunque funcione técnicamente. | 2 | 5 | 4 | 4 | 17 |
| 5 | BQ-03 | ¿La central puede ver, entender y decidir ante una alerta a tiempo? | Una alerta recibida y nadie que actúe no reduce el riesgo. | 2 | 4 | 5 | 4 | 17 |
| 6 | EQ-02 | ¿Qué dispositivos y cobertura tienen los conductores? | La alerta depende de datos móviles; sin cobertura el sistema falla donde más se necesita. | 2 | 4 | 4 | 3 | 15 |
| 7 | BQ-06 | ¿El sensor cuenta con precisión aceptable en ruta? | El conteo es una pieza técnica con riesgo de hardware y apoya la gestión de emergencias. | 3 | 4 | 3 | 4 | 14 |
| 8 | BQ-04 | ¿Pagarían S/ 99 por unidad al mes? | Sostiene el modelo de ingresos y la decisión de compra. | 2 | 3 | 4 | 3 | 14 |
| 9 | BQ-07 | ¿Perciben el seguimiento como protección y no como vigilancia? | El rechazo por sensación de vigilancia frenaría la adopción de los conductores. | 3 | 4 | 3 | 3 | 13 |
| 10 | BQ-05 | ¿La verificación de identidad retrasa el inicio de jornada? | La fricción en el arranque de la jornada podría llevar a evitar el sistema. | 3 | 3 | 4 | 3 | 13 |
| 11 | EQ-03 | ¿Quién decide la compra y con qué presupuesto? | Define a quién y cómo se vende; condiciona la estrategia comercial. | 3 | 3 | 3 | 3 | 12 |


_Tabla 9. Question Backlog priorizado - Elaboración propia. C = Confianza, R = Riesgo, I = Impacto, In = Interés, Pts = puntuación total._

Hubo cuatro empates resueltos por mayor Riesgo: BQ-02 se ubica sobre EQ-01 (19 puntos), EQ-04 sobre BQ-03 (17), BQ-06 sobre BQ-04 (14) y BQ-07 sobre BQ-05 (13). Aunque EQ-01 puntúa igual que BQ-02, debe ejecutarse primero o en paralelo, porque entrega la línea base contra la cual se compara BQ-02.

**Estructura del backlog: amplio y profundo**

En esta etapa el backlog es **amplio (broad)**: cubre varias áreas (alerta, empresa, precio, hardware) con una pregunta por cada una, porque el equipo aún no sabe cuáles premisas son las más frágiles. Una vez ejecutados los primeros experimentos, la pregunta de mayor puntuación se vuelve **profunda (deep)** y se descompone en subpreguntas. A modo de ejemplo, así se profundizaría BQ-02:

| ID | Subpregunta | Dato que aporta |
|---|---|---|
| BQ-02.1 | ¿Cuánto tarda la alerta desde que se pulsa hasta que aparece en el panel con red 4G real y vehículo en movimiento? | Latencia de punta a punta |
| BQ-02.2 | ¿Con qué frecuencia la alerta no llega y el reintento automático la recupera? | Tasa de entrega |
| BQ-02.3 | ¿Cuánto tarda en verse la confirmación (ACK) en la app del conductor? | Tiempo hasta el ACK |
| BQ-02.4 | ¿Cambia el resultado cuando el servicio del backend estuvo inactivo y arranca en frío? | Efecto del arranque en frío |


_Tabla 10. Ejemplo de backlog profundo para BQ-02 - Elaboración propia._

### 8.1.5. Experiment Cards.

La Tarjeta de Experimento captura lo esencial antes de ejecutar. El **lado frontal** registra la pregunta, el por qué, la hipótesis (si aplica) y el qué: la cosa más simple y útil (Simplest Useful Thing) que permite responder. El **lado posterior** detalla la configuración: medidas, condiciones y escala. Se presentan las tarjetas de las 10 preguntas de mayor puntuación (puestos 1 a 10 de la Tabla 9); EQ-03 (puesto 11, el de menor puntuación) queda pendiente de diseño para cuando llegue a la cabeza del backlog.

**Tarjeta EX-01 · EQ-01 · Línea base de respuesta ante incidentes**

| EX-01 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Cómo se entera y cómo reacciona hoy una empresa ante un incidente, y cuánto demora cada paso? |
| **Por qué** | Sin una línea base no podemos afirmar que Avisum reduce el tiempo de respuesta, que es el principal Business Outcome (1.2.2.2). Es requisito previo de BQ-02. |
| **Hipótesis** | No aplica (pregunta exploratoria). |
| **Qué (Simplest Useful Thing)** | Entrevistas cortas de reconstrucción de los dos últimos incidentes reales de cada empresa, armando la línea de tiempo: hora del hecho, hora del aviso, hora de la primera acción. No requiere construir nada. |


| EX-01 · Lado posterior | |
|---|---|
| **Medidas** | - Minutos entre el hecho y el aviso a la empresa</br>- Minutos entre el aviso y la primera acción</br>- Canal usado (llamada, WhatsApp, otro) y quién actuó |
| **Condiciones** | - Empresas de Lima y Callao con 3 o más unidades</br>- Incidentes de los últimos 3 meses</br>- Entrevista de 20 a 30 minutos, sin mostrar Avisum para no sesgar las respuestas |
| **Escala** | 5 empresas (las 3 ya entrevistadas más 2 nuevas), 2 incidentes por empresa, hasta 10 incidentes. Duración estimada: 1 semana. |


_Tarjeta EX-01. Línea base de respuesta ante incidentes - Elaboración propia._

**Tarjeta EX-02 · BQ-02 · Alerta frente a llamada telefónica**

| EX-02 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que la alerta de Avisum llega a la central y es confirmada más rápido que el método actual (llamada telefónica)? |
| **Por qué** | Es el resultado de negocio central de la solución. Si la alerta no es más rápida o confiable que una llamada, la propuesta de valor no se sostiene. |
| **Hipótesis** | Creemos que la alerta llega al panel y el conductor recibe el ACK más rápido que una llamada al número de la empresa. Sabremos que es cierto si se cumplen los umbrales propuestos en el lado posterior. |
| **Qué (Simplest Useful Thing)** | Prueba de campo con el sistema ya construido en el Sprint 1: un conductor simulado pulsa el botón durante un recorrido y una persona en la central cronometra la llegada en el panel; en el mismo escenario se cronometra una llamada. |


| EX-02 · Lado posterior | |
|---|---|
| **Medidas** | - Segundos desde que se pulsa hasta que la alerta aparece en el panel</br>- Segundos hasta ver el ACK en la app del conductor</br>- Porcentaje de alertas entregadas</br>- Segundos desde que se marca el número hasta que contestan (llamada) |
| **Condiciones** | - Recorrido urbano en vehículo en movimiento</br>- Tres condiciones de red: 4G estable, 4G débil y sin datos con recuperación</br>- Backend activo y backend tras un periodo de inactividad (arranque en frío)</br>- Umbrales propuestos: entrega mayor o igual a 95 %, notificación en panel en 5 s o menos (mediana) y ACK en 10 s o menos |
| **Escala** | 30 alertas por condición de red (90 en total) y 10 llamadas de comparación. Dos recorridos. Duración estimada: 1 semana, después de EX-01. |


_Tarjeta EX-02. Alerta frente a llamada telefónica - Elaboración propia._

**Tarjeta EX-03 · BQ-01 · Activación discreta de la alerta**

| EX-03 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que un conductor puede activar la alerta de forma discreta, sin soltar el volante ni que el agresor lo note? |
| **Por qué** | Afecta la seguridad física del conductor. Una alerta visible podría agravar la situación (C-03) y el diseño actual no se ha probado con conductores. |
| **Hipótesis** | Creemos que un conductor activa la alerta en 3 s o menos, con un máximo de 2 toques y sin mirar la pantalla más de 1 s. Sabremos que es cierto si al menos 4 de cada 5 conductores lo logran sin que el observador lo detecte. |
| **Qué (Simplest Useful Thing)** | Prueba de usabilidad con el prototipo actual de la app, con la unidad detenida. Un observador representa al cobrador y el conductor debe activar la alerta sin que este lo note. |


| EX-03 · Lado posterior | |
|---|---|
| **Medidas** | - Segundos hasta la activación</br>- Número de toques y errores</br>- Tiempo con la vista en la pantalla</br>- Si el observador detectó la acción (sí/no)</br>- Percepción de discreción del conductor (1 a 5) |
| **Condiciones** | - Unidad detenida y apagada. No se pide operar la app mientras se conduce, por seguridad</br>- Celular en el soporte habitual del conductor</br>- Tres intentos por conductor, el último de noche o con poca luz |
| **Escala** | 5 conductores (los 3 entrevistados, entre ellos la conductora que pidió la alarma silenciosa, más 2 nuevos), 3 intentos cada uno, 15 intentos. Duración estimada: 2 a 3 días. |


_Tarjeta EX-03. Activación discreta de la alerta - Elaboración propia._

**Tarjeta EX-04 · EQ-04 · Cuándo no usaría el botón**

| EX-04 · Lado frontal | |
|---|---|
| **Pregunta** | ¿En qué situaciones un conductor no usaría el botón de alerta y por qué? |
| **Por qué** | Un botón que no se usa por miedo a represalias no aporta valor aunque funcione. Hoy solo tenemos disposición declarada (A-03), no los límites reales de uso. |
| **Hipótesis** | No aplica (pregunta exploratoria). |
| **Qué (Simplest Useful Thing)** | Entrevistas semiestructuradas con escenarios hipotéticos: se describen situaciones (cobro de cupo, asalto, acoso, accidente) y se pregunta qué haría el conductor y qué lo frenaría. No requiere software. |


| EX-04 · Lado posterior | |
|---|---|
| **Medidas** | - Situaciones en las que NO usaría el botón</br>- Motivos mencionados (represalias, vergüenza, desconfianza en la respuesta)</br>- Frecuencia con que se menciona cada motivo</br>- Qué cambio en el diseño o el protocolo lo haría usarlo |
| **Condiciones** | - Entrevista individual de 20 minutos y con confidencialidad</br>- Conductores de distintas rutas y turnos, incluyendo al menos una mujer</br>- Sin presentar el botón como solución para no inducir respuestas |
| **Escala** | 6 conductores, entre ellos los 3 ya entrevistados. Duración estimada: 1 semana, en paralelo con EX-01. |


_Tarjeta EX-04. Cuándo no usaría el botón - Elaboración propia._

**Tarjeta EX-05 · BQ-03 · Atención de la alerta en el panel**

| EX-05 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que una persona de la empresa puede ver, entender y decidir ante una alerta en el panel en un tiempo razonable? |
| **Por qué** | Una alerta recibida y nadie que actúe no reduce el riesgo (Tabla 9, puesto 5). Es el siguiente eslabón después de que la alerta llega a la central (H-01). |
| **Hipótesis** | Creemos que un operador de la central puede ver, interpretar y tomar una primera decisión ante una alerta en el panel en ≤ 2 minutos desde su llegada (H-03). Sabremos que es cierto si se cumplen los umbrales del lado posterior. |
| **Qué (Simplest Useful Thing)** | Prueba de usabilidad con el panel ya desplegado: se inyectan alertas de prueba (marcadas `experiment_session: true`) y se cronometra a un operador, sin más de 10 minutos de entrenamiento previo, desde que la alerta aparece hasta que ejecuta una primera acción. |


| EX-05 · Lado posterior | |
|---|---|
| **Medidas** | - Segundos entre `alert_received` y `alert_viewed`</br>- Segundos entre `alert_viewed` y `alert_action_taken` (PM-06)</br>- Tipo de acción ejecutada</br>- Minutos de entrenamiento previo recibido |
| **Condiciones** | - Operador sin más de 10 minutos de entrenamiento previo</br>- Panel con alertas clasificadas por gravedad visibles</br>- Una sesión diurna y una de madrugada</br>- Alertas inyectadas con `experiment_session: true` para no mezclarse con producción |
| **Escala** | 5 operadores (representantes de las empresas ya entrevistadas), 2 alertas por operador (10 observaciones). Duración estimada: 3 a 5 días, después de EX-02. |


_Tarjeta EX-05. Atención de la alerta en el panel - Elaboración propia._

**Tarjeta EX-06 · EQ-02 · Dispositivos y cobertura de los conductores**

| EX-06 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Qué dispositivos y cobertura de datos tienen los conductores en sus rutas? |
| **Por qué** | La alerta depende de datos móviles; sin cobertura el sistema falla donde más se necesita (Tabla 9, puesto 6). Define las condiciones de red reales bajo las que debe operar EX-02. |
| **Hipótesis** | No aplica (pregunta exploratoria). |
| **Qué (Simplest Useful Thing)** | Encuesta corta de inventario de dispositivo (modelo, operador, plan de datos) a conductores, más una medición de intensidad de señal durante un recorrido de ruta de riesgo. No requiere construir nada. |


| EX-06 · Lado posterior | |
|---|---|
| **Medidas** | - Modelo y antigüedad del celular</br>- Operador y tipo de plan de datos</br>- % de batería consumida en el turno</br>- Tramos de ruta con señal débil o nula |
| **Condiciones** | - Recorrido real de una ruta identificada como de riesgo (2.2.2)</br>- Medición con una app de intensidad de señal</br>- Encuesta de 5 minutos, sin mostrar Avisum |
| **Escala** | 10 conductores (encuesta) y 1 a 2 recorridos de medición de señal. Duración estimada: 3 a 4 días, en paralelo con EX-01. |


_Tarjeta EX-06. Dispositivos y cobertura de los conductores - Elaboración propia._

**Tarjeta EX-07 · BQ-06 · Precisión del sensor de pasajeros**

| EX-07 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que el sensor cuenta pasajeros con una precisión aceptable en condiciones reales de ruta? |
| **Por qué** | El conteo es una pieza técnica con riesgo de hardware y apoya la gestión de emergencias (Tabla 9, puesto 7). |
| **Hipótesis** | Creemos que el sensor cuenta pasajeros con una precisión ≥ 90 % en condiciones reales de ruta, incluida hora punta y subidas/bajadas simultáneas (H-06). |
| **Qué (Simplest Useful Thing)** | Conteo manual de referencia (una persona contando en la puerta) en paralelo al conteo automático del sensor ya instalado, durante un recorrido real. |


| EX-07 · Lado posterior | |
|---|---|
| **Medidas** | - PM-05: precisión del sensor frente al conteo manual</br>- Conteo por tramo horario (punta vs. valle)</br>- Error desglosado en subidas y en bajadas |
| **Condiciones** | - Unidad con el sensor ya instalado y funcionando</br>- Recorrido con al menos un tramo de hora punta</br>- Un observador dedicado solo a contar manualmente |
| **Escala** | 1 a 2 unidades, 1 recorrido completo por unidad (mañana y tarde). Duración estimada: 2 a 3 días. |


_Tarjeta EX-07. Precisión del sensor de pasajeros - Elaboración propia._

**Tarjeta EX-08 · BQ-04 · Disposición a pagar S/ 99 por unidad al mes**

| EX-08 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que las empresas estarían dispuestas a pagar S/ 99 por unidad al mes? |
| **Por qué** | Sostiene el modelo de ingresos y la decisión de compra (Tabla 9, puesto 8). |
| **Hipótesis** | Creemos que al menos 3 de cada 5 empresas con 3 o más unidades declaran disposición a pagar S/ 99 por unidad al mes tras ver el sistema en funcionamiento (H-04). |
| **Qué (Simplest Useful Thing)** | Demostración en vivo del sistema (apoyada en los avances de EX-01 a EX-03 si ya están disponibles) seguida de una pregunta directa de disposición de pago. |


| EX-08 · Lado posterior | |
|---|---|
| **Medidas** | - Respuesta sí/no de disposición a pagar S/ 99</br>- Precio alternativo mencionado si la respuesta es no</br>- Funcionalidad que más valoran (ranking) |
| **Condiciones** | - Empresas con 3 o más unidades</br>- Demo de 15 a 20 minutos antes de la pregunta</br>- Representante con poder de decisión o acceso directo a quien decide (ver EQ-03) |
| **Escala** | 5 empresas (las 3 ya entrevistadas más 2 nuevas). Duración estimada: 1 semana. |


_Tarjeta EX-08. Disposición a pagar S/ 99 por unidad al mes - Elaboración propia._

**Tarjeta EX-09 · BQ-07 · Percepción de protección vs. vigilancia**

| EX-09 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que los conductores perciben el seguimiento de ubicación como protección y no como vigilancia? |
| **Por qué** | El rechazo por sensación de vigilancia frenaría la adopción de los conductores (Tabla 9, puesto 9). |
| **Hipótesis** | Creemos que al menos 4 de cada 5 conductores perciben el seguimiento de ubicación como una medida de protección y no como vigilancia (H-07). |
| **Qué (Simplest Useful Thing)** | Mostrar la funcionalidad de seguimiento en la app/panel y aplicar una escala Likert con la afirmación "Me siento protegido, no vigilado". |


| EX-09 · Lado posterior | |
|---|---|
| **Medidas** | - Puntuación Likert (1 a 5) a "Me siento protegido, no vigilado"</br>- Comentarios abiertos sobre la función |
| **Condiciones** | - Conductores que ya usaron o vieron el prototipo</br>- Explicación breve y neutral del propósito del seguimiento antes de preguntar, para no sesgar la respuesta |
| **Escala** | 5 conductores (los 3 entrevistados más 2 nuevos, incluida al menos una mujer). Duración estimada: 2 a 3 días; puede combinarse con EX-04. |


_Tarjeta EX-09. Percepción de protección vs. vigilancia - Elaboración propia._

**Tarjeta EX-10 · BQ-05 · Verificación de identidad y tiempo de inicio de jornada**

| EX-10 · Lado frontal | |
|---|---|
| **Pregunta** | ¿Es cierto que la verificación de identidad no retrasa el inicio de la jornada del conductor? |
| **Por qué** | La fricción en el arranque de la jornada podría llevar a evitar el sistema (Tabla 9, puesto 10). |
| **Hipótesis** | Creemos que la verificación de identidad del conductor no agrega más de 30 segundos al inicio de la jornada (H-05). |
| **Qué (Simplest Useful Thing)** | Cronometraje del flujo de verificación ya implementado (`identity_verification_start` a `identity_verification_complete`) en condiciones reales de inicio de turno. |


| EX-10 · Lado posterior | |
|---|---|
| **Medidas** | - PM-03: segundos de verificación</br>- Método usado (QR o facial)</br>- Éxito o fallo del intento |
| **Condiciones** | - Inicio real de turno (de madrugada, como describe 2.2.2)</br>- Al menos un intento con poca luz |
| **Escala** | 5 conductores, 2 intentos cada uno (10 observaciones). Duración estimada: 2 a 3 días. |


_Tarjeta EX-10. Verificación de identidad y tiempo de inicio de jornada - Elaboración propia._


## 8.2. Experiment Design

### 8.2.1. Hypotheses.

Las hipótesis formales corresponden únicamente a las preguntas belief-led (BQ). Las preguntas exploratorias (EQ-01 y EQ-04) no generan hipótesis previas porque su propósito es descubrir, no confirmar una creencia del equipo.

Cada hipótesis de trabajo (H1) se empareja con una **hipótesis nula (H0)**, que afirma que no ocurre lo esperado o que cualquier diferencia observada se debe al azar. Las hipótesis se plantean para ser **puestas a prueba**, no para ser "demostradas como verdaderas": son falsificables, comprobables y medibles, y el resultado de cada experimento será rechazar o no rechazar H0 según el criterio de éxito indicado.

| ID | Pregunta | Hipótesis de trabajo (H1) | Hipótesis nula (H0) | Criterio de éxito (medidas y umbral) | Experimento |
|---|---|---|---|---|---|
| H-01 | BQ-02 | Creemos que la alerta de Avisum llega al panel de la central y el conductor recibe la confirmación (ACK) más rápido que una llamada telefónica al número de la empresa. | La alerta de Avisum no es más rápida ni más confiable que la llamada telefónica: los umbrales (panel ≤ 5 s, ACK ≤ 10 s, entrega ≥ 95 %) se cumplen en una sola de las 3 condiciones de red o en ninguna, y cualquier diferencia con la llamada se debe al azar. | Tasa de entrega ≥ 95 %; notificación en el panel en ≤ 5 s (mediana); ACK en ≤ 10 s; cumplidos en al menos 2 de las 3 condiciones de red evaluadas. | EX-02 |
| H-02 | BQ-01 | Creemos que un conductor puede activar la alerta de forma discreta en ≤ 3 s, con un máximo de 2 toques y sin que el observador lo detecte. | El conductor no puede activar la alerta de forma discreta: menos de 4 de cada 5 conductores logran ≤ 3 s y ≤ 2 toques en los 3 intentos, o el observador detecta la acción en el último intento. | Al menos 4 de cada 5 conductores superan el umbral en los 3 intentos; ninguno es detectado por el observador en el último intento (con poca luz). | EX-03 |
| H-03 | BQ-03 | Creemos que un operador de la central puede ver, interpretar y tomar una primera decisión ante una alerta en el panel en ≤ 2 minutos desde su llegada. | Los operadores no logran ver, interpretar y decidir en ≤ 2 minutos: menos de 4 de cada 5 reaccionan dentro del umbral, o lo logran solo con más de 10 minutos de entrenamiento. | ≥ 4 de cada 5 operadores reaccionan dentro del umbral sin haber recibido más de 10 minutos de entrenamiento previo. | EX-05 |
| H-04 | BQ-04 | Creemos que al menos 3 de cada 5 empresas con 3 o más unidades declaran disposición a pagar S/ 99 por unidad al mes tras ver el sistema en funcionamiento. | Menos de 3 de cada 5 empresas con 3 o más unidades declaran disposición a pagar S/ 99 por unidad al mes tras ver el sistema. | Mínimo 3 de 5 empresas confirman disposición de pago después de la demostración. | EX-08 |
| H-05 | BQ-05 | Creemos que la verificación de identidad del conductor no agrega más de 30 segundos al inicio de la jornada. | La verificación de identidad agrega más de 30 segundos al inicio de la jornada: el tiempo medio supera 30 s o menos de 4 de cada 5 conductores lo cumplen. | Tiempo medio de verificación ≤ 30 s en al menos 4 de cada 5 conductores en la prueba. | EX-10 |
| H-06 | BQ-06 | Creemos que el sensor cuenta pasajeros con una precisión ≥ 90 % en condiciones reales de ruta (hora punta, subidas y bajadas simultáneas). | La precisión del sensor es menor a 90 % en condiciones reales de ruta, o solo se alcanza en menos del 80 % de las mediciones. | Precisión ≥ 90 % en al menos 80 % de las mediciones registradas durante el recorrido de prueba. | EX-07 |
| H-07 | BQ-07 | Creemos que al menos 4 de cada 5 conductores perciben el seguimiento de ubicación como una medida de protección y no como vigilancia. | Menos de 4 de cada 5 conductores perciben el seguimiento como protección: puntúan con 3 o menos la afirmación "Me siento protegido, no vigilado". | ≥ 4 de cada 5 conductores puntúan la afirmación "Me siento protegido, no vigilado" con 4 o 5 en escala de 1 a 5 tras ver la funcionalidad. | EX-09 |

_Tabla 11. Hipótesis del proyecto Avisum - Elaboración propia._

"Diferido" se mantiene solo para EQ-03 (Tabla 9, puesto 11): es la única pregunta cuyo experimento no se ha diseñado todavía. Las hipótesis H-03 a H-07, antes diferidas, ya cuentan con tarjeta propia (EX-05 a EX-10, sección 8.1.5); "ejecutarse" en este ciclo sigue significando diseñado y listo para correr en campo, no corrido con datos reales.

---

### 8.2.2. Domain Business Metrics.

Las métricas de negocio son los indicadores de alto nivel con los que Avisum medirá si su propuesta de valor se cumple. Se dividen en métricas de resultado (lo que el negocio persigue) y métricas de producto (señales que explican por qué el resultado mejora o empeora). Cada métrica se describe con su **fórmula de cálculo, su técnica de recolección y su meta**. Las Experiment Cards (sección 8.1.5) solo hacen referencia a las métricas definidas aquí, por su ID; no se usan métricas ad-hoc.

**Métricas de resultado**

| ID | Métrica | Definición | Fórmula | Técnica de recolección | Meta inicial |
|---|---|---|---|---|---|
| BM-01 | Tiempo de respuesta ante incidentes | Minutos entre el hecho y la primera acción documentada de la empresa | T = t(primera acción) − t(hecho); Reducción (%) = (T línea base − T con Avisum) / T línea base × 100 | Línea base: reconstrucción cronológica en entrevista (EX-01). Con Avisum: registro de la alerta y de la primera acción en el panel | Reducción ≥ 30 % respecto a la línea base obtenida en EX-01 |
| BM-02 | Tasa de adopción por conductores | Porcentaje de conductores registrados que activan al menos una sesión semanal | (conductores con ≥ 1 sesión semanal / conductores registrados) × 100 | Evento `session_start` del plan de tracking (8.2.8) | ≥ 70 % en el primer mes de operación |
| BM-03 | Retención de empresas cliente | Porcentaje de empresas que renuevan el pago en el segundo mes | (empresas que renuevan en el 2.º mes / empresas que pagaron el 1.er mes) × 100 | Registro de pagos y renovaciones de la empresa | ≥ 80 % |
| BM-04 | Alertas gestionadas a tiempo | Porcentaje de alertas ante las que la central ejecuta una primera acción en ≤ 5 minutos | (alertas con primera acción ≤ 5 min / total de alertas recibidas) × 100 | Eventos `alert_received` y `alert_action_taken` del panel (8.2.8) | ≥ 90 % |

**Métricas de producto**

| ID | Métrica | Definición | Fórmula | Técnica de recolección | Meta | Experimento que la produce |
|---|---|---|---|---|---|---|
| PM-01 | Latencia de alerta extremo a extremo | Segundos entre la pulsación del botón y la aparición de la alerta en el panel | t(`alert_received`) − t(`alert_button_pressed`); se reporta la mediana | Eventos del plan de tracking (campo `latency_from_press_ms`) y cronómetro manual | Mediana ≤ 5 s | EX-02 |
| PM-02 | Tasa de entrega de alertas | Porcentaje de alertas que llegan al panel sin intervención manual | (alertas recibidas en el panel / alertas enviadas por el conductor) × 100 | Comparación de `alert_button_pressed` con `alert_received` | ≥ 95 % | EX-02 |
| PM-03 | Tiempo de verificación de identidad | Segundos desde que el conductor abre la validación hasta la confirmación | t(`identity_verification_complete`) − t(`identity_verification_start`); se reporta la media | Eventos `identity_verification_*` (campo `duration_ms`) | ≤ 30 s | EX-10 |
| PM-04 | Tiempo de activación discreta | Segundos hasta pulsar el botón de alerta sin ser detectado | t(pulsación) − t(inicio del intento) | Cronómetro manual y observación directa | ≤ 3 s | EX-03 |
| PM-05 | Precisión del sensor de pasajeros | Porcentaje de conteos correctos respecto al conteo manual de referencia | (1 − \|conteo del sensor − conteo manual\| / conteo manual) × 100 | Evento `passenger_count_updated` con `source` = sensor o manual | ≥ 90 % | EX-07 |
| PM-06 | Tiempo de reacción del operador en el panel | Segundos desde que la alerta aparece en el panel hasta que el operador ejecuta la primera acción | t(`alert_action_taken`) − t(`alert_received`); `alert_viewed` desglosa el tiempo de lectura | Eventos del panel (8.2.8) | ≤ 120 s | EX-01 (línea base); EX-05 (medición con Avisum) |

_Tabla 12. Domain Business Metrics - Elaboración propia._

**Trazabilidad entre experimentos y métricas**

| Experimento | Hipótesis | Métricas de esta sección que alimenta |
|---|---|---|
| EX-01 | Exploratoria (EQ-01) | BM-01 y PM-06, como línea base |
| EX-02 | H-01 | PM-01 y PM-02 |
| EX-03 | H-02 | PM-04 |
| EX-04 | Exploratoria (EQ-04) | Ninguna: solo medidas cualitativas (Tabla 13) |
| EX-05 | H-03 | PM-06 (con Avisum) |
| EX-06 | Exploratoria (EQ-02) | Ninguna: insumo para las condiciones de red de EX-02 |
| EX-07 | H-06 | PM-05 |
| EX-08 | H-04 | BM-03 (como señal de adopción esperada) |
| EX-09 | H-07 | Ninguna métrica de la Tabla 12: medida cualitativa propia (Tabla 13) |
| EX-10 | H-05 | PM-03 |

_Tabla 12.1. Trazabilidad experimento-métrica - Elaboración propia._

---

### 8.2.3. Measures.

Cada medida se expresa como una variable concreta, observable y registrable, ligada a un experimento.

| Experimento | Variable | Tipo | Instrumento de registro |
|---|---|---|---|
| EX-01 | Minutos entre el hecho y el aviso a la empresa | Cuantitativa continua | Reconstrucción cronológica en entrevista |
| EX-01 | Minutos entre el aviso y la primera acción | Cuantitativa continua | Reconstrucción cronológica en entrevista |
| EX-01 | Canal de aviso usado (llamada, WhatsApp, radio, otro) | Categórica nominal | Entrevista estructurada |
| EX-01 | Persona que atendió (rol y horario) | Categórica nominal | Entrevista estructurada |
| EX-02 | Segundos entre pulsación y aparición en panel | Cuantitativa continua | Cronómetro manual + log del backend |
| EX-02 | Segundos entre pulsación y ACK en la app del conductor | Cuantitativa continua | Log del backend |
| EX-02 | Alerta entregada (sí/no) | Dicotómica | Log del backend |
| EX-02 | Segundos hasta que contestan la llamada (comparación) | Cuantitativa continua | Cronómetro manual |
| EX-02 | Condición de red activa (4G estable / 4G débil / sin datos) | Categórica ordinal | Medición de señal en tiempo real |
| EX-03 | Segundos hasta la activación | Cuantitativa continua | Cronómetro manual |
| EX-03 | Número de toques para activar | Cuantitativa discreta | Observación directa |
| EX-03 | Segundos con vista en la pantalla | Cuantitativa continua | Observación directa |
| EX-03 | Observador detectó la acción (sí/no) | Dicotómica | Juicio del observador |
| EX-03 | Observador detectó el gesto de control (sí/no) | Dicotómica | Juicio del observador |
| EX-03 | Percepción de discreción del conductor (1 a 5) | Cuantitativa ordinal | Escala Likert post-intento |
| EX-04 | Situaciones en que no usaría el botón | Cualitativa | Transcripción de entrevista |
| EX-04 | Motivos de no uso (represalias, desconfianza, vergüenza) | Categórica nominal | Codificación temática |
| EX-04 | Cambio de diseño o protocolo que lo haría usarlo | Cualitativa | Transcripción de entrevista |
| EX-05 | Segundos entre alert_received y alert_viewed, y entre alert_viewed y alert_action_taken | Cuantitativa continua | Eventos del panel (8.2.8) |
| EX-06 | Modelo de celular, operador y plan de datos; tramos de ruta con señal débil | Categórica / cuantitativa | Encuesta y medición de señal |
| EX-07 | Conteo del sensor vs. conteo manual por tramo horario | Cuantitativa discreta | Evento passenger_count_updated y conteo manual |
| EX-08 | Disposición a pagar (sí/no) y precio alternativo mencionado | Dicotómica / cuantitativa | Entrevista estructurada post-demo |
| EX-09 | Puntuación Likert a "Me siento protegido, no vigilado" | Cuantitativa ordinal | Escala Likert post-demostración |
| EX-10 | Segundos de verificación (identity_verification_*) y método usado | Cuantitativa continua / categórica | Eventos identity_verification_* (8.2.8) |

_Tabla 13. Medidas por experimento - Elaboración propia._

---

### 8.2.4. Conditions.

Las condiciones definen el entorno bajo el cual se ejecuta cada experimento para garantizar comparabilidad entre repeticiones y validez externa de los resultados. En las preguntas belief-led se distingue la **condición experimental**, que busca evidencia a favor de la hipótesis de trabajo, de la **condición de control**, que opera bajo el supuesto de que la hipótesis nula es cierta. En las preguntas exploratorias se describen los **límites del grupo de estudio**.

**EX-01 — Línea base de respuesta ante incidentes** (exploratoria: límites del grupo de estudio)

- Empresas de Lima y Callao con 3 o más unidades en operación.
- Incidentes reales ocurridos en los últimos 3 meses.
- Entrevista individual de 20 a 30 minutos; sin mostrar Avisum para evitar sesgo de comparación.
- Entrevistador neutro que sigue un guion de reconstrucción cronológica.

**EX-02 — Alerta frente a llamada telefónica** (belief-led, H-01)

- **Condición experimental:** el conductor simulado pulsa el botón de alerta de Avisum y se mide el tiempo hasta que aparece en el panel y hasta el ACK.
- **Condición de control:** en el mismo recorrido se llama al número de la empresa (método actual) y se cronometra desde que se marca hasta que contesta un operador. Se usa el número de las 3 empresas ya entrevistadas.
- **Entorno común a ambas condiciones:**
  - Recorrido urbano en vehículo en movimiento (mínimo 20 minutos de duración).
  - Tres condiciones de red evaluadas en sesiones separadas: 4G estable, 4G con señal débil (1–2 barras), y pérdida de datos con recuperación automática.
  - Backend activo en Render y backend tras un periodo de inactividad de 30 minutos (arranque en frío).
  - Hora del día: una sesión diurna y una nocturna por condición de red.

**EX-03 — Activación discreta de la alerta** (belief-led, H-02)

- **Condición experimental:** el conductor activa la alerta de Avisum en su celular mientras el observador vigila.
- **Condición de control:** el conductor realiza un gesto cotidiano en el mismo celular (por ejemplo, mirar la hora) en las mismas condiciones, y el observador registra si lo nota. La alerta se considera discreta si no es detectada con más frecuencia que el gesto de control. El orden de los dos gestos se alterna entre conductores para evitar efecto de orden.
- **Entorno común a ambas condiciones:**
  - Vehículo detenido y apagado (no se opera la app mientras se conduce, por seguridad).
  - Celular ubicado en el soporte habitual del conductor (parabrisas o tablero).
  - El observador se sienta en el asiento del copiloto, simulando al cobrador, y registra si nota actividad en el celular.
  - Tres intentos por conductor de cada gesto: primer intento con luz normal, segundo con iluminación reducida, tercero de noche o con la cabina oscura.
  - Entre intentos, el conductor descansa 2 minutos para evitar efecto de aprendizaje acumulado en el tercer intento.
- **Orden con EX-04:** con los conductores que participan también en EX-04, este se realiza primero y nunca el mismo día (ver 8.2.6).

**EX-04 — Cuándo no usaría el botón** (exploratoria: límites del grupo de estudio)

- Entrevista individual de 20 minutos; lugar elegido por el conductor (su vehículo, un café, etc.) para garantizar comodidad.
- Escenarios hipotéticos presentados en orden fijo: cobro de cupo, asalto, acoso a pasajera, accidente mecánico.
- No se muestra ni describe el botón de Avisum antes de preguntar; se pregunta qué haría el conductor hoy. Por eso los conductores compartidos con EX-03 hacen EX-04 antes que EX-03.
- Confidencialidad explicada al inicio y grabación solo con consentimiento explícito.
- Al menos una conductora mujer en la muestra.

**EX-05 — Atención de la alerta en el panel** (belief-led, H-03)

- Operador sin más de 10 minutos de entrenamiento previo sobre el panel.
- Alertas inyectadas con `experiment_session: true`, clasificadas por gravedad.
- Una sesión diurna y una de madrugada, para cubrir el turno nocturno descrito en 2.2.2.

**EX-06 — Dispositivos y cobertura de los conductores** (exploratoria: límites del grupo de estudio)

- Conductores de rutas identificadas como de riesgo (2.2.2).
- Encuesta breve (5 minutos) sin mostrar el prototipo de Avisum.
- Medición de señal hecha en un recorrido real, no simulada.

**EX-07 — Precisión del sensor de pasajeros** (belief-led, H-06)

- Unidad con el sensor de conteo ya instalado y en funcionamiento.
- Recorrido con al menos un tramo de hora punta y uno de hora valle.
- Un observador dedicado exclusivamente al conteo manual de referencia, sin otras tareas.

**EX-08 — Disposición a pagar S/ 99 por unidad al mes** (belief-led, H-04)

- Empresas con 3 o más unidades en operación.
- Demostración en vivo de 15 a 20 minutos antes de preguntar por el precio.
- Representante con poder de decisión o acceso directo a quien decide (coordinar con EX-09/EQ-03 cuando sea posible).

**EX-09 — Percepción de protección vs. vigilancia** (belief-led, H-07)

- Conductores que ya usaron o vieron el prototipo de seguimiento.
- Explicación neutral del propósito del seguimiento antes de aplicar la escala Likert, para no inducir la respuesta.
- Incluir al menos una conductora mujer en la muestra.

**EX-10 — Verificación de identidad y tiempo de inicio de jornada** (belief-led, H-05)

- Medición en el momento real de inicio de turno (de madrugada, según 2.2.2), no simulada en otro horario.
- Al menos un intento de verificación con poca luz.
- Registrar el método usado (QR o facial) para poder comparar ambos.

**Ambiente Experimental (resumen consolidado).** La siguiente tabla reúne, en un solo lugar, el entorno técnico y físico ya descrito arriba para cada estudio, para no tener que recorrer los cuatro bloques por separado.

| Experimento | Tipo de ambiente | Elementos del ambiente |
|---|---|---|
| EX-01 | Entrevista (sin sistema) | Oficina o lugar elegido por la empresa; entrevistador neutro; sin mostrar el prototipo de Avisum para no sesgar las respuestas. |
| EX-02 | Campo, sistema real desplegado | Vehículo en movimiento en recorrido urbano (≥ 20 min); 3 condiciones de red (4G estable, 4G débil, pérdida con recuperación); backend activo y backend en arranque en frío; sesión diurna y nocturna por condición. |
| EX-03 | Laboratorio ligero, prototipo real | Vehículo detenido y apagado (por seguridad); celular en el soporte habitual; observador en el asiento de copiloto; 3 intentos por conductor con iluminación decreciente (normal → reducida → nocturna). |
| EX-04 | Entrevista (sin sistema) | Lugar elegido por el conductor para su comodidad; escenarios hipotéticos en orden fijo; confidencialidad explicada antes de empezar; grabación solo con consentimiento explícito. |
| EX-05 | Campo, sistema real desplegado | Panel ya desplegado; operador sin entrenamiento previo mayor a 10 min; alertas de prueba marcadas `experiment_session: true`; sesión diurna y de madrugada. |
| EX-06 | Campo, sin sistema | Recorrido real de ruta de riesgo; medición de señal con app dedicada; encuesta breve sin mostrar Avisum. |
| EX-07 | Campo, sistema real desplegado | Unidad con sensor instalado; recorrido con tramo de hora punta y de hora valle; observador dedicado al conteo manual. |
| EX-08 | Demo controlada | Empresas con 3+ unidades; demo en vivo de 15-20 min; representante con poder de decisión. |
| EX-09 | Demo controlada | Conductores con experiencia previa en el prototipo; explicación neutral antes de la escala Likert. |
| EX-10 | Campo, sistema real desplegado | Inicio real de turno (madrugada); al menos un intento con poca luz; ambos métodos de verificación registrados. |

_Tabla 14.1. Ambiente experimental consolidado por estudio - Elaboración propia._

_Tabla 14. Condiciones por experimento - Elaboración propia._

---

### 8.2.5. Scale Calculations and Decisions.

La escala de cada experimento responde a la **certeza** (probabilidad de error aceptable) y a la **precisión** (cambio mínimo que se quiere poder detectar). La certeza se expresa con el nivel de significación α = 0,05, que limita los errores tipo I (afirmar un efecto que no existe), y con el poder estadístico 1 − β = 0,80, que limita los errores tipo II (no detectar un efecto que sí existe). La precisión se expresa con el **efecto mínimo detectable (MDE)**. En las preguntas exploratorias no se contrastan hipótesis, por lo que se usa un criterio de parada en lugar de α y poder.

| Experimento | Tipo | Certeza | Precisión (MDE) | Muestra | Justificación | Duración estimada |
|---|---|---|---|---|---|---|
| EX-01 | Exploratoria | No aplica. Criterio de parada: no aparecen motivos o pasos nuevos en 2 entrevistas seguidas | No aplica | 5 empresas, 2 incidentes por empresa (10 incidentes totales) | La saturación temática en entrevistas exploratorias del sector transporte suele alcanzarse entre 5 y 8 participantes. Se añaden 2 empresas nuevas a las 3 ya conocidas para ampliar diversidad. | 1 semana |
| EX-02 | Belief-led (H-01) | α = 0,05 (bilateral); poder 0,80 | Frente al umbral, con n = 30 por condición de red: d ≈ 0,53, equivalente a ≈ 1,1 s si la desviación estándar de la latencia fuera 2 s. Frente a la llamada (30 alertas contra 10 llamadas): d ≈ 1,05, equivalente a ≈ 3,1 s si la desviación estándar fuera 3 s | 90 alertas (30 por condición de red) + 10 llamadas de comparación | Solo se afirmarán diferencias grandes frente a la llamada, lo que es coherente con la ventaja esperada de varios segundos. Las 10 llamadas permiten estimar el intervalo de confianza del tiempo de llamada. Las sesiones se reparten además entre backend activo y en frío y entre día y noche (unas 7 u 8 alertas por combinación), por lo que el análisis estadístico se hace por condición de red y esas dos variables se reportan de forma descriptiva. Las desviaciones estándar son supuestos que se ajustarán con la primera sesión | 1 semana (después de EX-01) |
| EX-03 | Belief-led (H-02) | α = 0,05; poder 0,80 | Tasa de fallo detectable ≈ 10 % (con 15 intentos de alerta, probabilidad 0,80 de ver al menos un fallo) | 5 conductores, 3 intentos de alerta y 3 del gesto de control cada uno (15 + 15 intentos) | La prueba es formativa: busca fallos sistemáticos, no estimar una proporción con precisión. Si no se observa ningún fallo en 15 intentos, el límite superior unilateral al 95 % de la tasa de fallo es ≈ 18 %. Los intentos de un mismo conductor no son independientes, por lo que el cálculo es una aproximación. El gesto de control se compara de forma descriptiva. Se prioriza incluir a los 3 conductores ya entrevistados por su familiaridad con el contexto | 2 a 3 días (en paralelo con EX-01) |
| EX-04 | Exploratoria | No aplica. Criterio de parada: saturación de motivos de no uso | No aplica | 6 conductores | Se incluyen los 3 ya entrevistados más 3 nuevos de rutas distintas para maximizar diversidad de respuestas. | 1 semana (en paralelo con EX-01) |
| EX-05 | Belief-led (H-03) | No se calcula poder formal: muestra pequeña y formativa | Detectar fallos sistemáticos de reacción, no estimar una proporción con precisión | 5 operadores, 2 alertas cada uno (10 observaciones) | Prueba de usabilidad ligera, análoga a EX-03; prioriza identificar problemas de UX sobre la precisión estadística | 3 a 5 días (después de EX-02) |
| EX-06 | Exploratoria | No aplica. Criterio de parada: no aparecen nuevos modelos o patrones de cobertura en 2 recorridos seguidos | No aplica | 10 conductores (encuesta), 1 a 2 recorridos | Encuesta rápida de caracterización; no requiere tamaño muestral estadístico | 3 a 4 días (en paralelo con EX-01) |
| EX-07 | Belief-led (H-06) | α = 0,05; poder 0,80 (aproximado) | MDE de precisión ≈ 5 puntos porcentuales frente al umbral de 90 %, asumiendo desviación moderada entre tramos | 1 a 2 unidades, 1 recorrido completo por unidad | Prueba formativa centrada en detectar errores grandes del sensor (subidas/bajadas simultáneas), no en estimar la precisión exacta | 2 a 3 días |
| EX-08 | Belief-led (H-04) | No aplica (criterio de decisión binario por empresa, no prueba de hipótesis clásica) | Proporción mínima 3 de 5 (60 %) | 5 empresas | Muestra pequeña y de alto costo de reclutamiento; el umbral de 3/5 ya está fijado en la Tabla 11 (H-04) | 1 semana |
| EX-09 | Belief-led (H-07) | No aplica (criterio de decisión binario, proporción mínima) | Proporción mínima 4 de 5 (80 %) | 5 conductores | Igual lógica que H-02/H-06: proporción de éxito con muestra pequeña y formativa | 2 a 3 días (combinable con EX-04) |
| EX-10 | Belief-led (H-05) | α = 0,05; poder 0,80 (aproximado) | MDE ≈ 5 s frente al umbral de 30 s, asumiendo desviación estándar de 8-10 s | 5 conductores, 2 intentos cada uno (10 observaciones) | Tamaño reducido por tratarse de una medición operativa de bajo riesgo, ya implementada en producción | 2 a 3 días |

_Tabla 15. Escala y decisiones de tamaño muestral - Elaboración propia._

**Límite del criterio de entrega de EX-02.** La tasa de entrega se reporta con su intervalo de confianza de Clopper-Pearson. Con 30 de 30 alertas entregadas en una condición de red, el límite inferior unilateral al 95 % es 90,5 %; con las 90 alertas en conjunto (90 de 90) sería 96,7 %. Por eso el umbral de 95 % por condición se aplica como **criterio de decisión** y no como prueba concluyente.

**Decisiones de secuenciación**

EX-01 y EX-04 se ejecutan primero y en paralelo porque no requieren construir nada nuevo y EX-01 entrega la línea base que valida EX-02. EX-02 comienza solo cuando EX-01 ha concluido. EX-03 puede ejecutarse en paralelo con EX-01 y EX-04, siempre que los conductores que participan en ambos experimentos hagan primero EX-04 y que no participen en los dos el mismo día, para no exponerlos al botón antes de la entrevista.

---

### 8.2.6. Methods Selection.

La selección del método para cada experimento obedece a la naturaleza de la pregunta y al estado de desarrollo del producto. Se distingue el **objeto de investigación** (la pregunta o hipótesis, que no cambia) del **método** (la técnica con la que se responde). El método elegido es siempre la cosa más simple y útil (*Simplest Useful Thing*) que permite alcanzar la muestra y las condiciones de la sección 8.2.5.

| Experimento | Objeto de investigación | Método principal | Razón de elección (cosa más simple y útil) |
|---|---|---|---|
| EX-01 | EQ-01: cómo se entera y reacciona hoy una empresa ante un incidente | Entrevista semiestructurada de reconstrucción cronológica | Pregunta exploratoria sin hipótesis previa. Se necesita el detalle del proceso real de respuesta, no una medición puntual. No requiere el sistema construido. |
| EX-02 | H-01 (BQ-02): la alerta es más rápida que la llamada | Prueba de campo cuantitativa con cronometría y logs del backend | El sistema ya está desplegado en Render; la pregunta exige medidas numéricas de latencia bajo condiciones controladas pero realistas. El log del backend complementa la cronometría manual y reduce sesgo de observador. |
| EX-03 | H-02 (BQ-01): la activación es discreta | Prueba de usabilidad con observador encubierto y gesto de control | La pregunta mezcla rendimiento (tiempo y toques) y comportamiento social (si el agresor lo detecta). Un estudio de laboratorio ligero con observador simula el contexto sin requerir un escenario de riesgo real. |
| EX-04 | EQ-04: cuándo un conductor no usaría el botón | Entrevista semiestructurada con escenarios hipotéticos | Pregunta exploratoria sobre comportamiento en situaciones de riesgo. No es ético ni práctico replicar las situaciones reales; los escenarios permiten aproximarse a las motivaciones sin exponer a los participantes. |
| EX-05 | H-03 (BQ-03): la central reacciona a tiempo | Prueba de usabilidad con alertas inyectadas y cronometría del panel | El panel ya está desplegado; basta con inyectar alertas de prueba y cronometrar, sin construir nada nuevo. |
| EX-06 | EQ-02: dispositivos y cobertura de los conductores | Encuesta corta + medición de señal en campo | Pregunta exploratoria de caracterización; una encuesta y una medición de señal son más simples que instrumentar el celular de cada conductor. |
| EX-07 | H-06 (BQ-06): el sensor cuenta con precisión aceptable | Conteo manual de referencia en paralelo al sensor | El sensor ya está instalado; comparar contra un conteo manual es la forma más simple de validar su precisión real. |
| EX-08 | H-04 (BQ-04): las empresas pagarían S/ 99 | Demostración en vivo + pregunta directa de disposición de pago | Preguntar directamente tras ver el sistema funcionando es más simple y realista que una encuesta sin contexto. |
| EX-09 | H-07 (BQ-07): el seguimiento se percibe como protección | Demostración + escala Likert | Una escala Likert corta tras ver la función es suficiente para contrastar percepción de protección vs. vigilancia. |
| EX-10 | H-05 (BQ-05): la verificación no retrasa el inicio de jornada | Cronometraje del flujo ya implementado en producción | El flujo de verificación ya existe (8.3); medirlo en campo es más simple que simular un flujo aparte. |

_Tabla 16. Selección de métodos - Elaboración propia._

**Reglas de ejecución**

- **No solapar experimentos sobre un mismo tema con un mismo participante.** EX-03 y EX-04 comparten conductores y tratan el mismo botón de alerta. Con esos conductores, EX-04 se realiza antes que EX-03 y nunca el mismo día, para que nadie vea el botón antes de la entrevista.
- **No causar daño.** Ningún experimento opera la app con la unidad en marcha ni reproduce una situación de riesgo real. Se explica la confidencialidad al inicio, la grabación requiere consentimiento explícito y los datos de los conductores se usan solo para este fin.
- **Datos de prueba separados.** Durante EX-02 y EX-03 se activa el flag `experiment_session: true` (8.2.8) para no mezclar estos datos con los de producción.

---

### 8.2.7. Data Analytics: Goals, KPIs and Metrics Selection.

**Objetivo analítico general**

Determinar si las premisas centrales de Avisum son suficientemente sólidas para invertir en el siguiente ciclo de desarrollo, o si alguna de ellas requiere rediseño antes de continuar.

**KPIs por pregunta**

| Pregunta | KPI principal | Umbral de éxito | Acción si no se cumple |
|---|---|---|---|
| BQ-02 | Latencia mediana de alerta extremo a extremo (s) | ≤ 5 s en el panel; ≤ 10 s el ACK | Revisar protocolo de comunicación (WebSocket vs. polling) |
| BQ-02 | Tasa de entrega de alertas | ≥ 95 % | Implementar reintento automático con almacenamiento local offline |
| BQ-01 | Proporción de activaciones discretas exitosas | ≥ 4/5 conductores | Rediseñar la ubicación y el gesto del botón de alerta |
| BQ-03 | Tiempo de reacción del operador ante la alerta | ≤ 2 min | Agregar sonido y notificación push al panel; revisar UX |
| BQ-04 | Proporción de empresas con disposición a pagar | ≥ 3/5 | Revisar el modelo de precios o el empaquetado de la solución |
| BQ-05 | Tiempo medio de verificación de identidad | ≤ 30 s | Simplificar el flujo de validación (menos pasos, biometría más rápida) |
| BQ-06 | Precisión del sensor de conteo | ≥ 90 % | Evaluar tecnología alternativa de sensor o ajustar el modelo de detección |
| BQ-07 | Proporción de conductores con percepción de protección | ≥ 4/5 | Ajustar comunicación del producto y agregar controles de privacidad visibles |

_Tabla 17. KPIs y umbrales de decisión - Elaboración propia._

**Análisis estadístico aplicado**

- EX-02: Mediana y percentil 95 de latencia por condición de red; contraste de la mediana frente al umbral de 5 s con la prueba de Wilcoxon de rangos con signo; intervalo de confianza de Clopper-Pearson al 95 % para la tasa de entrega; comparación de la alerta con la llamada con la prueba de Mann-Whitney U (muestras independientes).
- EX-03: Proporción de éxito con intervalo de confianza exacto de Clopper-Pearson; tiempo medio de activación con desviación estándar; tasa de detección del gesto de control comparada de forma descriptiva.
- EX-01 y EX-04: Análisis temático inductivo; frecuencia de menciones por categoría de respuesta.

**Regla de decisión**

Para cada pregunta belief-led se compara el resultado con el criterio de éxito de la Tabla 11, con α = 0,05. Si se cumple, se rechaza H0; si no se cumple, no se rechaza H0 y se aplica la acción de la Tabla 17. En ningún caso la hipótesis se "demuestra como verdadera": solo se informa si los datos la contradicen o no.

---

### 8.2.8. Web and Mobile Tracking Plan.

El plan de tracking define los eventos que la app móvil del conductor y el panel web de la central deben registrar para alimentar los KPIs de los experimentos y el monitoreo continuo del producto.

**Eventos de la app del conductor**

| Evento | Propiedades | Propósito |
|---|---|---|
| `session_start` | `conductor_id`, `service_id`, `timestamp`, `device_model`, `os_version` | Medir adopción y detectar dispositivos con problemas |
| `identity_verification_start` | `conductor_id`, `timestamp`, `method` (QR / facial) | Iniciar medición del tiempo de verificación (H-05) |
| `identity_verification_complete` | `conductor_id`, `timestamp`, `duration_ms`, `success` | Cerrar medición de verificación; detectar fallos |
| `service_started` | `conductor_id`, `service_id`, `timestamp` | Confirmar inicio de jornada registrado |
| `alert_button_pressed` | `conductor_id`, `service_id`, `timestamp`, `battery_level`, `network_type` | Inicio de medición de latencia (PM-01) |
| `alert_ack_received` | `conductor_id`, `alert_id`, `timestamp`, `latency_ms` | Tiempo hasta ACK (PM-01, H-01) |
| `service_ended` | `conductor_id`, `service_id`, `timestamp` | Cierre de jornada |
| `session_end` | `conductor_id`, `timestamp`, `duration_ms` | Duración de sesión para métricas de retención |

**Eventos del panel web de la central**

| Evento | Propiedades | Propósito |
|---|---|---|
| `alert_received` | `alert_id`, `service_id`, `timestamp`, `severity_level`, `latency_from_press_ms` | Latencia extremo a extremo (EX-02, PM-01) |
| `alert_viewed` | `alert_id`, `operator_id`, `timestamp` | Tiempo de reacción del operador (H-03) |
| `alert_action_taken` | `alert_id`, `operator_id`, `action_type`, `timestamp` | Cierre del ciclo de respuesta; alimenta BM-04 |
| `panel_session_start` | `operator_id`, `timestamp` | Verificar cobertura horaria del panel (K-02) |
| `vehicle_location_updated` | `vehicle_id`, `lat`, `lng`, `timestamp` | Seguimiento GPS continuo |
| `passenger_count_updated` | `vehicle_id`, `count`, `timestamp`, `source` (sensor / manual) | Precisión del conteo (PM-05) |

**Consideraciones de implementación**

- Todos los eventos se envían a un endpoint de analytics propio (`/api/v1/events`) para evitar dependencia de terceros en zonas con tráfico restringido.
- Los eventos del conductor se almacenan localmente en SQLite si no hay conexión y se sincronizan al recuperar señal, garantizando trazabilidad incluso en zonas de cobertura débil (K-04).
- El `timestamp` siempre es UTC; la conversión a hora local se realiza en el panel.
- Durante los experimentos EX-02 y EX-03 se activa un flag `experiment_session: true` en los eventos para segmentar los datos de prueba de los de producción futura.

_Tabla 18. Plan de tracking web y móvil - Elaboración propia._

---


## 8.3. Experimentation

En esta sección se presenta la fase de Experimentación de Avisum, que lleva los experimentos planificados (sección 8.1) y diseñados (sección 8.2) a trabajo ejecutable por el equipo. El punto de partida es un sistema que ya cuenta con su primera versión: las 37 historias del Capítulo III se completaron en el Sprint 1 (sección 5.2.1). Lo que falta no es más funcionalidad de negocio, sino la capacidad de **medir** si esa funcionalidad cumple lo que el equipo cree. Por eso, las historias de esta sección no reemplazan a las del Capítulo III: se suman a ellas y registran los datos que necesitan los experimentos EX-01 a EX-04 (8.1.5) y el plan de tracking de la sección 8.2.8.

Se trabaja con dos familias de hipótesis que no deben confundirse. Las **hipótesis Lean UX H1 a H4** (sección 1.2.2.3) son las del producto y se resumen en la Tabla 19. Las **hipótesis de experimento H-01 a H-07** (sección 8.2.1) son las que se contrastan en cada experimento; cada historia indica a cuáles aporta datos. Las historias cuyo experimento aparece como “—” sostienen una hipótesis Lean UX, pero la sección 8.2 todavía no define un experimento para ellas.

| Hipótesis | Lo que el equipo cree | Evidencia que el sistema debe poder entregar |
| :--: | :--: | :--: |
| H1 | La gestión de alertas permite al conductor comunicar un riesgo a la central de forma más rápida y oportuna. | Tiempo entre la activación de una alerta y la confirmación de su recepción por la central. |
| H2 | Conocer el estado y la ubicación de las unidades mejora la supervisión de la empresa durante el servicio. | Uso del panel de supervisión y tiempo que toma ubicar una unidad. |
| H3 | Validar y autorizar al conductor antes del servicio mejora la trazabilidad de las operaciones. | Resultado de cada validación y tiempo hasta registrar el inicio del servicio. |
| H4 | Centralizar alertas, ubicaciones y servicios permite un mejor seguimiento de los incidentes. | Alertas almacenadas con su información y uso real del historial de emergencias. |

_Tabla 19. Hipótesis Lean UX que respalda la Experimentación - Elaboración propia._

Para construir estas historias se siguieron tres criterios del enfoque XDPD:

- **La cosa más simple y útil:** cada historia registra solo la información necesaria para responder una pregunta concreta, sin instrumentar todo el sistema.
- **Condiciones de control y experimental:** cada medición se etiqueta con su condición (por ejemplo, alerta de Avisum frente a llamada telefónica, o la condición de red) y los eventos de un experimento se separan de los de producción con el indicador experiment_session definido en la sección 8.2.8.
- **No causar daño:** ningún experimento puede degradar el botón de pánico. En ambas condiciones el conductor conserva el acceso completo a la alerta; la condición experimental solo agrega o mejora comportamiento, y las pruebas de activación (EX-03) se hacen con el vehículo detenido, como define la sección 8.2.4.

### 8.3.1. To-Be User Stories.

Las historias To-Be se agrupan en una nueva épica, EP006, que reúne el trabajo de instrumentación y operación de experimentos. EP006 se relaciona con EP002 (gestión de alertas) y con EP003 (seguimiento de unidades). Tres historias, US45, US46 y US48, profundizan funcionalidad de alertas ya existente, por lo que pertenecen directamente a EP002.

| Epic ID | Title | Description | Acceptance Criteria | Related to (Epic ID) |
| :--: | :--: | :--: | :--: | :--: |
| EP006 | Medición y operación de experimentos | Como equipo de producto, quiero registrar el comportamiento del sistema y comparar condiciones de experimento, para contrastar las hipótesis con evidencia y decidir qué mantener, cambiar o descartar. | No aplicable | EP002, EP003 |

_Tabla 20. Epic To-Be del proyecto - Elaboración propia._

La numeración continúa la del Capítulo III (US01 a US37). Se incorpora el actor **Equipo de producto**, que es quien consulta los resultados de los experimentos.

| Story ID | Title | User | Description | Acceptance Criteria | Epic ID | Priority | Hipótesis Lean UX | H. XDPD (8.2.1) | Experimento (8.1.5) |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| US38 | Registrar marcas de tiempo del ciclo de la alerta | Sistema | Como sistema, quiero registrar la hora de activación, recepción y confirmación de cada alerta, para calcular el tiempo de respuesta de la central. | **Escenario (Éxito):**</br> **Given** que un conductor activa una alerta durante un servicio activo,</br> **When** la central recibe y confirma la alerta,</br> **Then** el sistema guarda las tres marcas de tiempo asociadas a esa alerta.</br> **Escenario (Fracaso):**</br> **Given** que la alerta no recibe confirmación,</br> **When** vence el tiempo de espera,</br> **Then** el sistema conserva la activación y la recepción, deja la confirmación vacía y marca la alerta como no confirmada. | EP006 | Alta | H1 | H-01 | EX-02 |
| US39 | Registrar eventos de atención en el panel de supervisión | Sistema | Como sistema, quiero registrar cuándo un operador abre sesión en el panel, cuándo ve una alerta y cuándo consulta el estado o la ubicación de una unidad, para medir cuánto tarda la central en reaccionar. | **Escenario (Éxito):**</br> **Given** que un operador usa el panel de supervisión,</br> **When** abre sesión, ve una alerta o consulta una unidad,</br> **Then** el sistema registra el evento con el operador, la hora y la alerta o unidad involucrada.</br> **Escenario (Fracaso):**</br> **Given** que el registro del evento falla,</br> **When** el operador consulta la alerta o la unidad,</br> **Then** el panel muestra la información igualmente y el fallo queda anotado en el registro interno. | EP006 | Media | H2 | H-03 | — |
| US40 | Registrar resultado y duración del inicio de servicio | Sistema | Como sistema, quiero registrar el resultado de cada validación de conductor y el tiempo hasta el inicio del servicio, para evaluar la trazabilidad de las operaciones. | **Escenario (Éxito):**</br> **Given** que un conductor intenta iniciar su jornada,</br> **When** el sistema valida su identidad y su autorización,</br> **Then** registra el resultado (aceptada o rechazada), el motivo y el tiempo hasta el inicio del servicio.</br> **Escenario (Fracaso):**</br> **Given** que la validación fue rechazada,</br> **When** el conductor vuelve a intentarlo,</br> **Then** cada intento se registra por separado, sin sobrescribir los anteriores. | EP006 | Media | H3 | H-05 | — |
| US41 | Registrar consultas al historial de alertas | Sistema | Como sistema, quiero registrar cuándo una empresa consulta el historial de alertas, para saber si lo usa en el seguimiento de incidentes. | **Escenario (Éxito):**</br> **Given** que una empresa se encuentra en el historial de alertas,</br> **When** aplica un filtro o abre una alerta,</br> **Then** el sistema registra la consulta con la hora y el filtro usado.</br> **Escenario (Fracaso):**</br> **Given** que no existen alertas registradas,</br> **When** la empresa consulta el historial,</br> **Then** el sistema registra la consulta como una búsqueda sin resultados. | EP006 | Baja | H4 | — | — |
| US42 | Marcar sesiones y eventos de experimento | Sistema | Como sistema, quiero marcar los eventos registrados durante un experimento con su identificador y su condición (control o experimental), para separar los datos de prueba de los de producción y comparar las condiciones. | **Escenario (Éxito):**</br> **Given** que el equipo inicia una sesión de experimento e indica su condición,</br> **When** el conductor o la central generan eventos durante la sesión,</br> **Then** todos los eventos quedan con experiment_session en verdadero, el identificador del experimento y la condición, y la alerta de pánico funciona igual en ambas condiciones.</br> **Escenario (Fracaso):**</br> **Given** que no hay una sesión de experimento activa,</br> **When** se registran eventos,</br> **Then** quedan con experiment_session en falso y no entran en las métricas de ningún experimento. | EP006 | Alta | H1, H2, H3, H4 | H-01, H-02 | EX-02, EX-03 |
| US43 | Consultar métricas del experimento | Equipo de producto | Como equipo de producto, quiero consultar las métricas de cada condición, para contrastar los resultados con las hipótesis. | **Escenario (Éxito):**</br> **Given** que un experimento tiene datos registrados,</br> **When** el equipo consulta sus métricas,</br> **Then** el sistema muestra cada métrica por condición (control y experimental) junto con el número de observaciones.</br> **Escenario (Fracaso):**</br> **Given** que aún no hay datos suficientes,</br> **When** el equipo consulta las métricas,</br> **Then** el sistema indica que la muestra es insuficiente y no presenta conclusiones. | EP006 | Alta | H1, H2, H3, H4 | H-01 | EX-02 |
| US44 | Endpoint de métricas del experimento | Developer | Como developer, quiero consultar las métricas de un experimento mediante API, para usarlas en reportes y en el análisis de resultados. | **Escenario (Éxito):**</br> **Given** un identificador de experimento válido,</br> **When** se envía la consulta,</br> **Then** el API retorna las métricas por condición.</br> **Escenario (Fracaso):**</br> **Given** un identificador de experimento inválido,</br> **When** el API procesa la consulta,</br> **Then** retorna un error. | EP006 | Media | H1, H2, H3, H4 | H-01 | EX-02 |
| US45 | Marcar una alerta como atendida | Empresa | Como empresa, quiero marcar una alerta como atendida, para dejar registro de cuándo se resolvió el incidente. | **Escenario (Éxito):**</br> **Given** una alerta confirmada por la central,</br> **When** la empresa la marca como atendida,</br> **Then** el sistema guarda el nuevo estado y la hora.</br> **Escenario (Fracaso):**</br> **Given** una alerta no confirmada o que ya fue atendida,</br> **When** la empresa intenta marcarla como atendida,</br> **Then** el sistema rechaza la operación. | EP002 | Alta | H1, H4 | H-03 | — |
| US46 | Resumir incidentes por zona y franja horaria | Empresa | Como empresa, quiero ver un resumen de las alertas por zona y franja horaria, para identificar patrones de riesgo en mis rutas. | **Escenario (Éxito):**</br> **Given** que existen alertas con ubicación registrada,</br> **When** la empresa consulta el resumen,</br> **Then** el sistema agrupa las alertas por zona y franja horaria.</br> **Escenario (Fracaso):**</br> **Given** que las alertas no tienen ubicación registrada,</br> **When** la empresa consulta el resumen,</br> **Then** el sistema indica que no hay datos suficientes para agrupar. | EP002 | Media | H4 | — | — |
| US47 | Endpoint de eventos de analytics | Developer | Como developer, quiero un endpoint POST /api/v1/events que reciba los eventos de la app del conductor y del panel, para centralizar los datos de los experimentos sin depender de servicios de terceros. | **Escenario (Éxito):**</br> **Given** un evento válido con tipo, propiedades y marca de tiempo en UTC,</br> **When** se envía al endpoint,</br> **Then** el sistema lo guarda con su tipo y sus propiedades.</br> **Escenario (Fracaso):**</br> **Given** un evento con tipo desconocido o sin marca de tiempo,</br> **When** se envía al endpoint,</br> **Then** el API retorna un error y no lo guarda. | EP006 | Alta | H1, H2, H3, H4 | H-01, H-03, H-05 | EX-02 |
| US48 | Guardar eventos sin conexión y sincronizarlos | Sistema | Como sistema, quiero guardar en el celular los eventos y las alertas cuando no hay señal y enviarlos al recuperarla, para no perder datos en zonas de cobertura débil. | **Escenario (Éxito):**</br> **Given** que el celular del conductor no tiene conexión,</br> **When** el conductor activa una alerta o se genera un evento,</br> **Then** queda guardado en el celular y se envía en cuanto se recupera la señal, conservando su marca de tiempo original.</br> **Escenario (Fracaso):**</br> **Given** que el almacenamiento local falla,</br> **When** se genera un evento,</br> **Then** el fallo queda anotado en el registro interno y la alerta se sigue intentando enviar cuando haya señal. | EP002 | Alta | H1 | H-01 | EX-02 |

_Tabla 21. User Stories To-Be del proyecto - Elaboración propia._

### 8.3.2. To-Be Product Backlog.

El To-Be Product Backlog reúne las historias de la sección 8.3.1. El orden lo determina el valor para el negocio, según los Business Outcomes de la sección 1.2.2.2: primero se atiende el tiempo de respuesta ante alertas (US45, US38), luego se habilita el registro y la comparación de datos (US47, US48, US42, US43), después el resumen de incidentes para la empresa (US46) y, al final, el registro de uso del panel, de la validación y del historial, junto con el endpoint de métricas. Dentro de ese orden se respetan las dependencias técnicas: ninguna historia aparece antes de otra de la que depende. Las estimaciones usan la misma escala de Fibonacci (1, 2, 3, 5, 8) del Product Backlog de la sección 3.3. Las 37 historias del Capítulo III ya implementadas siguen siendo la base del producto.

Link: https://ivonneibanez.atlassian.net/jira/software/projects/AV/boards/38?filter=&groupBy=none

![To-Be Product Backlog en Jira](assets/img/ST_TO_BE_BACKLOG.png)

_Figura. To-Be Product Backlog en Jira - Elaboración propia._

Los Story Points y la asignación a Sprint 2 y Sprint 3 se detallan en las Tablas 22 y 23.

| Orden | User Story ID | Título | Descripción | Hipótesis Lean UX | Story Points | Experimento (8.1.5) |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| 1 | US45 | Marcar una alerta como atendida | Como empresa, quiero marcar una alerta como atendida, para dejar registro de cuándo se resolvió el incidente. | H1, H4 | 3 | — |
| 2 | US38 | Registrar marcas de tiempo del ciclo de la alerta | Como sistema, quiero registrar la hora de activación, recepción y confirmación de cada alerta, para calcular el tiempo de respuesta de la central. | H1 | 3 | EX-02 |
| 3 | US47 | Endpoint de eventos de analytics | Como developer, quiero un endpoint POST /api/v1/events que reciba los eventos de la app del conductor y del panel, para centralizar los datos de los experimentos sin depender de servicios de terceros. | H1, H2, H3, H4 | 3 | EX-02 |
| 4 | US48 | Guardar eventos sin conexión y sincronizarlos | Como sistema, quiero guardar en el celular los eventos y las alertas cuando no hay señal y enviarlos al recuperarla, para no perder datos en zonas de cobertura débil. | H1 | 5 | EX-02 |
| 5 | US42 | Marcar sesiones y eventos de experimento | Como sistema, quiero marcar los eventos registrados durante un experimento con su identificador y su condición (control o experimental), para separar los datos de prueba de los de producción y comparar las condiciones. | H1, H2, H3, H4 | 3 | EX-02, EX-03 |
| 6 | US43 | Consultar métricas del experimento | Como equipo de producto, quiero consultar las métricas de cada condición, para contrastar los resultados con las hipótesis. | H1, H2, H3, H4 | 5 | EX-02 |
| 7 | US46 | Resumir incidentes por zona y franja horaria | Como empresa, quiero ver un resumen de las alertas por zona y franja horaria, para identificar patrones de riesgo en mis rutas. | H4 | 5 | — |
| 8 | US39 | Registrar eventos de atención en el panel de supervisión | Como sistema, quiero registrar cuándo un operador abre sesión en el panel, cuándo ve una alerta y cuándo consulta el estado o la ubicación de una unidad, para medir cuánto tarda la central en reaccionar. | H2 | 2 | — |
| 9 | US40 | Registrar resultado y duración del inicio de servicio | Como sistema, quiero registrar el resultado de cada validación de conductor y el tiempo hasta el inicio del servicio, para evaluar la trazabilidad de las operaciones. | H3 | 3 | — |
| 10 | US44 | Endpoint de métricas del experimento | Como developer, quiero consultar las métricas de un experimento mediante API, para usarlas en reportes y en el análisis de resultados. | H1, H2, H3, H4 | 3 | EX-02 |
| 11 | US41 | Registrar consultas al historial de alertas | Como sistema, quiero registrar cuándo una empresa consulta el historial de alertas, para saber si lo usa en el seguimiento de incidentes. | H4 | 2 | — |

_Tabla 22. To-Be Product Backlog del proyecto (total: 37 Story Points) - Elaboración propia._

### 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle.

Los sprints de la Experimentación se ejecutan sobre el pipeline de integración y entrega continua descrito en el Capítulo VII, de modo que cada historia pasa por las mismas pruebas y validaciones antes de integrarse.

#### 8.3.3.1. To-Be Sprint Backlogs.

Las historias del To-Be Product Backlog se distribuyen en dos sprints siguiendo el orden de prioridad. Cada sprint tiene un objetivo asociado a las hipótesis que permite medir.

**Sprint 2 (17 Story Points).** Objetivo: poder medir el ciclo completo de una alerta, incluso sin señal, y etiquetar los datos por experimento y condición, que es lo necesario para ejecutar EX-02 y contrastar H-01.

**Sprint 3 (20 Story Points).** Objetivo: consultar las métricas por condición, registrar la atención de la central (H-03) y la validación del conductor (H-05), y entregar a la empresa el resumen de incidentes por zona y franja horaria.

| Sprint | US | Título | Tareas | SP |
| :--: | :--: | :--: | :--: | :--: |
| Sprint 2 | US45 | Marcar una alerta como atendida | Agregar el estado "Atendida" a la alerta; crear la acción en el panel de la empresa; guardar estado y hora; rechazar si la alerta no está confirmada | 3 |
| Sprint 2 | US38 | Registrar marcas de tiempo del ciclo de la alerta | Agregar los campos de hora de activación, recepción y confirmación; guardarlos en el flujo de la alerta; marcar la alerta como no confirmada al vencer el tiempo de espera | 3 |
| Sprint 2 | US47 | Endpoint de eventos de analytics | Crear el endpoint POST /api/v1/events; validar tipo y marca de tiempo UTC; guardar el evento con sus propiedades; documentar en Swagger | 3 |
| Sprint 2 | US48 | Guardar eventos sin conexión y sincronizarlos | Guardar localmente los eventos y alertas sin conexión; sincronizarlos al recuperar la señal con su marca de tiempo original; registrar los fallos de almacenamiento | 5 |
| Sprint 2 | US42 | Marcar sesiones y eventos de experimento | Agregar el indicador experiment_session y la condición a los eventos; guardar el identificador del experimento; excluir de las métricas los eventos sin sesión; verificar que la alerta de pánico siga disponible en ambas condiciones | 3 |
| Sprint 3 | US43 | Consultar métricas del experimento | Calcular las métricas por condición; crear la vista de métricas con el número de observaciones; mostrar el aviso de muestra insuficiente | 5 |
| Sprint 3 | US46 | Resumir incidentes por zona y franja horaria | Agrupar las alertas por zona y franja horaria; crear la vista del resumen; manejar las alertas sin ubicación | 5 |
| Sprint 3 | US39 | Registrar eventos de atención en el panel de supervisión | Registrar apertura de sesión, vista de alerta y consulta de unidad con operador y hora; evitar que un fallo del registro bloquee el panel | 2 |
| Sprint 3 | US40 | Registrar resultado y duración del inicio de servicio | Registrar resultado, motivo y tiempo de cada validación; guardar cada intento por separado | 3 |
| Sprint 3 | US44 | Endpoint de métricas del experimento | Crear el endpoint GET de métricas por experimento; devolver error ante un identificador inválido; documentar en Swagger | 3 |
| Sprint 3 | US41 | Registrar consultas al historial de alertas | Registrar la consulta al historial con hora y filtro; registrar las búsquedas sin resultados | 2 |

_Tabla 23. To-Be Sprint Backlogs del proyecto - Elaboración propia._

#### 8.3.3.2. Implemented To-Be Landing Page Evidence

Esta sección presenta el estado del Landing Page de Avisum durante la Experimentación. Las historias To-Be (Tabla 21) se concentran en la instrumentación del sistema, el panel de la empresa y la aplicación del conductor, por lo que el Landing Page se mantiene como la versión implementada en el Capítulo V, sin historias To-Be asociadas.

**URL desplegada:** https://lading-page-six-psi.vercel.app/

**Stack:** React + TypeScript + Vite + Tailwind CSS, desplegado en Vercel.

* Header y texto informativo

  <img src="assets/img/visualizacionLanding.png" alt="Visualización Landing">

* Estadísticas

  <img src="assets/img/Estadistica.png" alt="Estadística">

* Capas de defensa

  <img src="assets/img/CapasDeDefensa.png" alt="Capas de Defensa">

* Cómo funciona Avisum

  <img src="assets/img/ComoFunciona.png" alt="Cómo funciona Avisum">

_Figura. Landing Page vigente durante la Experimentación - Elaboración propia._

---

#### 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence

Esta sección presenta la aplicación web, es decir, el panel de la empresa y el centro de operaciones, donde se implementaron las historias To-Be de los sprints de Experimentación.

**URL desplegada:** https://avisum-frontend.vercel.app

**Repositorio:** `github.com/DiExpe-Grupo4/Avisum-Frontend`

**Stack:** Angular (standalone components + signals), organizado por bounded context.

**Historias implementadas en la aplicación web:**

| Sprint | Historia | Alcance implementado en la web | Estado |
|---|---|---|---|
| Sprint 2 | US45 Marcar una alerta como atendida | Acción "Marcar como atendida" en el panel de la empresa | Implementado |
| Sprint 3 | US39 Registrar eventos de atención en el panel | Registro de apertura de sesión, vista de alerta y consulta de unidad | Implementado |
| Sprint 3 | US43 Consultar métricas del experimento | Vista de métricas por condición, con aviso de muestra insuficiente | Implementado |
| Sprint 3 | US46 Resumir incidentes por zona y franja horaria | Vista del resumen de incidentes | Implementado |
| Sprint 3 | US41 Registrar consultas al historial de alertas | Registro de la consulta al historial con hora y filtro | Implementado |

_Tabla 24. Historias To-Be implementadas en la aplicación web - Elaboración propia._

* Panel de administración, con las alertas recientes sobre las que se agrega el estado "Atendida" (US45)

  <img src="assets/img/PanelDeAdministracion.png" alt="Panel de administración">

* Dashboard del conductor

  <img src="assets/img/dashboardConductor.png" alt="Dashboard del conductor">

* Mapa del conductor

  <img src="assets/img/MapaConductor.png" alt="Mapa del conductor">

_Figura. Vistas de la aplicación web durante la Experimentación - Elaboración propia._

---

#### 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence

Esta sección presenta la aplicación móvil nativa del conductor, donde se implementaron las historias To-Be de los sprints de Experimentación.

**Historias implementadas en la aplicación móvil:**

| Sprint | Historia | Alcance implementado en la app móvil | Estado |
|---|---|---|---|
| Sprint 2 | US38 Registrar marcas de tiempo del ciclo de la alerta | Registro de la hora de activación de la alerta | Implementado |
| Sprint 2 | US48 Guardar eventos sin conexión y sincronizarlos | Almacenamiento local de eventos y alertas, y sincronización al recuperar la señal con su marca de tiempo original | Implementado |
| Sprint 2 | US42 Marcar sesiones y eventos de experimento | Indicador de sesión de experimento y condición en los eventos | Implementado |
| Sprint 3 | US40 Registrar resultado y duración del inicio de servicio | Registro del resultado, el motivo y el tiempo de cada validación del conductor | Implementado |

_Tabla 25. Historias To-Be implementadas en la aplicación móvil - Elaboración propia._

* Pantalla principal con el botón de pánico (flujo donde se registran las marcas de tiempo de US38)

  ![Home](assets/img/nativemobile/home.jpeg)

* Alerta en preparación

  ![Alerta](assets/img/nativemobile/alerta.jpeg)

* Alerta enviada (flujo que US48 conserva sin conexión)

  ![Alerta enviada](assets/img/nativemobile/alerta-enviada.jpeg)

* Escaneo y verificación del conductor (flujo de inicio de servicio de US40)

  ![Verificación](assets/img/nativemobile/scan.jpeg)

_Figura. Pantallas de la aplicación móvil durante la Experimentación - Elaboración propia._

---

#### 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence

Esta sección presenta el backend, donde se implementaron las historias To-Be de los sprints de Experimentación: el registro de eventos, el etiquetado por experimento y condición, y la consulta de métricas.

**URL desplegada:** https://avisum-backendv2.onrender.com

**Repositorio:** `github.com/DiExpe-Grupo4/avisum-backendv2`

**Stack:** Spring Boot (Java), arquitectura DDD + CQRS, documentación con Springdoc/OpenAPI, desplegado con Docker en Render.

**Historias implementadas en el backend:**

| Sprint | Historia | Alcance implementado en el backend | Estado |
|---|---|---|---|
| Sprint 2 | US45 Marcar una alerta como atendida | Estado "Atendida" en la alerta; rechazo si la alerta no está confirmada | Implementado |
| Sprint 2 | US38 Registrar marcas de tiempo del ciclo de la alerta | Campos de hora de activación, recepción y confirmación | Implementado |
| Sprint 2 | US47 Endpoint de eventos de analytics | `POST /api/v1/events` con validación de tipo y marca de tiempo UTC | Implementado |
| Sprint 2 | US42 Marcar sesiones y eventos de experimento | Indicador `experiment_session` y condición en los eventos | Implementado |
| Sprint 3 | US44 Endpoint de métricas del experimento | `GET` de métricas por experimento, con error ante identificador inválido | Implementado |
| Sprint 3 | US43 Consultar métricas del experimento | Cálculo de métricas por condición y número de observaciones | Implementado |
| Sprint 3 | US46 Resumir incidentes por zona y franja horaria | Agrupación de alertas por zona y franja | Implementado |
| Sprint 3 | US41, US40, US39 | Registro de consultas al historial, del inicio de servicio y de eventos del panel | Implementado |

_Tabla 26. Historias To-Be implementadas en el backend - Elaboración propia._

* Backend desplegado

  <img src="assets/img/BackendDeployado.png" alt="Backend desplegado">

* Swagger del backend

  <img src="assets/img/SwaggerDeployado.png" alt="Swagger desplegado">

_Figura. Backend y documentación OpenAPI durante la Experimentación - Elaboración propia._

---

#### 8.3.3.6. Team Collaboration Insights

Esta sección muestra cómo se desarrolló el trabajo del equipo durante la Experimentación, con los analíticos de GitHub del Hito 3 y su interpretación.

<p align="center">
  <img src="assets/img/report_insight_hito3_v2.png" alt="Insights GitHub - Hito 3" width="700">
</p>

_Figura. Contribuciones al repositorio del informe en el Hito 3 - Elaboración propia._

<p align="center">
  <img src="assets/img/Network_3Avissum_recorte.png" alt="Network graph - Hito 3" width="800">
</p>

_Figura. Network graph del repositorio en el Hito 3: ramas por capítulo integradas en `develop` y `main` - Elaboración propia._

**Interpretación:**

Entre el 29 de agosto y el 28 de noviembre de 2026, el repositorio del informe acumula 124 commits en `main`, sin contar los de merge, repartidos entre cinco colaboradores: MarlonLasarte con 41 commits (1562 líneas agregadas y 617 eliminadas), AbigailRV con 30 (2497 y 2058), borisalvaradomillanPE con 30 (898 y 137), CarlosBlancas969 con 18 (568 y 33) y Lopescamos con 5 (840 y 19). Los aportes se distribuyen de forma equilibrada: ningún integrante concentra más de un tercio de los commits y todos participan en el informe.

La actividad se concentra en tres momentos: la semana del 7 de septiembre, con el pico más alto (más de 60 contribuciones), que corresponde a la elaboración de los primeros capítulos; la semana del 5 de octubre, con el avance de los capítulos V a VII; y la primera semana de noviembre, con el cierre de los capítulos VI, VII y VIII. El trabajo se coordinó con ramas por capítulo (`Capitulo6`, `Capitulo7`, `Capitulo8`) integradas en `develop` y luego en `main`, como se observa en el Network graph.

El número de commits no mide por sí solo el esfuerzo: Lopescamos, por ejemplo, tiene pocos commits pero con muchas líneas agregadas, porque subió secciones completas del capítulo de experimentos. Estos analíticos corresponden al repositorio del informe; el trabajo sobre el código de la aplicación web, la aplicación móvil y el backend se registra en sus propios repositorios.

### 8.3.4. To-Be Validation Interviews

#### 8.3.4.1. Diseño de Entrevistas

**Segmento objetivo 1: Conductores (Operarios de transporte público)**

**Elementos a validar:**  
Aplicación móvil del conductor y experiencia operativa durante el servicio.

**User Flows a validar**

**1. Inicio y gestión de turno**
- Iniciar sesión como conductor.
- Visualizar turno asignado.
- Revisar ruta, unidad y horario.
- Iniciar y finalizar servicio.

**2. Reporte de incidencias y alertas**
- Registrar una emergencia o problema durante el recorrido.
- Enviar alerta al centro de control.
- Visualizar confirmación de atención.

**3. Seguimiento del recorrido**
- Revisar información de la ruta.
- Consultar estado del viaje.
- Ver información del servicio en tiempo real.

**4. Registro de pasajeros**
- Revisar cantidad de pasajeros.
- Actualizar información del servicio.

**Tareas asignadas**
1. Ingresar al aplicativo con sus credenciales.
2. Revisar el turno asignado.
3. Identificar ruta y unidad asignada.
4. Iniciar un servicio de transporte.
5. Simular una alerta de emergencia.
6. Verificar que la alerta llegue al centro de control.
7. Finalizar el turno y revisar el resumen del servicio.

**Preguntas de validación**
1. ¿La información mostrada al iniciar sesión permite entender rápidamente el servicio?
2. ¿El proceso de iniciar y finalizar un turno es sencillo para su trabajo diario?
3. ¿Registrar una emergencia o enviar una alerta sería fácil durante una situación real?
4. ¿La información del recorrido en tiempo real ayudaría a mejorar su trabajo?
5. ¿Qué parte de la aplicación considera más útil y qué debería mejorar?
6. Del 1 al 5, ¿qué tan probable sería utilizar esta aplicación durante sus jornadas? ¿Por qué?


**Segmento objetivo 2: Empresas / Consorcios de transporte público**

**Elementos a validar:**  
Landing Page y Panel Administrativo Web (Dashboard SafeBus).

**User Flows a validar**

**1. Gestión administrativa (ADMIN)**
- Ingresar al panel administrativo.
- Revisar centro de control.
- Gestionar conductores.
- Revisar unidades asignadas.
- Consultar historial de turnos.
- Visualizar estado de servicios.

**2. Monitoreo y control operativo**
- Revisar vehículos activos.
- Consultar rutas en operación.
- Visualizar información en tiempo real.
- Identificar incidencias.

**3. Gestión de alertas**
- Recibir alerta enviada por conductor.
- Revisar información del incidente.
- Dar seguimiento al evento.

**4. Reportes operativos**
- Revisar resumen del servicio.
- Consultar kilómetros recorridos.
- Revisar pasajeros registrados.
- Analizar rendimiento operativo.

**Tareas asignadas**
1. Explorar el Landing Page e identificar qué problema resuelve SafeBus.
2. Ingresar al dashboard administrativo.
3. Revisar conductores registrados.
4. Consultar una unidad asignada.
5. Revisar historial de turnos.
6. Identificar un servicio finalizado.
7. Revisar una alerta generada.
8. Consultar resumen operativo del día.

**Preguntas de validación**
1. ¿El dashboard permite encontrar fácilmente la información necesaria para controlar conductores, unidades y servicios?
2. ¿La gestión de turnos e historial de operaciones ayudaría a mejorar el control de la empresa?
3. ¿La información de una alerta es suficiente para tomar decisiones ante una incidencia?
4. ¿La visualización del estado de vehículos y servicios en tiempo real facilita la supervisión?
5. ¿Qué funcionalidad considera más importante y qué aspecto debería mejorarse?
6. Del 1 al 5, ¿qué tan probable sería implementar SafeBus en su empresa? ¿Por qué?

#### 8.3.4.2. Registro de Entrevistas

**User Persona del Segmento Objetivo 1: Conductores (Operarios de transporte público)**

- **Nombres y apellidos:** **PABLO CHACOT** 
- **Género:** Masculino
- **Edad:** 22 años

<div align="center">
      <img src= "assets/img/Entrevista Paco Segmento 1.png" alt="Entrevista Paco Segmento 1" >

</div>

- **Inicio:** 0:00
- **Duración:** 6:59 min
- **URL:** [[https://upcedupe-my.sharepoint.com/:v:/g/personal/u202311082_upc_edu_pe/IQDu-vGArPjvQZbIJN1-flTDAfRFYF3reEetcAV8P1jpORY?](https://youtu.be/-4608rQgS-Y) e=wT3QkQ&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://youtu.be/-4608rQgS-Y)
- **Resumen:** Paco percibe la aplicación como una herramienta clara y fácil de usar, mostrando comodidad y familiaridad con cada paso que se le presenta. Repite varias veces que el sistema es “sencillo” e “intuitivo”, lo que refleja que no encuentra fricciones ni confusiones en el flujo. También valora especialmente la utilidad práctica de los sensores y las alertas, porque entiende que aportan información clave para la seguridad durante la actividad del transporte público. En general, su actitud es positiva, receptiva y sin objeciones técnicas importantes, transmitiendo que la app le parece funcional, bien organizada y adecuada para usuarios que quieren gestionar su seguridad.


---

- **Nombres y apellidos:** **VANESSA NUÑEZ** 
- **Género:** FEMENINO
- **Edad:** 26 años

<div align="center">
      <img src= "assets/img/Entrevista Vanessa Segmento 1.png" alt="Entrevista Vanesssa Segmento 1" >
</div>

- **Inicio:** 0:00
- **Duración:** 4:05 min
- **URL:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231c197_upc_edu_pe/IQBAPbPzZ9LaRLTMuplI1HgtAb3jY5Yyp_9oBWWvl_uLqoI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Nlzd3P](https://youtu.be/9hNV2Dpi0Bg)
- **Resumen:** Vanessa entiende la aplicación sin dificultad y siente que todo está ordenado y fácil de navegar. A lo largo de la demostración comenta que los procesos ingresar, ver el dashboard, registrar rutas, crear sensores y dispositivos le resultan claros y nada confusos. Le parece especialmente útil que la app permita vincular sensores y mostrar alertas, porque lo ve como algo realmente práctico para cuidar mejor las rutas. En general, transmite una impresión positiva: considera que la herramienta funciona bien, es intuitiva y podría ser utilizada sin problemas por cualquier transportista. 



**User Persona del Segmento Objetivo 2: Representantes de Consorcios**

- **Nombres y apellidos:** **FRANCO ALCOCER** 
- **Género:** Masculino
- **Edad:** 25 años

<div align="center">
      <img src= "assets/img/Entrevista Franco Segmento 2.png" alt="Entrevista Franco Segmento 2">
</div>

- **Inicio:** 0:00
- **Duración:** 10:44 min
- **URL:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a352_upc_edu_pe/IQA3t8o3QYH8Q5MS_7G5JtQbAZmaOU4UJSALY0YLktrarOo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=MEaIVx](https://youtu.be/hXUC10LIUPg) 
- **Resumen:** Franco transmite que la aplicación le resulta clara, ordenada y muy fácil de usar desde el inicio. Percibe que todo el flujo, desde la landing page hasta alertas es intuitivo, sin pasos confusos. La información está bien presentada, es relevante y le permite entender rápidamente cómo funciona cada sección. También valora que los formularios sean breves y que la navegación sea directa. En general, su impresión es positiva, siente que la app está bien estructurada, que cada parte cumple su propósito y que todas las funciones aportan valor a la experiencia del usuario. 


---
- **Nombres y apellidos:** **CARO CASTILO** 
- **Género:** Femenino
- **Edad:** 25 años

<div align="center">
      <img src= "assets/img/Entrevista Caro Segmento 2.png" alt="Entrevista Vanesssa Segmento 2" >
</div>

- **Inicio:** 0:00
- **Duración:** 6:25 min
- **URL:** h[ttps://upcedupe-my.sharepoint.com/:v:/g/personal/u202323243_upc_edu_pe/IQDvG7qcbLA4SpbyXvgeLP6zAZK4JCsJsvKpmLwuEPqTFp4?e=TL1NWp&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://youtu.be/eNBxgPOn_I4) 
- **Resumen:** Caro percibe que toda la aplicación es clara, directa y fácil de usar. Desde la landing page siente que la información está bien explicada y no encuentra ningún obstáculo para entender las funciones gratuitas ni para navegar. El formulario de registro le parece rápido y lógico, con los datos justos y necesarios. Al llegar al dashboard, entiende de inmediato cómo moverse entre secciones y considera que agregar una ruta es un proceso muy intuitivo, ya que todo está ordenado y bien identificado. También interpreta el módulo de administrador como una herramienta útil para organizar sus seguiminentos y anotar fechas, complicaciones y prioridades. En resumen, su impresión global es positiva: siente que la plataforma es sencilla, funcional y pensada para que cualquier usuario la pueda utilizar sin complicaciones.   


---


## 8.4. Experiment Aftermath & Analysis

### 8.4.1. Analysis and Interpretation of Results

El análisis sigue las tarjetas de la sección 8.1.5 y las medidas, condiciones y reglas de decisión de la sección 8.2. El repositorio documenta entrevistas de exploración, pruebas funcionales, evidencias de implementación y despliegue, y entrevistas de validación del producto. Los registros disponibles carecen de observaciones atribuibles a los cuatro protocolos experimentales. Los tamaños de muestra y los umbrales que se indican a continuación corresponden al diseño de cada estudio. Con la evidencia actual se desconoce la muestra efectiva y no se puede determinar si se alcanzaron los umbrales.

**EX-01 · EQ-01 · Línea base de respuesta ante incidentes**

Los representantes de empresas indicaron que dependen de llamadas telefónicas, que existen demoras y que en algunos casos se enteran después de ocurrido el incidente. Estos testimonios permiten identificar canales de comunicación y posibles puntos de demora. En los registros faltan las horas del incidente, del aviso y de la primera acción de la empresa para cada caso. Tampoco se consignan de forma sistemática el rol ni el turno de quien respondió. Las entrevistas de validación del producto tampoco aportan cronologías de incidentes. Los registros de ambas etapas figuran en las secciones 2.2.2 y 8.3.4.2.

El diseño prevé entrevistar a cinco empresas de Lima y Callao con al menos tres unidades en operación y reconstruir dos incidentes por empresa ocurridos en los tres meses previos. Para cada incidente, el primer intervalo se obtiene restando la hora del hecho a la hora del aviso. El segundo se calcula restando la hora del aviso a la hora de la primera acción. La suma de ambos constituye la línea base de BM-01, que mide el tiempo desde el hecho hasta la primera acción. El segundo intervalo sirve como referencia del proceso para PM-06, cuya medición con Avisum se inicia cuando la alerta aparece en el panel. Con los registros disponibles quedan pendientes el cálculo de ambos intervalos, las frecuencias por canal y rol, y la comprobación de que dos entrevistas consecutivas no revelaron pasos ni motivos nuevos. EX-01 es exploratorio y carece de hipótesis y de umbral de desempeño. Para evaluar la meta de BM-01, una reducción de al menos 30 %, se necesitan la línea base y registros comparables del tiempo hasta la primera acción con Avisum. Las cronologías anonimizadas deben incluir la fuente y la precisión de cada marca de tiempo.

**EX-02 · BQ-02 · Alerta frente a llamada telefónica · H-01**

La prueba de sistema web ST-07 pasó en el entorno desplegado. Generó una alerta de pánico, mostró la confirmación de envío y dejó constancia de una entrada en el registro de alertas. Se ejecutó con el servidor previamente activado y con pausas explícitas. ST-09 comprobó que el panel de administración cargaba y mostraba una sección de alertas recientes. Esa prueba no verificó la alerta específica de ST-07. Las capturas móviles muestran la interfaz de alerta y el estado de notificación que esta presenta. La sección 8.3 describe el registro de marcas de tiempo, el etiquetado de eventos y la sincronización sin conexión. El capítulo VII documenta el monitoreo de disponibilidad mediante HTTP. Para estimar la latencia y la fiabilidad de entrega en campo faltan los eventos vinculados por intento. Las pruebas ST-07 y ST-09 se documentan en la sección 6.1.4, las capturas móviles en la sección 8.3.3.4 y el monitoreo HTTP en la sección 7.4.2.

| Medida | Criterio de la sección 8.2 | Evidencia necesaria para determinar el resultado |
|---|---|---|
| PM-01, segundos desde la pulsación hasta la aparición de la alerta en el panel, resumidos mediante la mediana y el percentil 95 por condición de red | Mediana ≤ 5 s | Eventos de pulsación y recepción en el panel vinculados por intento. |
| Latencia de la confirmación (ACK), en segundos desde la pulsación hasta que la confirmación aparece en la aplicación del conductor | Mediana ≤ 10 s | Eventos de pulsación y confirmación vinculados. Se requiere identificar por separado los intentos sin confirmación. |
| PM-02, alertas recibidas sin intervención manual divididas entre el total de intentos de envío, × 100 | ≥ 95 % | Número de intentos y resultado de cada uno por condición de red, incluidos los fallos y las recuperaciones automáticas. |
| Control telefónico, segundos desde la marcación hasta que contestan en los mismos recorridos | Comparación con los tiempos de recepción en panel y de confirmación para evaluar si la alerta es más rápida que la llamada, según H-01 | Tiempos de las llamadas, registro de las no contestadas y duración de la ventana de observación. |
| Decisión global sobre H-01 | Cumplimiento de los tres umbrales de la alerta en al menos dos de las tres condiciones de red | Observaciones suficientes de los intentos con la aplicación y de las llamadas de control. |

*Tabla 27. Umbrales de decisión y observaciones pendientes de EX-02.*

El protocolo prevé 90 alertas, 30 por condición de red: 4G estable, 4G débil y pérdida de datos seguida de recuperación. También prevé 10 llamadas de comparación en dos recorridos urbanos, con sesiones diurnas y nocturnas y con el servidor activo o en arranque en frío. Los registros disponibles son insuficientes para calcular las métricas, evaluar los umbrales, aplicar las pruebas de Wilcoxon y Mann–Whitney o estimar los intervalos de Clopper–Pearson previstos en la sección 8.2.7. H-01 queda pendiente de evaluación. Para evaluarla se requieren los eventos etiquetados y las mediciones cronometradas de ambas condiciones, incluidos los intentos fallidos. Conviene registrar por separado la recepción en el panel, la confirmación al conductor y la primera acción de la empresa. Esta última es necesaria para medir el tiempo de respuesta ante incidentes.

**EX-03 · BQ-01 · Activación discreta de la alerta · H-02**

Una conductora entrevistada durante la exploración señaló que una alerta silenciosa era prioritaria porque una acción visible podría incrementar el riesgo. La captura móvil muestra una pantalla de confirmación roja y visualmente destacada. Su detección por un observador en condiciones de poca luz sigue pendiente de medición. Los resúmenes de validación recogen impresiones favorables sobre la facilidad de uso, sin observaciones cronometradas de la activación discreta. El testimonio se recoge en la sección 2.2.2, la captura móvil figura en la sección 8.3.3.4 y los resúmenes de validación aparecen en la sección 8.3.4.2.

| Medida | Criterios de las secciones 8.1.5 y 8.2 | Evidencia necesaria para determinar el resultado |
|---|---|---|
| PM-04, tiempo de activación, número de toques y errores | ≤ 3 s y ≤ 2 toques por intento satisfactorio. La tabla 11 exige que al menos 4 de 5 conductores cumplan el criterio en los tres intentos. | Tiempos, toques y errores registrados por conductor e intento. |
| Tiempo con la vista en la pantalla y percepción de discreción | La tarjeta establece un máximo de 1 s de mirada. La percepción de discreción se puntúa de 1 a 5, sin umbral de decisión especificado. | Tiempos de mirada y puntuaciones recogidas después de cada intento. |
| Detección por el observador durante la activación y el gesto cotidiano de control | La tabla 11 exige que el observador no detecte ninguna activación en el último intento con poca luz. La sección 8.2.4 pide comparar la detección con la del gesto de control. | Observaciones de ambos gestos, con su orden, condición de iluminación y resultado de detección. |

*Tabla 28. Umbrales de decisión y observaciones pendientes de EX-03.*

El diseño contempla cinco conductores, cada uno con tres intentos de alerta y tres del gesto de control en un vehículo detenido y apagado. Faltan las fichas del observador que permitirían calcular el éxito por conductor, comparar la detección de ambos gestos y comprobar los criterios de decisión. La cuenta regresiva para cancelar la alerta visible en la captura corresponde a la interfaz y no mide el tiempo de activación. H-02 queda pendiente de evaluación. Para responder BQ-01 en su totalidad también se necesita registrar la posición de las manos, pues el protocolo actual no incluye esa variable y la pregunta exige considerar si el conductor mantiene las manos en el volante. Los resultados de esta prueba solo serían aplicables a las condiciones controladas y con el vehículo detenido.

**EX-04 · EQ-04 · Cuándo no usaría el botón**

Las entrevistas de exploración sugieren que conviene indagar si el agresor podría advertir la activación y cuánto confía el conductor en recibir una respuesta oportuna. Los resúmenes de validación recogen reacciones generalmente favorables tras la demostración del producto. No detallan las decisiones de no uso por escenario. Los mismos cuatro enlaces de video figuran en la sección 6.3.2. Las inconsistencias en los nombres y en las etiquetas de segmento dificultan atribuir los testimonios. Para este análisis quedaron pendientes la revisión independiente de las grabaciones y la corroboración de esas atribuciones. El análisis de las entrevistas de exploración figura en la sección 2.2.3. Los registros de validación figuran en las secciones 6.3.2 y 8.3.4.2.

El estudio exploratorio prevé entrevistar de forma confidencial a seis conductores de distintas rutas y turnos, entre ellos al menos una conductora, antes de mostrar o describir el botón de alerta. Los escenarios hipotéticos incluyen cobro de cupo, asalto, acoso a una pasajera y un desperfecto mecánico. Los conductores que también participen en EX-03 deben completar primero la entrevista y participar en días distintos. Los registros disponibles carecen de notas y de codificación por participante y escenario. Por ello se desconocen la muestra efectiva, los motivos de no uso, su frecuencia, los cambios de diseño o de protocolo sugeridos y si se alcanzó la saturación temática. Este estudio carece de hipótesis y de umbral numérico de éxito. Se necesitan respuestas anonimizadas por escenario para identificar cuándo los conductores evitarían usar el botón y qué cambios considerarían suficientes para usarlo.

**Interpretación general.** La prueba funcional aporta evidencia sobre el envío y el registro de una alerta en la aplicación web desplegada. Las entrevistas de exploración explican por qué es necesario investigar los tiempos de respuesta y la discreción del botón. Sigue pendiente establecer si la alerta supera a la llamada en rapidez y fiabilidad, si se puede activar sin ser detectada, por qué se evitaría su uso en cada escenario y si Avisum reduce el tiempo de respuesta ante incidentes. H-01 y H-02 carecen de observaciones suficientes para una decisión estadística; lo mismo aplica a H-03 a H-07, cuyas tarjetas (EX-05 a EX-10) ya están diseñadas pero tampoco se han ejecutado en campo. Las acciones previstas en la tabla 17 se evaluarán cuando se pueda contrastar cada resultado con su umbral. La prioridad inmediata es recuperar los registros de cada caso e intento de los diez protocolos ya definidos.

**Main Decision (resumen por hipótesis).** La siguiente tabla reúne, en una sola fila por hipótesis, el estado de decisión que resulta de todo lo discutido arriba. Ninguna hipótesis llega a "Rechazada" ni a "No rechazada" porque, como se explicó, falta el registro de campo; se usa "Pendiente" para distinguir eso de un resultado negativo.

| Hipótesis | Pregunta | Experimento | Resultado obtenido con la evidencia actual | Main Decision |
|---|---|---|---|---|
| H-01 | BQ-02 | EX-02 | ST-07/ST-09 confirman que el envío y el registro de una alerta funcionan en el entorno desplegado; no hay eventos de latencia ni de entrega por condición de red. | **Pendiente.** No se puede rechazar ni dejar de rechazar H0; faltan las 90 alertas y las 10 llamadas de control. |
| H-02 | BQ-01 | EX-03 | Solo hay una captura de la pantalla de confirmación y testimonios cualitativos sobre la necesidad de discreción. | **Pendiente.** Faltan las fichas de observador con tiempo, toques y detección por conductor. |
| H-03 | BQ-03 | EX-05 | Capturas del panel y comentarios favorables de las entrevistas de validación; sin cronometraje de campo. | **Pendiente.** Tarjeta ya diseñada (EX-05); falta ejecutarla con operadores reales. |
| H-04 | BQ-04 | EX-08 | El costo aparece como barrera mencionada en las entrevistas iniciales (2.2.2). | **Pendiente.** Tarjeta ya diseñada (EX-08); falta ejecutar la demo con las 5 empresas y registrar su respuesta directa. |
| H-05 | BQ-05 | EX-10 | El flujo de verificación está implementado y documentado (8.3). | **Pendiente.** Tarjeta ya diseñada (EX-10); falta cronometrar el tiempo real de verificación por conductor. |
| H-06 | BQ-06 | EX-07 | El sensor y el registro de conteo están implementados. | **Pendiente.** Tarjeta ya diseñada (EX-07); falta el conteo manual de referencia emparejado con el del sensor. |
| H-07 | BQ-07 | EX-09 | Las pantallas de seguimiento existen; hay comentarios generales en las validaciones. | **Pendiente.** Tarjeta ya diseñada (EX-09); falta la puntuación Likert por conductor tras conocer la función. |
| EQ-02 | — (exploratoria) | EX-06 | Sin datos de campo sobre dispositivos o cobertura real. | **Sin cerrar.** Tarjeta ya diseñada (EX-06); falta la encuesta y la medición de señal. |
| EQ-01 | — (exploratoria) | EX-01 | Testimonios de empresas sobre demoras y dependencia de la llamada telefónica. | **Sin cerrar.** Faltan las cronologías con hora del hecho, aviso y primera acción para fijar la línea base de BM-01. |
| EQ-04 | — (exploratoria) | EX-04 | Impresiones favorables del producto en las validaciones, sin detalle por escenario. | **Sin cerrar.** Faltan las entrevistas codificadas por escenario y la comprobación de saturación temática. |
| EQ-03 | — (exploratoria) | Diferido | Ninguna; es la única pregunta del backlog sin tarjeta de experimento (Tabla 9, puesto 11). | **No evaluada.** Pendiente de diseño cuando llegue a la cabeza del backlog. |

_Tabla 27.1. Main Decision consolidada por hipótesis - Elaboración propia._

**Threats to Validity (amenazas a la validez).**

- **Validez interna.** En EX-03 el propio observador juzga si detectó o no la activación, lo que introduce un sesgo de evaluador; no se definió un segundo observador ciego para contrastar el juicio. En EX-01 y EX-04 el mismo entrevistador aplica el guion a todas las empresas/conductores, lo que puede introducir un estilo de pregunta consistente pero también un sesgo de un solo investigador.
- **Validez externa.** EX-03 se ejecuta con el vehículo detenido y apagado; el resultado no necesariamente se sostiene con el vehículo en movimiento, que es la condición real de riesgo. La muestra completa del capítulo (5 conductores, 5 empresas) proviene solo de Lima y Callao (Tabla 2, #2), por lo que no representa a conductores o empresas de otras regiones del país. En EX-02, un "conductor simulado" pulsando el botón en un escenario controlado no reproduce el estado de estrés de una emergencia real, lo que puede optimizar artificialmente el tiempo de activación y de reacción.
- **Validez de constructo.** La "percepción de discreción" (EX-03) y "qué tan probable sería usar la app" (8.3.4.1) se miden con una escala Likert autoreportada, que puede no corresponder al comportamiento real bajo amenaza. La prueba funcional ST-07/ST-09 valida que el sistema registra una alerta, pero no es un constructo equivalente a "la alerta es más rápida y confiable que una llamada" (H-01), que exige latencia y tasa de entrega, no solo funcionamiento.
- **Validez de conclusión.** Con cero observaciones de campo recogidas para EX-02 y EX-03, cualquier prueba estadística (Wilcoxon, Mann-Whitney, Clopper-Pearson, sección 8.2.7) no tiene datos sobre los cuales aplicarse; el tamaño de muestra planeado para EX-03 (5 conductores) es, además, pequeño para generalizar incluso si se recolectara, como ya advierte la Tabla 15 ("los intentos de un mismo conductor no son independientes"). La misma limitación de muestra pequeña se repite en EX-05, EX-08 y EX-09 (5 operadores, empresas o conductores cada uno): son suficientes para una decisión formativa de "seguir / ajustar / descartar", pero no para una generalización estadística estricta.

### 8.4.2. Re-scored and Re-prioritized Question Backlog

Esta revisión incluye las 11 preguntas del backlog original (tabla 9 de la sección 8.1.4) y conserva la formulación completa de la sección 8.1.3. Los cuatro criterios conservan su escala de 1 a 5. C es la confianza en la respuesta (1 indica la menor confianza), R es el riesgo de que la creencia sea falsa, I es el impacto de la respuesta en el producto o el negocio e In es el interés del equipo. La puntuación se calcula como **(6 − C) + R + I + In**, con un máximo de 20. En caso de empate tiene prioridad la pregunta con mayor riesgo.

Las observaciones cualitativas iniciales siguen respaldando las valoraciones de riesgo e impacto. Las pruebas funcionales y los resúmenes de validación no resuelven las preguntas de los protocolos experimentales. Por ello, los criterios, las puntuaciones totales y los puestos se conservan provisionalmente. La tabla indica la evidencia necesaria para revisar cada valoración.

| Puesto anterior → revisado | ID | Pregunta original | C / R / I / In anteriores | C / R / I / In revisados | Puntos anteriores → revisados | Justificación y evidencia pendiente |
|---:|---|---|---|---|---:|---|
| 1 → 1 | BQ-02 | ¿Es cierto que la alerta de Avisum llega a la central y es confirmada más rápido que el método actual (llamada telefónica)? | 2 / 5 / 5 / 5 | 2 / 5 / 5 / 5 | 19 → 19 | ST-07 documenta el envío y registro de una alerta. EX-02 requiere eventos de recepción y confirmación vinculados, recuentos de entrega por condición de red y tiempos de llamadas de control. |
| 2 → 2 | EQ-01 | ¿Cómo se entera y cómo reacciona hoy una empresa ante un incidente, y cuánto demora cada paso? | 1 / 4 / 5 / 5 | 1 / 4 / 5 / 5 | 19 → 19 | El capítulo II describe demoras en términos generales. EX-01 requiere cronologías de incidentes elegibles con las horas del hecho, del aviso y de la primera acción. |
| 3 → 3 | BQ-01 | ¿Es cierto que un conductor puede activar la alerta de forma discreta, sin soltar el volante ni que el agresor lo note? | 2 / 5 / 5 / 4 | 2 / 5 / 5 / 4 | 18 → 18 | La solicitud de una alerta silenciosa y la visibilidad de la pantalla mantienen abierta la pregunta sobre discreción. EX-03 requiere intentos cronometrados, observaciones comparables y datos sobre la posición de las manos. |
| 4 → 4 | EQ-04 | ¿En qué situaciones un conductor no usaría el botón de alerta y por qué? | 2 / 5 / 4 / 4 | 2 / 5 / 4 / 4 | 17 → 17 | La exploración señala preocupaciones sobre la visibilidad y la respuesta. EX-04 requiere testimonios por escenario, recogidos antes de mostrar el botón, y la codificación de los motivos de no uso. |
| 5 → 5 | BQ-03 | ¿Es cierto que una persona de la empresa puede ver, entender y decidir ante una alerta en el panel en un tiempo razonable? | 2 / 4 / 5 / 4 | 2 / 4 / 5 / 4 | 17 → 17 | Las capturas del panel y los comentarios favorables aportan contexto sobre el flujo. Para evaluar H-03 se deben cronometrar las decisiones de los operadores y registrar la duración de la capacitación previa. |
| 6 → 6 | EQ-02 | ¿Qué dispositivos y cobertura de datos tienen los conductores en sus rutas? | 2 / 4 / 4 / 3 | 2 / 4 / 4 / 3 | 15 → 15 | EX-02 define condiciones de red. Falta caracterizar los dispositivos y la cobertura efectiva de los conductores por ruta y turno. |
| 7 → 7 | BQ-06 | ¿Es cierto que el sensor cuenta pasajeros con una precisión aceptable en condiciones reales de ruta? | 3 / 4 / 3 / 4 | 3 / 4 / 3 / 4 | 14 → 14 | Los registros del sensor y del conteo muestran su funcionamiento. Para evaluar H-06 se necesitan conteos manuales y del sensor emparejados en condiciones reales de ruta. |
| 8 → 8 | BQ-04 | ¿Es cierto que las empresas estarían dispuestas a pagar S/ 99 por unidad al mes? | 2 / 3 / 4 / 3 | 2 / 3 / 4 / 3 | 14 → 14 | Las entrevistas iniciales identifican el costo como barrera. Para evaluar H-04 se requieren respuestas directas de las empresas a la propuesta de S/ 99 después de una demostración. |
| 9 → 9 | BQ-07 | ¿Es cierto que los conductores perciben el seguimiento de ubicación como protección y no como vigilancia? | 3 / 4 / 3 / 3 | 3 / 4 / 3 / 3 | 13 → 13 | Las pantallas de seguimiento y los comentarios generales dejan abierta la percepción de privacidad. Para evaluar H-07 se requiere la puntuación prevista de cada conductor tras conocer la función de seguimiento. |
| 10 → 10 | BQ-05 | ¿Es cierto que la verificación de identidad no retrasa el inicio de la jornada del conductor? | 3 / 3 / 4 / 3 | 3 / 3 / 4 / 3 | 13 → 13 | El flujo de verificación está documentado. Para evaluar H-05 se necesitan registros cronometrados que permitan comparar la demora de inicio con el umbral de 30 s. |
| 11 → 11 | EQ-03 | ¿Quién decide la compra de una solución como Avisum y qué presupuesto maneja? | 3 / 3 / 3 / 3 | 3 / 3 / 3 / 3 | 12 → 12 | Las entrevistas con empresas aportan contexto sobre la adopción. Se requieren entrevistas de compra que identifiquen a quien decide y el presupuesto bajo su control. |

*Tabla 29. Reevaluación y repriorización provisional del backlog de preguntas.*

**Decisiones derivadas de la revisión.** BQ-02 conserva la mayor prioridad por el criterio de desempate por riesgo. Para la ejecución, EX-01 (EQ-01) debe completarse antes de EX-02 (BQ-02), de acuerdo con la sección 8.2.5. EX-01 aporta la línea base de respuesta ante incidentes y las llamadas de EX-02 en los mismos recorridos sirven como comparación directa del desempeño de la alerta. EX-04 (EQ-04) puede iniciarse en paralelo con EX-01. Para los conductores que participen en ambos estudios sobre la alerta, EX-04 debe realizarse antes que EX-03 (BQ-01) y en días distintos, de modo que la entrevista recoja respuestas sin exposición previa al botón. EX-03 debe observar si la pantalla de confirmación facilita la detección y usar esa evidencia para valorar posibles cambios de diseño.

Las 11 preguntas siguen abiertas. Las cuatro que cuentan con tarjeta experimental requieren observaciones obtenidas con sus protocolos. Las siete restantes requieren estudios adicionales según su prioridad, incluidas las hipótesis diferidas H-03 a H-07 y las preguntas exploratorias EQ-02 y EQ-03. Se revisará cada puntuación cuando exista evidencia que responda a la pregunta original y permita justificar qué criterio cambia.

### 8.4.3. Conclusions (Capítulo 8)

Estas conclusiones son específicas de la fase de Experimentación (no reemplazan las conclusiones generales del proyecto, que están en el capítulo de Conclusiones del informe).

- **Las 10 preguntas de mayor prioridad ya tienen tarjeta de experimento (EX-01 a EX-10); solo EQ-03 (puesto 11) sigue sin diseñar.** Ninguna de las 7 hipótesis formales (H-01 a H-07) fue rechazada ni confirmada: todas están diseñadas, pero ninguna se ejecutó todavía en campo.
- **La infraestructura para medir ya existe, pero no se usó en campo.** El plan de tracking (8.2.8), el etiquetado `experiment_session` (8.3) y el endpoint de métricas (US44) están implementados; lo que falta es correr los diez protocolos (EX-01 a EX-10) con participantes reales y capturar esos eventos.
- **La prioridad no cambia.** BQ-02 (H-01) sigue en el primer lugar del backlog (Tabla 29) porque sostiene el Business Outcome principal (reducir el tiempo de respuesta); EX-01 debe completarse primero para dar la línea base que hace comparable ese resultado.
- **El riesgo más alto de validez es EX-03**, por el tamaño de muestra pequeño y por probarse con el vehículo detenido, una condición más favorable que la real.
- **Próximo paso inmediato:** ejecutar primero EX-01, EX-04 y EX-06 (no requieren construir nada), en paralelo; luego EX-02 y EX-03 (ya en campo); y por último EX-05, EX-07, EX-08, EX-09 y EX-10, que dependen de agendar operadores, empresas y conductores. Completar la Tabla 27.1 con resultados reales en la siguiente iteración del informe, y recién entonces diseñar la tarjeta de EQ-03.

## 8.5. Continuous learning

### 8.5.1. Shareback Session Artifacts: Learning Workflow

**Figma (Prototipo):** El prototipo interactivo elaborado en Figma presenta las interfaces y funcionalidades planteadas a partir de las necesidades identificadas y las expectativas de los usuarios. Asimismo, permite visualizar las propuestas de diseño y evidencia el proceso de mejora continua mediante ajustes y modificaciones en los componentes visuales y funcionales realizados durante el desarrollo del proyecto.

Link del figma: https://www.figma.com/design/hkNQv4AQLybXuQ5fOaVccv/Prototipo?node-id=0-1&p=f&t=oN4ReLJToTyjoTeG-0

<img src="assets/img/figmaprototipo.png">


## 8.6. To-Be Software Platform Pre-launch

### 8.6.1. About-the-Product Intro Video

El video About-the-Product presenta Avisum de forma promocional a dos públicos: los visitantes del Landing Page, que quieren entender el modelo de negocio y las características principales del producto, y los usuarios de las aplicaciones (conductores y personal de la central de operaciones), que quieren saber cómo realizar sus tareas con el sistema. El tono es directo, firme y cercano, el mismo que usa el Landing Page: protección táctica, sin intermediarios y sin demoras.

**Ficha del video**

| Campo | Detalle |
|---|---|
| Nombre del archivo | upc-pre-202610-1asi0732-9097-Avisum-about-the-product-sprint-TB2.mp4 |
| Formato | .mp4 |
| Duración | 02:45|
| Público objetivo | Visitantes del Landing Page y usuarios de las aplicaciones |
| Orientación | Promocional |
| URL Microsoft Stream / OneDrive del docente | [Video About-the-Product - Avisum](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a995_upc_edu_pe/IQCRaj2lwpKQQplbANXYg1y0ATFW2YU_67QID8VHoOv8JvM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=G08amk) |


**Pauta de secuencias**

| Tiempo | Sección | Contenido en pantalla | Narración |
|---|---|---|---|
| 00:00 | Pantalla de presentación | Logo de Avisum con animación, lema "Cortamos la amenaza antes de que suba", música de fondo | (sin voz) |
| 00:08 | El problema | Imágenes de transporte urbano de Lima, titulares y cifras sobre extorsión y asaltos a conductores | "Cada día, miles de conductores de transporte público en Lima trabajan expuestos a la extorsión y al asalto, y pidiendo ayuda solo cuando ya es tarde." |
| 00:25 | La solución | Aparece Avisum sobre el mapa de la ciudad | "Avisum es un sistema de seguridad para el transporte urbano que protege al conductor y le da a la empresa el control de su flota en tiempo real." |
| 00:40 | Modelo de negocio | Gráfico simple: empresa de transporte contrata, conductores usan la app, la central monitorea | "Las empresas de transporte contratan Avisum. Sus conductores usan la aplicación en cada turno y la central de operaciones monitorea la flota completa." |
| 01:00 | Característica 1: verificación de identidad | Pantalla de ingreso del conductor con su código | "Cada turno empieza con un código digital único. La unidad solo queda habilitada cuando el conductor se identifica." |
| 01:15 | Característica 2: botón de pánico | Grabación de pantalla: el conductor inicia turno y pulsa el botón de pánico | "Ante un peligro, un solo botón abre un canal directo con la central, con ubicación, ruta y placa de la unidad, sin delatar al conductor." |
| 01:35 | Característica 3: panel y mapa de flota | Panel de administración con alertas activas, mapa con buses y botón de resolver alerta | "La central ve toda la flota en un tablero: dónde está cada unidad, qué alertas hay y cuánto tarda la respuesta." |
| 01:55 | Gestión de conductores | Formulario de alta de conductor y correo de bienvenida recibido | "Registrar a un conductor toma segundos: recibe su código de acceso por correo y está listo para su turno." |
| 02:35 | Cierre | Logo, enlace a la página, llamado a la acción "Solicita una demo" | "Avisum. Cortamos la amenaza antes de que suba. Visítanos y pide tu demostración." |

**Cumplimiento del enunciado**

| Requisito del curso | Cómo se cumple |
|---|---|
| Duración de 1 a 3 minutos | 02:45 |
| Orientación promocional | Narración enfocada en beneficios y llamado a la acción |
| Resume el modelo de negocio | Escena de 00:40 |
| Muestra características y beneficios | Escenas de 01:00 a 01:55 |
| Pantalla inicial, música de fondo, branding | Escena de 00:00 y logo en todo el video |
| Subido a Microsoft Stream y YouTube | URLs en la ficha |
| Incrustado en el Landing Page | Sección Producto del Landing Page |

<img src="assets/img/VideoAboutProduct.png" alt="Video About-the-Product">
