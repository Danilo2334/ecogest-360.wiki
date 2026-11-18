# Requisitos No Funcionales

Estos requisitos describen las condiciones de calidad que debe cumplir EcoGest 360. Los resultados de su comprobación se registran en `docs/PRUEBAS.md`.

## Seguridad

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF01** | Autenticación y mínimo privilegio | Toda consulta y operación protegida debe requerir una sesión válida y los permisos del rol. Los escenarios de acceso ajeno y escritura ambiental del consultor deben rechazarse sin revelar ni modificar información. |
| **RNF02** | Protección de secretos | Las credenciales y claves deben configurarse mediante variables de entorno no versionadas; no deben aparecer en el frontend, QR, exportaciones, registros de errores ni respuestas del asistente. |
| **RNF03** | Aislamiento institucional | Todas las consultas, descargas de evidencia y pasaportes deben limitarse a la institución autorizada en el backend. Cero accesos ajenos exitosos en el conjunto de pruebas definido. |
| **RNF04** | Adjuntos y QR seguros | Los archivos deben validarse por tamaño, tipo y permisos. El QR solo identifica el lote y nunca concede acceso por sí mismo. |
| **RNF05** | IA sin capacidad de mutación | El asistente no debe ejecutar SQL libre ni instrucciones procedentes de textos consultados, modificar masas o validar resultados. Las cifras y referencias mostradas deben tener respaldo autorizado en el corpus de pruebas. |

## Integridad y confiabilidad

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF06** | Precisión e integridad de masas | Usar aritmética decimal y kg explícitos. Rechazar masas nulas o negativas y consumos superiores al saldo. Los intentos fallidos deben conservar las cantidades. |
| **RNF07** | Concurrencia e idempotencia | Los consumos deben ser transaccionales y resistentes a reintentos. Con saldo 5 kg y dos consumos simultáneos de 4 kg, como máximo uno debe confirmarse y el saldo final debe ser 1 kg. |
| **RNF08** | Auditabilidad | Las correcciones y cambios de plan deben conservar usuario, momento, motivo y valores anteriores/posteriores; no se permite borrar silenciosamente registros validados. |
| **RNF09** | Consistencia ambiental | Generación, traslados, entradas y salidas son conceptos distintos. Los indicadores deben conciliar con su cohorte y CSV sin doble conteo, manteniendo la procedencia medida, estimada o simulada. |

## Rendimiento

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF10** | Respuesta analítica | Una consulta analítica debe responder en un máximo de 2 segundos en al menos 95 de 100 muestras, con 10 000 generaciones y 10 usuarios concurrentes en un entorno documentado. Este objetivo no se declara alcanzado sin su ensayo específico. |
| **RNF11** | Tiempo de espera de IA | La interfaz debe mostrar el estado de espera y finalizarla de forma controlada en un máximo de 30 segundos. La demora del proveedor no debe bloquear las funciones ambientales ni provocar reintentos automáticos ilimitados. |

## Disponibilidad

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF12** | Operación sin proveedor de IA | Ante ausencia de clave, fallo o demora de IA, la operación principal y la consulta determinista deben continuar; se debe informar la degradación sin fabricar una respuesta externa. |
| **RNF13** | Control del consumo externo | Las consultas externas requieren autorización y límites de presupuesto y retención. Alcanzar un límite debe impedir nuevas llamadas externas conservando la alternativa local. Los importes configurables no se presentan como facturación oficial. |

## Usabilidad y accesibilidad

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF14** | Diseño responsive | Las vistas deben funcionar a 360, 390, 768 y 1280 px sin desplazamiento horizontal de la página; las tablas pueden tener su propia región desplazable accesible. |
| **RNF15** | Operación por teclado | El recorrido debe ser realizable con teclado, foco visible, controles etiquetados y alternativas textuales o tabulares a los gráficos; no depender únicamente del color. |
| **RNF16** | Mensajes y estados claros | Mostrar carga, vacío, error recuperable, confirmación y falta de permisos en español. Conservar entradas cuando sea seguro y no exponer trazas o secretos. |
| **RNF17** | Demostración humana | Una persona debe completar el recorrido por diagnóstico, pasaporte, escenario, plan y consulta contextual con un guion escrito en un máximo de 20 minutos, registrando ayuda y dificultades. CHK013 continúa pendiente hasta disponer del registro humano. |

## Compatibilidad y mantenimiento

| ID | Requisito No Funcional | Descripción |
|---|---|---|
| **RNF18** | Regresión del MVP | El conjunto de regresión debe conservar masas, permisos y resultados de V1. La creación de V2 no completa automáticamente CHK013 ni las cinco tareas TDD históricamente parciales. |
| **RNF19** | Reproducibilidad | El proyecto debe arrancar siguiendo README, con dependencias documentadas, ejemplo de entorno seguro y migraciones reproducibles sobre PostgreSQL. |
| **RNF20** | Modularidad y cambios controlados | Mantener React/TypeScript y Django/DRF con PostgreSQL, separar responsabilidades y validar en servidor. Implementar solo cambios amparados por especificaciones aprobadas. |

<details>
<summary>Referencias de los documentos SDD</summary>

Los códigos originales permiten localizar cada requisito en la constitución o en las especificaciones.

| Requisito | Referencia |
|---|---|
| RNF01 | Constitución apartado 3.7; MVP FR-001 a 003, SC-001. |
| RNF02 | Constitución apartado 2 y apartado 6; V2 FR-028. |
| RNF03 | Constitución apartado 3.7 a 9; V2 FR-011, SC-003. |
| RNF04 | Constitución apartado 3.9; MVP FR-011, FR-019. |
| RNF05 | V2 FR-022 a 023, FR-028, SC-006. |
| RNF06 | Constitución apartado 3.2 y apartado 5; MVP FR-007, FR-013 a 014. |
| RNF07 | MVP US3; SC-003. |
| RNF08 | Constitución apartado 3.8; MVP SC-005; V2 FR-020. |
| RNF09 | Constitución apartado 3.4 a 6,11; MVP SC-004; V2 FR-030. |
| RNF10 | V2 SC-008. |
| RNF11 | V2 FR-024; SC-008. |
| RNF12 | Constitución apartado 2 y apartado 5; V2 FR-024; SC-006. |
| RNF13 | V2 FR-025; docs/DECISIONES.md y docs/PRUEBAS.md. |
| RNF14 | V2 FR-027; SC-007, SC-010. |
| RNF15 | MVP FR-025, SC-006; V2 FR-027. |
| RNF16 | Constitución apartado 5; V2 FR-026, FR-032. |
| RNF17 | V2 SC-007; docs/entrega/REGISTRO_DEMO_HUMANA.md. |
| RNF18 | V2 FR-001, SC-001. |
| RNF19 | Constitución apartado 2, apartado 4 y gobernanza. |
| RNF20 | Constitución apartado 2, apartado 4 y apartado 6. |

</details>

[Volver al índice](https://github.com/Danilo2334/ecogest-360/wiki/Home)
