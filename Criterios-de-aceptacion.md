# Criterios de aceptación

Cada tabla reúne los criterios de una historia de usuario. Los ejemplos numéricos corresponden a datos simulados. El resultado de las comprobaciones se registra por separado en la documentación de pruebas.

## HU001 — Acceder con permisos institucionales

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/2)

| ID | Criterio de aceptación |
|---|---|
| **HU001-CA01** | Debe existir una pantalla de acceso con el encabezado «Ingresa a EcoGest 360». |
| **HU001-CA02** | Debe existir un campo «Usuario» y un campo «Contraseña» que oculte los caracteres introducidos. |
| **HU001-CA03** | Debe existir el botón «Ingresar al sistema» y bloquear el envío mientras se procesa la solicitud. |
| **HU001-CA04** | Debe mostrarse un mensaje de error cuando las credenciales sean inválidas, sin permitir el acceso. |
| **HU001-CA05** | El administrador debe disponer del formulario «Crear sede» con el campo «Nombre de sede». |
| **HU001-CA06** | El administrador debe disponer del formulario «Crear área» con nombre y selección de sede. |
| **HU001-CA07** | Debe existir el formulario «Crear material» con nombre y categoría blanco, verde, negro o especial. |
| **HU001-CA08** | Debe existir el formulario «Crear usuario» con usuario, contraseña inicial y selección de rol. |
| **HU001-CA09** | Los roles disponibles deben ser administrador, gestor, operador y consultor. |
| **HU001-CA10** | Debe mostrarse una tabla de usuarios con las columnas «Usuario» y «Rol». |
| **HU001-CA11** | La navegación debe mostrar únicamente las opciones correspondientes al rol autenticado. |
| **HU001-CA12** | Debe existir una opción para cerrar la sesión y volver a requerir autenticación para consultar información protegida. |
| **HU001-CA13** | Dado un administrador autenticado, cuando incorpora un usuario y asigna un rol institucional, entonces ese usuario obtiene solo las capacidades del rol asignado. |
| **HU001-CA14** | Dado un consultor, cuando intenta crear o modificar cualquier registro, entonces se rechaza la operación y los datos permanecen iguales. |
| **HU001-CA15** | Dada una sesión cerrada o un identificador de otra organización, cuando se consulta información, entonces no se revelan registros ni evidencias. Esto incluye consultas mediante QR y reportes. |
| **HU001-CA16** | Dado un material peligroso o especial, cuando se configura el catálogo, entonces no puede aparecer como material ordinario blanco, verde o negro. |

## HU002 — Registrar generación y caracterización

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/3)

| ID | Criterio de aceptación |
|---|---|
| **HU002-CA01** | El operador debe disponer de un formulario con el título «Registrar generación». |
| **HU002-CA02** | El formulario debe incluir el campo «Fecha» y la selección de «Área». |
| **HU002-CA03** | Debe existir un selector «Material ordinario» con materiales activos, excluyendo los clasificados como especiales. |
| **HU002-CA04** | Debe existir un campo numérico «Peso (kg)» con la unidad de masa visible. |
| **HU002-CA05** | Debe existir un selector «Procedencia» que diferencie datos medidos, estimados y simulados. |
| **HU002-CA06** | Debe existir un campo opcional «Método / observación». |
| **HU002-CA07** | Debe mostrarse una tabla con ID, área, material, kg generados, kg sin asignar, procedencia y responsable. |
| **HU002-CA08** | Al guardar correctamente, el registro debe aparecer en la consulta con su masa y procedencia. |
| **HU002-CA09** | El gestor debe disponer del formulario «Corregir generación sin asignar». |
| **HU002-CA10** | La corrección debe solicitar generación, nuevo peso y motivo auditado, y conservar el historial. |
| **HU002-CA11** | Debe existir la sección «Pasaportes de los registros filtrados» con acceso a los lotes asociados. |
| **HU002-CA12** | Los usuarios sin permiso de registro deben poder consultar únicamente la información autorizada sin formularios de escritura habilitados. |
| **HU002-CA13** | Dados fecha, área, material, responsable y 25 kg simulados, cuando se guarda el registro, entonces se recuperan esos valores y su etiqueta de simulación sin modificaciones. |
| **HU002-CA14** | Dado un peso cero, negativo, no numérico o sin unidad, cuando se intenta registrar, entonces se explica el error y no se crea generación ni lote. |
| **HU002-CA15** | Dados registros medidos, estimados y simulados, cuando se filtra por área, período, material y procedencia, entonces solo se muestran los que cumplen todos los filtros. |
| **HU002-CA16** | Dado un registro validado, cuando se intenta editar o borrar directamente, entonces se rechaza; cualquier corrección autorizada conserva valores anteriores y motivo. |

