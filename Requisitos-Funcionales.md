# Requisitos Funcionales

Los requisitos funcionales describen lo que debe hacer EcoGest 360. Se presentan por versión, con un identificador y una descripción.

## MVP — operación ambiental

| IDENTIFICACIÓN | Requisito funcional | Descripción |
|---|---|---|
| **RF01** | Inicio y cierre de sesión | Permitir inicio y cierre de sesión de usuarios autorizados, sin inscripción pública. |
| **RF02** | Administración institucional | El administrador administra usuarios, roles, espacios y catálogo de la universidad piloto. No se ofrece administración de otras instituciones en esta versión. |
| **RF03** | Permisos y aislamiento | Aplicar mínimo privilegio a toda consulta, modificación, evidencia, QR y exportación. El consultor solo consulta; el operador captura registros y eventos; el gestor valida información. El rol administrador no recibe automáticamente permisos de validación ambiental. |
| **RF04** | Catálogo ambiental | Permitir consultar y mantener materiales ordinarios diferenciando aprovechables, orgánicos aprovechables y no aprovechables. **Peligrosos y especiales no son ordinarios**. Las categorías usadas históricamente conservan su identificación, aunque dejen de ofrecerse. |
| **RF05** | Responsables y validaciones | Resolver responsables y momento de validación de generación, asignaciones, movimientos, entradas, resultados y cierres antes de habilitar sus transiciones. Decisión Regla aprobada: el operador confirma registros, creación de lotes, movimientos, entradas, finalización operativa y cierres ordinarios; el gestor valida exclusivamente resultados de aprovechamiento. Cada confirmación ordinaria afecta el saldo en el mismo acto, sin cola de aprobación ni reserva pendiente. |
| **RF06** | Registro de generación | Registrar fecha, sede/área, material, cantidad en kg, responsable y procedencia `medido`, `estimado` o `simulado`; registrar método de medición o estimación cuando corresponda. |
| **RF07** | Validación de masas | **Aceptar únicamente masas positivas, expresadas con precisión decimal y unidad**; rechazar datos inválidos sin alterar registros previos. |
| **RF08** | Consulta e historial | Listar, filtrar y recuperar detalles e historial. Conservar información al volver a iniciar sesión. No crear valores ambientales para rellenar una pantalla vacía. |
| **RF09** | Correcciones auditadas | Conservar auditoría de correcciones: usuario, fecha, motivo, valor anterior y nuevo. No permitir borrado silencioso de información validada ni modificar su procedencia sin historial. Decisión Regla aprobada: no modificar masas ya consumidas ni lotes cerrados. El gestor puede corregir generación solo mientras no tenga asignaciones a lotes; un operador puede corregir su captura no confirmada. Una asignación o consumo confirmado no se edita. Registrar incidencias pendientes sobre errores históricos, sin cambiar saldos ni evidencias originales. |
| **RF10** | Asignación de lotes | Crear lotes solo desde generación disponible y conservar las relaciones y cantidades asignadas por origen. No asignar la misma masa a varios lotes. Mantener trazable la procedencia; no mezclar medidos, estimados y simulados en un mismo lote o proceso en esta propuesta de MVP. |
| **RF11** | Identificación y QR | Asignar identificador único y QR sin credenciales ni información sensible. La consulta del QR requiere los mismos permisos que cualquier consulta del lote. |
| **RF12** | Movimientos y entregas | Registrar movimientos y entregas con fecha, responsable, cantidad, destino, estado y relación con el lote. Distinguir eventos logísticos de asignaciones que consumen disponibilidad. |
| **RF13** | Cálculo de saldos | **Disponible del registro = generación vigente válida − masa asignada a lotes**. **Disponible del lote = masa asignada − consumos confirmados únicos** hacia procesos o destinos externos. Cada consumo se representa una sola vez, aunque tenga varios eventos logísticos. Una transferencia interna solo cambia custodia; no libera masa ya comprometida. |
| **RF14** | Consumos concurrentes e idempotencia | **No consumir más saldo que el disponible**, incluso ante concurrencia o reintentos. Repetir una misma operación conserva su resultado sin nueva afectación; alterar esa operación ya confirmada no reemplaza silenciosamente el resultado original. |
| **RF15** | Cronología y cierre de lotes | Mostrar cronología y estado del lote. Estados: abierto con saldo, agotado sin saldo y cerrado cuando no quedan operaciones pendientes. Agotado no equivale a aprovechado. No cerrar con saldo disponible ni mover un lote cerrado. El operador confirma cierres; no hay reversiones históricas en el MVP; no existen transiciones implícitas que evadan esas reglas. |
| **RF16** | Entradas a compostaje | Iniciar procesos con entradas orgánicas elegibles y disponibles; cada entrada confirmada consume saldo exactamente una vez y conserva su relación con lotes y generación. |
| **RF17** | Controles del proceso | Registrar inicio, observaciones, controles opcionales con unidad y fecha, y estado. Estados operativos: en proceso y finalizado; verificación del resultado es separada. |
| **RF18** | Salidas independientes | Registrar salidas positivas independientemente de las entradas, fecha y destino declarado. En operación real se exige medición propia; en demo se declara simulación explícita. La salida conserva la procedencia del proceso. Un proceso estimado puede conservar su salida estimada para trazabilidad, pero no puede acreditar aprovechamiento ni regularizarse en este MVP. **No asumir rendimiento, equivalencia 1:1 ni certificación de calidad del compost**. |
| **RF19** | Evidencia y verificación del aprovechamiento | Distinguir resultado pendiente de resultado confirmado con evidencia y responsable de validación. Una entrega no prueba automáticamente aprovechamiento y el compost obtenido no se suma a su entrada como dos aprovechamientos. Decisión Q3 aprobada: sumar una sola vez la masa de entrada identificada por lote cuando el proceso esté finalizado y el gestor valide pesaje independiente de salida, fecha, responsable y comprobante documental o registro verificable del destino. Sin cualquiera de esos elementos permanece pendiente. La salida de compost se informa por separado y nunca incrementa generación ni el numerador de aprovechamiento. Restricción CHK004: confirmar solo procesos medidos con entrada/salida medidas o procesos simulados como demostración. Rechazar confirmación de estimados sin cambiar procedencia, saldos ni historial. Confirmaciones estimadas anteriores, si existieran, se conservan como historial pero no se computan como A bajo esta regla; no se borran ni se reclasifican. |
| **RF20** | Indicadores ambientales | Mostrar generación, distribución por material, saldo disponible, masa en proceso, aprovechamiento verificado y pendientes, con filtros por período de generación, área, material y procedencia, además de fecha de corte de seguimiento. |
| **RF21** | Fórmulas y universo de generación | Generación G = suma de generación válida vigente del universo filtrado; distribución de material = generación del material / G × 100. Tasa de aprovechamiento = A / G × 100, donde A es masa de esos mismos orígenes acreditada hasta el corte bajo la validación de FR-019. Cada entrada del proceso aporta únicamente la parte de su cohorte incluida en los filtros; la fecha de validación debe ser igual o anterior al corte. No mezclar cohortes, sumar movimientos como generación ni usar masa de salida y entrada dos veces. Cuando G sea cero, mostrar «No calculable». Si existen pendientes, etiquetar tasa provisional. |
| **RF22** | Estados de masa y acreditación | Mostrar disponible, en proceso y pendiente de acreditación como conceptos distintos. No llamar «saldo disponible» a G − A ni interpretar masa pendiente como no aprovechable. Para compostaje, A suma entradas validadas según FR-019. Una entrega externa queda pendiente de acreditación: en este MVP no existe un flujo independiente de validación de reciclaje externo. |
| **RF23** | Metodología de indicadores | Mostrar fórmula, numerador, denominador, filtros, corte, procedencia y límites junto a los indicadores. Diferenciar datos ausentes, cero y fallo de consulta. Los gráficos tendrán alternativa textual o tabular; el color no será la única forma de comunicar categorías. |
| **RF24** | Exportación CSV | Exportar CSV del conjunto autorizado y filtrado, con procedencia, unidades, fechas e identificadores de origen. Incluir contexto de filtros y corte que permita reproducir los totales; conservar decimales y caracteres españoles y neutralizar textos que se interpreten como fórmulas al abrir el archivo en una hoja de cálculo. |
| **RF25** | Navegación y accesibilidad | Proporcionar navegación adaptable a móvil y escritorio, uso por teclado, etiquetas de campos y mensajes en español. Conservar datos no sensibles de formularios ante errores recuperables y comunicar carga, vacío, rechazo y resultado de cada operación. |

