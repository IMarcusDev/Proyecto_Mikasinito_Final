# Acta de cierre de desarrollo

| Campo | Estado |
|---|---|
| Hito | H-06 / TI-19 |
| Candidata | `v1.0.0` |
| Decisión del cliente académico | Pendiente de revisión de la candidata |
| Publicación y despliegue | Pendientes de validación final, autorización e integración |

## Alcance y evidencia

- I0 a I4 incluyen fundaciones DevOps, registro, activación, acceso, billetera, tragamonedas, ruleta, blackjack, juego responsable, administración, estadísticas y auditoría. [Matriz de trazabilidad](../pruebas/matriz_trazabilidad.md)
- La base de I4 aprobó CP-R01 en GitHub con 1.000 de 1.000 apuestas, cero fallos y p95 de 1.800 ms. Las dos ejecuciones anteriores del PR #23 dieron 2,5 s y 3,0 s en el runner compartido. Desde el PR #25, el job bloquea por apuestas incompletas o fallidas e informa el p95 como aviso. [Ejecución de validación](https://github.com/IMarcusDev/Proyecto_Mikasinito_Final/actions/runs/50010100492)
- El flujo de cierre incorpora el ensayo de restauración y la comprobación de la bitácora, los escaneos de seguridad y el humo de entrega. Los resultados del PR de la candidata se incorporan como evidencia antes de autorizar la integración.
- El despliegue de la candidata se solicita manualmente después de publicar el Release. [Guía de despliegue y reversión](../devops/despliegue-reversion.md)

## Indicadores y decisión

| Indicador | Evidencia de referencia |
|---|---|
| KPI-01 y KPI-03 | Conciliación del saldo e historial y bloqueo concurrente por límite en las pruebas API. |
| KPI-02 | Registro de operaciones críticas y verificación de la cadena. |
| KPI-05 | Umbrales de cobertura aplicados en los workflows. |
| KPI-08 | CP-R01 en I4 con p95 de 1.800 ms en GitHub. El p95 se informa en CI y su variación entre runners queda como observación. Resultado de la candidata pendiente. |
| Métricas de entrega del cierre | Despliegue, tiempo desde el commit hasta main, pipelines fallidos y recuperación se completan con las ejecuciones de la candidata. |

Decisión del cliente académico (aceptada, aceptada con observaciones o rechazada) ____________________

Observaciones y fecha ____________________