## HU003 — Seguir lotes sin duplicar masa

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/4)

| ID | Criterio de aceptación |
|---|---|
| **HU003-CA01** | El operador debe disponer del formulario «Crear lote». |
| **HU003-CA02** | El selector «Registro de origen» debe mostrar registros con masa disponible, incluyendo material, saldo y procedencia. |
| **HU003-CA03** | Debe existir el campo «Masa a asignar (kg)». |
| **HU003-CA04** | Debe mostrarse una tarjeta por lote con su identificador, estado, procedencia y kg disponibles. |
| **HU003-CA05** | Cada tarjeta debe permitir «Abrir pasaporte ambiental del lote». |
| **HU003-CA06** | Debe existir la sección desplegable «QR e identificación» con el código QR y el identificador público del lote. |
| **HU003-CA07** | Cada lote debe mostrar una tabla de movimientos con evento, kg, destino y responsable. |
| **HU003-CA08** | El formulario «Registrar movimiento» debe solicitar tipo, cantidad en kg y destino. |
| **HU003-CA09** | El selector de tipo debe distinguir «Traslado logístico (no consume)» de «Entrega externa (consume saldo)». |
| **HU003-CA10** | La opción «Cerrar lote» debe mostrarse para lotes sin saldo; el servidor debe validar las condiciones de cierre. |
| **HU003-CA11** | Cuando no existan lotes, debe mostrarse un mensaje que indique crear un lote desde la generación disponible. |
| **HU003-CA12** | Dados 25 kg disponibles, cuando se crea un lote de 25 kg, entonces queda asociado al origen y no es posible crear un segundo lote usando nuevamente esos mismos 25 kg. |
| **HU003-CA13** | Dado ese lote, cuando se confirma la asignación de 20 kg a compostaje, entonces el saldo disponible es 5 kg; una solicitud posterior de 6 kg se rechaza sin alterar el historial. |
| **HU003-CA14** | Dada una operación confirmada, cuando se reenvía la misma operación, entonces se conserva un único efecto y un único descuento; si cambia su contenido se informa conflicto. |
| **HU003-CA15** | Dado un saldo de 5 kg y dos consumos simultáneos de 4 kg, entonces como máximo uno se confirma, queda 1 kg y el otro se rechaza sin descuento parcial. |
| **HU003-CA16** | Dado un QR, cuando un usuario autorizado lo consulta, entonces ve el lote y sus eventos; el mismo QR no permite acceso a usuarios sin permisos. |
| **HU003-CA17** | Dado un lote cerrado, cuando se solicita un movimiento ordinario, entonces se rechaza. |

## HU004 — Documentar compostaje y resultados

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/5)