Fuente oficial: `specs/001-ecogest-mvp/spec.md`.

## V2 — EcoGest 360 Intelligence

| IDENTIFICACIÓN | Requisito funcional | Descripción |
|---|---|---|
| **RF26** | Compatibilidad con el MVP | Conservar acceso, cuatro roles, contratos de operación, saldos, procedencias, auditoría, lotes/QR, compostaje y exportación del MVP, sin pérdida o conversión automática de datos. |
| **RF27** | Navegación integrada | Ofrecer navegación integrada Observatorio, Registros, Trazabilidad, Compostaje, Simulador, Planes de acción, Asistente IA e Institución según permisos; mantener acceso a Incidencias. |
| **RF28** | Contexto analítico visible | Toda pantalla analítica muestra institución, área/material, período, procedencia y fecha de corte; conservar el contexto al navegar y permitir limpiarlo explícitamente. |
| **RF29** | Indicadores del Observatorio | Observatorio presenta G, A de compostaje, pendiente, tasa y distribución; A solo entradas acreditadas del universo consultado, salida de compost independiente. |
| **RF30** | Comparación de períodos | Comparar períodos solo con reglas y límites visibles. Regla aprobada: períodos completos equivalentes sobre datos vigentes, sin reconstrucción histórica y con cobertura explícita. |
| **RF31** | Cálculo de variaciones | Variación absoluta = actual − anterior; porcentual = (actual − anterior)/anterior ×100 solo con anterior positivo; tasas se comparan en puntos porcentuales, no como masa. |
| **RF32** | Clasificación de áreas | Ordenar áreas por masa generada o pendiente seleccionada, en orden descendente, desempate por nombre e identificador; mostrar hasta cinco y permitir ver todas las contribuyentes. |
| **RF33** | Hallazgos fundamentados | Hallazgos deterministas: pendientes >0, generación creciente en períodos comparables y falta de datos de comparación. Cada hallazgo indica regla, cifras, fuentes y acción pertinente; no se califica riesgo ambiental por un umbral arbitrario ni se atribuye causalidad. |
| **RF34** | Pasaporte ambiental | El pasaporte muestra identificador y QR existentes, origen, material, procedencia, masa asignada, saldo y cronología con fechas/responsables disponibles. Dato ausente se declara ausente. |
| **RF35** | Representación de eventos | Distinguir eventos logísticos, consumos, finalización y verificación; la representación de ramas no suma dos veces masas ni inventa fechas, autores o rendimientos por lote. |
| **RF36** | Acceso al pasaporte | Solo un usuario autorizado consulta pasaporte y evidencia; mostrar QR no concede acceso público. |
| **RF37** | Línea base e hipótesis | El simulador usa base identificable, hipótesis explícitas y unidades; separa el escenario de registros operativos. Recalcular o descartar no crea movimientos ni acreditación real. |
| **RF38** | Tipos de simulación | Propuesta de simulación conservadora: una hipótesis por ejecución, reducción de no aprovechables o aumento de acreditación hipotética sobre orgánicos disponibles elegibles. Cada una puede acotarse por área. La variación libre de cualquier masa queda fuera de esta primera V2. |
| **RF39** | Hipótesis de compostaje | Para aumento hipotético: 0≤x≤E, A'=A+x, G'=G y A'≤G'; E es masa orgánica aún disponible de la misma cohorte/procedencia, sin entregas ni entradas ya consumidas. No asumir rendimiento de salida. El saldo elegible es actual; un corte histórico no habilita simulación de disponibilidad pasada. |
| **RF40** | Hipótesis de reducción | Para reducción: 0≤r≤N, G'=G−r y A'=A; N es generación no aprovechable de la base. Rechazar inconsistencias A'>G'. G'=0 permite solo A'=0 y tasa No calculable. Resultado hipotético no es un registro de masa cero. No persistir escenarios en esta propuesta. |
| **RF41** | Simulación y planes | Planes y elegibilidad del simulador se rigen por Q2. Regla aprobada: simulación efímera de una hipótesis y planes persistentes editables solo por gestor, sin escritura ambiental. |
| **RF42** | Información del plan | Cada plan conserva problema, acción, área, responsable, indicador/unidad, período y valor base, meta con dirección, fecha objetivo, estado y evidencia de seguimiento; todos de una institución. |
| **RF43** | Estados de intervención | Estados propuestos: borrador → en curso → en evaluación → cerrado; cancelar requiere motivo. Cerrar exige evaluación explícita (alcanzada/no alcanzada/no evaluable), no exige resultado favorable. Registrar avances no cambia las métricas ambientales. Sin borrado de historial. |
| **RF44** | Evaluación de resultados | Evaluar el mismo indicador, área/material y procedencia en períodos completos de igual duración y separados; conservar valor base al iniciar y mostrar si su fuente fue corregida. Una comparación no prueba causalidad ni certifica éxito ambiental. Los planes simulados se identifican. |
| **RF45** | Auditoría de planes | Toda edición/seguimiento/transición de plan identifica autor, momento y motivo; detectar edición concurrente. Propuesta: solo gestor edita, demás roles consultan; responsable no recibe permisos nuevos. |
| **RF46** | Modos del asistente | Asistente ofrece «Mis datos», «Explicar» y «Proponer acciones», con contexto visible y respuestas en español, separando evidencia determinista, interpretación y sugerencia. |
| **RF47** | Fuentes verificadas del asistente | Cifras y referencias proceden de fuentes internas autorizadas; la interpretación solo puede referirse a esas fuentes. Sin evidencia suficiente debe decirlo, no adivinar. |
| **RF48** | Límites de actuación de IA | Asistente no cambia datos, no ejecuta instrucciones dentro de textos consultados, no certifica cumplimiento ni da instrucciones operativas de manejo peligroso sin protocolos revisados. |
| **RF49** | Funcionamiento sin IA | Ausencia, error o demora del servicio conserva toda función no IA y muestra degradación explícita. No sustituir silenciosamente IA por texto fingido ni reintentar sin límites. |
| **RF50** | Autorización del servicio externo | El uso externo requiere política aprobada de contexto mínimo, retención y presupuesto. Q3 aprobada: contexto agregado mínimo, conversación efímera e IA apagada hasta autorizar presupuesto y credenciales. |
| **RF51** | Estados de interacción | Mostrar carga, vacío, error recuperable, confirmación, falta de evidencia y permiso denegado; conservar entradas seguras ante error y prevenir doble envío de operaciones existentes. |
| **RF52** | Diseño adaptable y accesible | Soportar 360/390/768/1280 px, teclado, foco visible, etiquetas, alternativas tabulares de gráficos y movimiento reducido; ningún significado depende solo del color. |
| **RF53** | Privacidad del contexto | No publicar información privada, secretos o adjuntos en respuestas, exportaciones de contexto o registros técnicos; aplicar permisos de nuevo a cada consulta, incluso tras cambio de sesión. |
| **RF54** | Cohorte demostrativa | Cohorte demostrativa opcional, identificada SIMULADO, en una institución separada: 28 fechas, tres áreas y tres materiales; dos períodos consecutivos de 14 días. Su creación explícita es atómica, repetible sin duplicación ni modificación de datos anteriores. Documentar y probar antes de ejecutar. Nunca sembrar al iniciar la aplicación. |
| **RF55** | Balance y evolución de masas | Visualizar G = A + (G − A), sin sumar salidas de compost ni movimientos; mostrar distribución por material y evolución con huecos honestos. Los KPI permiten consultar la cohorte base conservando filtros, sin afirmar que todos sus registros están acreditados. |
| **RF56** | Explicación de hallazgos | Cada hallazgo comunica observación, magnitud, límite interpretativo, recomendación humana y acceso a la cohorte de evidencia; el área destacada conserva los otros filtros al explorar. |
| **RF57** | Presentación y fechas locales | Fechas explicativas en español de Colombia, controles nativos accesibles, lectura de hallazgos próxima a KPI en móvil y detalles secundarios desplegables. |

