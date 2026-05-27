# Examen Practica Unidad II - PETI

**Alumno:** Enzo Leonel Laqui Luyo 
**Fecha:** 27/05/2026  
**Repositorio GitHub:** https://github.com/Durdenxito/PE_II_EXAMEN_PRACTICO

## Mejoras realizadas

### 1. Panel independiente de solicitudes de cambio

Se incorporo una pantalla especifica para que el lider del grupo o el administrador revise las solicitudes de cambio enviadas por los usuarios del PETI. Esta mejora separa el proceso de aprobacion de la pantalla de edicion de cada fase, evitando que las acciones de revision se mezclen con el formulario de trabajo.

La nueva vista se encuentra en:

```text
http://127.0.0.1:5173/requests
```

En esta pantalla se muestra la cola de solicitudes con su estado, usuario solicitante, grupo, fase editada y campos modificados. Desde el detalle se puede aprobar o rechazar la solicitud. Al aprobar, los cambios propuestos se aplican al plan PETI y se registra una version oficial.

Archivos principales modificados:

```text
src/main/ui/src/pages/ReviewRequestsPage.tsx
src/main/ui/src/pages/ReviewRequestsPage.css
src/main/ui/src/layout/AppShell.tsx
src/main/ui/src/main.tsx
src/main/java/com/strategicti/application/service/PlanPhaseWorkflowService.java
```

### 2. Trazabilidad legible y persistencia de versiones

Se mejoro la trazabilidad de las solicitudes para que el lider o administrador pueda comparar los datos anteriores con los datos propuestos sin leer JSON crudo. Por ejemplo, los objetivos ahora se muestran como objetivo general y objetivos especificos, facilitando la revision antes de aprobar.

Tambien se corrigio la persistencia de solicitudes y versiones en MySQL ampliando los campos de contenido a `LONGTEXT`. Esto permite guardar propuestas completas de fases PETI sin errores por exceso de longitud.

Archivos principales modificados:

```text
src/main/ui/src/pages/ReviewRequestsPage.tsx
src/main/ui/src/pages/ReviewRequestsPage.css
src/main/java/com/strategicti/infrastructure/persistence/entity/PlanChangeRequestJpaEntity.java
src/main/java/com/strategicti/infrastructure/persistence/entity/PlanChangeEntryJpaEntity.java
src/main/java/com/strategicti/infrastructure/persistence/entity/PlanPhaseVersionJpaEntity.java
src/main/java/com/strategicti/infrastructure/persistence/DatabaseTextColumnInitializer.java
```

### Evidencias visuales

![Envio a revision](docs/capturas/01-envio-revision.png)

![Panel de solicitudes](docs/capturas/02-panel-solicitudes.png)

![Comparacion de cambios](docs/capturas/03-comparacion-cambios.png)

![Aprobar y aplicar cambios](docs/capturas/04-aprobar-aplicar.png)

![Version oficial registrada](docs/capturas/05-version-oficial.png)

## Verificacion

Se validaron los cambios con:

```powershell
.\mvnw.cmd test
cd src/main/ui
npm.cmd run build
```

Resultado:

```text
Backend: 34 pruebas ejecutadas correctamente.
Frontend: compilacion de produccion generada correctamente.
```

## Enlace final del repositorio

Repositorio publico del examen: https://github.com/Durdenxito/PE_II_EXAMEN_PRACTICO