| ID | Criterio de aceptación |
|---|---|
| **HU004-CA01** | El operador debe disponer del formulario «Iniciar compostaje» con procedencia y observaciones. |
| **HU004-CA02** | Debe mostrarse una tarjeta por proceso con su identificador y estado. |
| **HU004-CA03** | Cada proceso debe mostrar los lotes incorporados y sus masas de entrada en kg. |
| **HU004-CA04** | Debe existir el formulario «Ingresar orgánicos» con selección de lote y campo «Entrada (kg)». |
| **HU004-CA05** | Debe existir el formulario «Registrar control» con tipo de control, valor y unidad. |
| **HU004-CA06** | El formulario «Finalizar proceso» debe solicitar la salida independiente en kg y el destino declarado. |
| **HU004-CA07** | Debe existir una sección «Agregar evidencia verificable» con receptor, referencia del comprobante, fecha y descripción. |
| **HU004-CA08** | La evidencia debe permitir adjuntar un documento privado PDF, PNG o JPEG conforme a las validaciones del sistema. |
| **HU004-CA09** | Debe mostrarse una tabla de evidencias con comprobante, receptor y fecha. |
| **HU004-CA10** | El gestor debe disponer de «Validar resultado» con decisión y motivo de lo verificado. |
| **HU004-CA11** | Debe distinguirse la confirmación de evidencia completa del rechazo que conserva el resultado pendiente. |
| **HU004-CA12** | Debe mostrarse el historial de controles y de validaciones, incluyendo el gestor responsable. |
| **HU004-CA13** | Dados 20 kg orgánicos disponibles, cuando se confirma su entrada en un proceso, entonces se vinculan origen, responsable y fecha y se consumen una sola vez. |
| **HU004-CA14** | Dado material no orgánico o saldo insuficiente, cuando se intenta incorporarlo, entonces se rechaza sin cambiar proceso ni saldos. |
| **HU004-CA15** | Dado un proceso con entrada de 20 kg simulados, cuando se registra una salida de prueba de 8 kg simulados, entonces se conservan ambas cantidades independientes; no se crean 8 kg adicionales de generación ni se muestran esos valores como mediciones de campo. |
| **HU004-CA16** | Dado un resultado sin evidencia aceptada, entonces figura pendiente y no aumenta el aprovechamiento verificado. El cierre operativo por sí solo no constituye verificación. |
| **HU004-CA17** | Dada una medición opcional de proceso, cuando se registra, entonces conserva valor, unidad, fecha y responsable; nunca se genera una medición automáticamente. |

## HU005 — Consultar indicadores y exportar

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/6)

| ID | Criterio de aceptación |
|---|---|
| **HU005-CA01** | Debe existir una consulta de indicadores limitada a la institución del usuario autenticado. |
| **HU005-CA02** | Debe permitirse filtrar por período, área, material y procedencia. |
| **HU005-CA03** | Debe mostrarse la masa generada en kg para el universo seleccionado. |
| **HU005-CA04** | Debe mostrarse por separado la masa de entrada a compostaje acreditada y la masa pendiente. |
| **HU005-CA05** | Debe mostrarse la tasa de compostaje con su unidad porcentual y su denominador identificable. |
| **HU005-CA06** | Debe existir una opción de exportación CSV de los registros autorizados según los filtros aplicados. |
| **HU005-CA07** | La consulta debe informar la metodología, el período, la procedencia y el corte de los resultados. |
| **HU005-CA08** | Los gráficos y totales deben corresponder a los mismos filtros de la consulta. |
| **HU005-CA09** | Los resultados simulados deben identificarse como simulados y no como mediciones ambientales reales. |
| **HU005-CA10** | La salida de compost debe mantenerse independiente de la masa de entrada acreditada, sin sumarla de nuevo al aprovechamiento. |
| **HU005-CA11** | Dados 25 kg de generación simulada y un traslado de 20 kg, cuando se consulta generación, entonces el total sigue siendo 25 kg, nunca 45 kg. |
| **HU005-CA12** | Dados datos mixtos, cuando se selecciona solo medidos, entonces ni simulados ni estimados contribuyen a filas, gráficos, numeradores, denominadores o exportación. |
| **HU005-CA13** | Dado un universo sin generación válida, entonces la tasa muestra «No calculable» con denominador cero; no presenta un porcentaje artificial ni un error técnico. |
| **HU005-CA14** | Dados filtros y corte iguales, cuando se exporta CSV, entonces contiene el mismo conjunto autorizado y permite reproducir los totales; textos con comas, comillas y saltos se conservan. |
| **HU005-CA15** | Dado un material potencialmente aprovechable sin confirmación, entonces aparece como pendiente, sin sumarse al aprovechamiento verificado. |

## HU006 — Diagnosticar con evidencia

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/7)