Fuente oficial: `specs/002-ecogest-intelligence/spec.md`.

<details>
<summary>Referencias de los documentos SDD</summary>

Los códigos originales permiten localizar cada requisito en la constitución o en las especificaciones.

| Requisito | Referencia |
|---|---|
| RF01 | MVP FR-001. |
| RF02 | MVP FR-002. |
| RF03 | MVP FR-003. |
| RF04 | MVP FR-004. |
| RF05 | MVP FR-005. |
| RF06 | MVP FR-006. |
| RF07 | MVP FR-007. |
| RF08 | MVP FR-008. |
| RF09 | MVP FR-009. |
| RF10 | MVP FR-010. |
| RF11 | MVP FR-011. |
| RF12 | MVP FR-012. |
| RF13 | MVP FR-013. |
| RF14 | MVP FR-014. |
| RF15 | MVP FR-015. |
| RF16 | MVP FR-016. |
| RF17 | MVP FR-017. |
| RF18 | MVP FR-018. |
| RF19 | MVP FR-019. |
| RF20 | MVP FR-020. |
| RF21 | MVP FR-021. |
| RF22 | MVP FR-022. |
| RF23 | MVP FR-023. |
| RF24 | MVP FR-024. |
| RF25 | MVP FR-025. |
| RF26 | V2 FR-001. |
| RF27 | V2 FR-002. |
| RF28 | V2 FR-003. |
| RF29 | V2 FR-004. |
| RF30 | V2 FR-005. |
| RF31 | V2 FR-006. |
| RF32 | V2 FR-007. |
| RF33 | V2 FR-008. |
| RF34 | V2 FR-009. |
| RF35 | V2 FR-010. |
| RF36 | V2 FR-011. |
| RF37 | V2 FR-012. |
| RF38 | V2 FR-013. |
| RF39 | V2 FR-014. |
| RF40 | V2 FR-015. |
| RF41 | V2 FR-016. |
| RF42 | V2 FR-017. |
| RF43 | V2 FR-018. |
| RF44 | V2 FR-019. |
| RF45 | V2 FR-020. |
| RF46 | V2 FR-021. |
| RF47 | V2 FR-022. |
| RF48 | V2 FR-023. |
| RF49 | V2 FR-024. |
| RF50 | V2 FR-025. |
| RF51 | V2 FR-026. |
| RF52 | V2 FR-027. |
| RF53 | V2 FR-028. |
| RF54 | V2 FR-029. |
| RF55 | V2 FR-030. |
| RF56 | V2 FR-031. |
| RF57 | V2 FR-032. |

</details>

[Volver al índice](https://github.com/Danilo2334/ecogest-360/wiki/Home)