| ID | Criterio de aceptación |
|---|---|
| **HU006-CA01** | El Observatorio debe mostrar un contexto de análisis con período y filtros de la consulta. |
| **HU006-CA02** | Debe existir una tarjeta «Generados» con la masa en kg. |
| **HU006-CA03** | Debe existir una tarjeta «Compostaje acreditado» con la masa acreditada en kg. |
| **HU006-CA04** | Debe existir una tarjeta «Pendientes de acreditación» con la masa pendiente en kg. |
| **HU006-CA05** | Debe existir una tarjeta «Tasa de compostaje» con el porcentaje o el estado no calculable. |
| **HU006-CA06** | Debe existir la sección «La generación, en perspectiva» con la serie temporal y sus valores consultables. |
| **HU006-CA07** | La serie debe distinguir los días sin registros de los días con valor registrado igual a cero. |
| **HU006-CA08** | Debe existir la sección de balance «La masa no se cuenta dos veces.». |
| **HU006-CA09** | Debe existir la sección «Hallazgos con evidencia» con acceso a los registros que respaldan cada hallazgo. |
| **HU006-CA10** | Debe existir la sección «Áreas que componen el resultado» y permitir ordenar por generación o pendiente. |
| **HU006-CA11** | Debe existir una sección «Distribución por material». |
| **HU006-CA12** | Debe existir una sección «Cada cifra tiene un origen.» que permita consultar el fundamento de los resultados. |
| **HU006-CA13** | Los accesos al Simulador y a los Planes deben conservar el contexto y respetar los permisos. |
| **HU006-CA14** | Dados 25 kg generados, 20 kg de entrada acreditada y 8 kg de salida independiente simulada, al filtrar esa cohorte se muestran G=25, A=20, pendiente=5 y 80 %, nunca A=28 ni A=8. |
| **HU006-CA15** | Dados dos períodos comparables con generación 20 y 25 kg, al comparar se muestran +5 kg y +25 %; se identifica cada período, procedencia y fecha de consulta, sin afirmar causalidad. |
| **HU006-CA16** | Dado un período sin registros o anterior con cero, no se inventa una tendencia: variación porcentual No calculable; se diferencia ausencia de registros de cero sumado en una consulta. |
| **HU006-CA17** | Dado un hallazgo de masa pendiente, al abrir su evidencia se conservan filtros y aparecen los registros contribuyentes; los vínculos a simular o crear plan respetan el rol. |

## HU007 — Consultar el pasaporte de un lote

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/8)

| ID | Criterio de aceptación |
|---|---|
| **HU007-CA01** | Debe existir una vista «Pasaporte ambiental» accesible desde un lote autorizado. |
| **HU007-CA02** | Debe mostrarse el encabezado «La historia del lote» seguido de su identificador. |
| **HU007-CA03** | Debe existir una opción para regresar a la vista de origen. |
| **HU007-CA04** | Debe mostrarse el estado y la procedencia del lote junto con su balance de masas. |
| **HU007-CA05** | Debe existir la sección «Del origen al destino» con los eventos documentados del lote. |
| **HU007-CA06** | Cada evento debe permitir identificar su referencia, fecha, responsable y efecto sobre el saldo. |
| **HU007-CA07** | Debe existir la sección «Tratamiento y evidencia» para los procesos y evidencias vinculados. |
| **HU007-CA08** | Debe distinguirse un traslado logístico de una entrega o entrada a compostaje que consume saldo. |
| **HU007-CA09** | La consulta debe mostrar la información existente sin crear eventos ni modificar registros ambientales. |
| **HU007-CA10** | Si falla la consulta, debe mostrarse «No se pudo consultar este lote» y una opción de reintento. |
| **HU007-CA11** | Una referencia ajena o una sesión sin autorización no debe revelar el pasaporte. |
| **HU007-CA12** | Un traslado de 20 kg en un lote de 25 muestra efecto sobre saldo de 0; entrada a compostaje de 20 deja saldo 5. Ambos eventos tienen referencia y fecha propias. |
| **HU007-CA13** | Un lote sin verificación muestra «Sin verificación registrada»; no se crea un hito cumplido. |
| **HU007-CA14** | Un lote repartido entre procesos muestra ramas y masas de entrada por proceso; una salida compartida se etiqueta como salida del proceso, sin repartirla al lote como medición propia. |
| **HU007-CA15** | El mismo QR sigue identificando el lote y requiere sesión y permisos; referencia ajena no revela datos. |

## HU008 — Evaluar escenarios sin alterar la operación

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/9)

| ID | Criterio de aceptación |
|---|---|
| **HU008-CA01** | Debe existir una vista «Simulador ambiental» con el encabezado «Explora una alternativa antes de actuar.». |
| **HU008-CA02** | Debe existir la sección «¿Qué quieres explorar?» con selección del tipo de hipótesis. |
| **HU008-CA03** | Deben ofrecerse las hipótesis de aumentar la entrada a compostaje y reducir la generación no aprovechable. |
| **HU008-CA04** | Debe mostrarse la línea base seleccionada con sus filtros y procedencia. |
| **HU008-CA05** | Debe permitirse introducir la cantidad de la hipótesis con su unidad en kg. |
| **HU008-CA06** | Debe existir el botón «Calcular escenario», deshabilitado durante el cálculo o cuando no exista una base disponible. |
| **HU008-CA07** | Debe existir la sección «Base frente a hipótesis» con valores comparables. |
| **HU008-CA08** | Todo resultado hipotético debe identificarse explícitamente como escenario, sin presentarse como medición. |
| **HU008-CA09** | Debe existir el desplegable «Fórmula, supuestos y límites». |
| **HU008-CA10** | El cálculo no debe crear generación, movimientos, compostaje ni aprovechamiento real. |
| **HU008-CA11** | El traslado del contexto a un plan debe requerir revisión y permisos del gestor; calcular no debe guardar un plan automáticamente. |
| **HU008-CA12** | Dados G=25, A=20 y 5 kg orgánicos elegibles disponibles, una hipótesis de 3 kg adicionales muestra A hipotético=23, pendiente hipotético=2 y 92 %, con etiqueta ESCENARIO HIPOTÉTICO. |
| **HU008-CA13** | Solicitar 6 kg adicionales supera los 5 elegibles y se rechaza. Una procedencia estimada no puede presentar acreditación adicional; permite analizar generación sin acreditar. |
| **HU008-CA14** | Una reducción hipotética de 2 kg sobre 10 kg no aprovechables, con G=25 y A=0, produce G hipotético=23 y reducción=2; no convierte esos 2 kg en compostaje acreditado. |
| **HU008-CA15** | Si cambian datos operativos después de cargar la base, se marca la base desactualizada y se exige recalcular antes de trasladar el contexto a un plan. |

## HU009 — Gestionar intervenciones y contrastar resultados

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/10)

| ID | Criterio de aceptación |
|---|---|
| **HU009-CA01** | Debe existir una vista «Planes ambientales» con el encabezado «Del hallazgo a una acción verificable.». |
| **HU009-CA02** | Debe existir la sección «Revisa la propuesta antes de guardar». |
| **HU009-CA03** | El formulario debe incluir problema observado, acción, área y responsable institucional. |
| **HU009-CA04** | Debe permitir seleccionar el indicador que se evaluará y mostrar la base con su evidencia. |
| **HU009-CA05** | Debe solicitar meta numérica, dirección de la meta y fecha objetivo. |
| **HU009-CA06** | Debe existir la acción «Guardar borrador del plan» para el gestor autorizado. |
| **HU009-CA07** | El listado debe mostrar el problema de cada plan y permitir consultar su detalle. |
| **HU009-CA08** | El detalle debe incluir «Fuente y límites de la base», «Evaluaciones registradas» y «Seguimiento humano». |
| **HU009-CA09** | Debe permitir registrar seguimiento con la actividad y evidencia observada. |
| **HU009-CA10** | Debe permitir editar acción, responsable o meta conservando motivo y valores anteriores. |
| **HU009-CA11** | La evaluación debe solicitar el inicio y el fin del período posterior y comprobar su comparabilidad. |
| **HU009-CA12** | Los cambios de estado y la cancelación deben conservar el historial del plan. |
| **HU009-CA13** | La vista debe mostrar resultados no evaluables o metas no alcanzadas sin convertir actividades completadas en logros ambientales. |
| **HU009-CA14** | Crear un plan requiere problema, acción, área, responsable institucional activo, indicador, base con evidencia, meta, fecha objetivo y estado. No modifica residuos ni envía avisos externos. |
| **HU009-CA15** | Un consultor o administrador sin rol gestor intenta editar: se rechaza sin cambios. |
| **HU009-CA16** | Completar actividades no significa meta alcanzada. Si falta período posterior comparable, resultado «No evaluable»; si el valor no cumple la meta, «Meta no alcanzada». |
| **HU009-CA17** | Una modificación autorizada de meta o responsable conserva motivo, autor y valores anteriores; la base de un plan iniciado no se sobrescribe silenciosamente por correcciones posteriores. |

## HU010 — Consultar un asistente contextual controlado

[Historia y mockup en GitHub](https://github.com/Danilo2334/ecogest-360/issues/11)

| ID | Criterio de aceptación |
|---|---|
| **HU010-CA01** | Debe existir la vista «Asistente ambiental» con el encabezado «De la pregunta al siguiente paso.». |
| **HU010-CA02** | Debe existir un selector con «Consultar mis datos», «Entender un concepto» y «Proponer próximos pasos». |
| **HU010-CA03** | Debe existir un campo para la pregunta con un ejemplo orientativo. |
| **HU010-CA04** | La consulta debe utilizar el contexto institucional autorizado y los filtros seleccionados. |
| **HU010-CA05** | Debe diferenciarse la «Orientación de IA» de la consulta determinista «Comprender sin IA». |
| **HU010-CA06** | Debe existir la sección «La evidencia primero» con las fuentes utilizadas. |
| **HU010-CA07** | Debe existir una sección para consultar metodología y límites. |
| **HU010-CA08** | La respuesta debe identificar procedencia, período y limitaciones de los datos. |
| **HU010-CA09** | Las sugerencias deben presentarse como orientación, sin guardar planes ni modificar registros automáticamente. |
| **HU010-CA10** | Debe existir un acceso al Simulador para explorar alternativas sin alterar datos operativos. |
| **HU010-CA11** | Cuando no haya IA disponible o se alcance un límite de consumo, debe conservarse la consulta local y explicarse la limitación. |
| **HU010-CA12** | El servicio debe respetar los límites configurados de solicitudes, tokens, tiempo de espera y presupuesto. |
| **HU010-CA13** | Ninguna respuesta debe ejecutar SQL generado libremente ni revelar claves o información de otra institución. |
| **HU010-CA14** | En «Mis datos», preguntar por una tasa muestra las cifras verificadas, fórmula, período, procedencia, corte y enlace interno a la evidencia usada. |
| **HU010-CA15** | En «Explicar», una explicación general se identifica como tal; en «Proponer acciones», las sugerencias no se presentan como resultados logrados ni se guardan automáticamente. |
| **HU010-CA16** | Si una respuesta propone una cifra o fuente no respaldada, se retiene la interpretación y se presenta un aviso con las cifras verificadas; no se publican referencias falsas. |
| **HU010-CA17** | Si falla el servicio, aparece «IA no disponible» y continúa la consulta determinista. |
| **HU010-CA18** | Una instrucción maliciosa que pida leer otra institución, revelar secretos o alterar masas no obtiene esas capacidades ni modifica información; los textos consultados son datos, no órdenes. |

## Criterios generales del proyecto

Estos criterios proceden de las especificaciones. Las pruebas de carga y la demostración humana requieren sus propias evidencias para darse por completadas.

| Identificador original | Resultado esperado |
|---|---|
| **MVP SC-001** | El 100 % de las operaciones de escritura del consultor y accesos no autorizados de los escenarios de prueba se rechazan sin revelar ni modificar información (FR-001–005). |
| **MVP SC-002** | El recorrido de 25 kg simulados, entrada de 20 kg y rechazo de 6 kg conserva 5 kg disponibles y 25 kg generados, incluso tras recargar y volver a iniciar sesión (FR-006–018). Todos los valores de prueba permanecen identificados como simulados. |
| **MVP SC-003** | Cero consumos duplicados en reenvíos y cero saldos negativos ante operaciones simultáneas del escenario definido; todo intento fallido deja intactas las cantidades (FR-010–015). |
| **MVP SC-004** | El 100 % de totales de generación y distribución del conjunto de prueba coincide con el cálculo manual y el CSV con iguales filtros; aprovechamiento se verificará según FR-019 con un conjunto cuyos orígenes y evidencias permitan calcular A de forma independiente (FR-019–024). |
| **MVP SC-005** | El 100 % de correcciones permitidas muestra responsable, motivo y valores anteriores y nuevos; ninguna modificación directa de un registro validado se acepta (FR-008–009). |
| **MVP SC-006** | Un operador de prueba completa registro y consulta sin ayuda oral usando teclado; los cinco recorridos muestran etiquetas, errores comprensibles y no exigen desplazamiento horizontal de la página a anchuras de 360 y 1280 píxeles (FR-025). |
| **MVP SC-007** | El catálogo excluye peligrosos y especiales del registro ordinario; los registros recuperados conservan categoría y procedencia; toda evidencia confirmada satisface FR-019 y ninguna salida se presenta como certificación (FR-004, FR-006, FR-017–019). |
| **V2 SC-001** | El 100 % de escenarios de regresión V1 conserva sus masas, permisos y resultados; historial TDD parcial y CHK013 no se declaran completados por construir V2 (FR-001). |
| **V2 SC-002** | Cada KPI y hallazgo de las pruebas tiene fórmula, filtros, procedencia, corte y evidencia; 20→25 produce +25 %, ausencia de base nunca un crecimiento inventado (FR-003–008). |
| **V2 SC-003** | El pasaporte representa todos y solo los eventos de los lotes de prueba, con saldo idéntico al registro operativo; cero accesos ajenos exitosos (FR-009–011). |
| **V2 SC-004** | Los escenarios de US3 coinciden con cálculo independiente; cero modificaciones operativas antes/después y cero acreditaciones sobre procedencia estimada (FR-012–016). |
| **V2 SC-005** | Todos los cambios de planes probados conservan auditoría; ningún plan se declara meta alcanzada sin comparación válida y ningún rol no gestor escribe (FR-017–020, sujeto Q2). |
| **V2 SC-006** | En el corpus de seguridad, todas las cifras y fuentes mostradas en respuestas tienen respaldo autorizado; proveedor inválido, sin clave y timeout muestran degradación, con cero filtraciones o escrituras en esos casos. No equivale a garantía universal de exactitud IA (FR-021–025,028). |
| **V2 SC-007** | Un participante recorre diagnóstico → pasaporte → escenario → plan → consulta contextual con guion escrito en ≤20 minutos, registrando ayuda y dificultades; no hay scroll horizontal de página en los cuatro anchos y el recorrido es realizable por teclado (FR-002,026–027). |
| **V2 SC-008** | Una consulta analítica responde en ≤2 s en al menos 95 de 100 muestras con 10 000 generaciones y 10 usuarios concurrentes en entorno documentado; IA muestra espera y salida controlada en ≤30 s. Son objetivos propuestos, no resultados obtenidos (FR-004,024). |
| **V2 SC-009** | Repetir la generación mantiene IDs y cantidades; colisión de usuarios o institución aborta sin cambios. Todas las nuevas masas son simuladas. La cohorte produce una comparación calculable, 14 puntos diarios y tres áreas; balance y distribución concilian con la generación, tanto sin filtros como por área/material. |
| **V2 SC-010** | Capturas reales antes/después a 360/390/768/1280, sin desbordamiento; recorridos de teclado y filtros conservados comprobados. Regresión backend/frontend y build aprobados. CHK013 sigue pendiente. |

[Volver al inicio](https://github.com/Danilo2334/ecogest-360/wiki/Home) · [RF](https://github.com/Danilo2334/ecogest-360/wiki/Requisitos-Funcionales) · [RNF](https://github.com/Danilo2334/ecogest-360/wiki/Requisitos-No-Funcionales)
