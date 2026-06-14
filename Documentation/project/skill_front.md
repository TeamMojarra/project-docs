# Skill Frontend - Reservent Quality Review

## 1. Objetivo

Esta skill define un procedimiento de revisión técnica para evaluar la calidad del frontend de Reservent. Su propósito es verificar que la aplicación React/Vite cumpla buenas prácticas de arquitectura de componentes, manejo de estado, hooks, accesibilidad, formularios, consumo de API, diseño visual, validación de flujos y análisis estático.

La skill fue construida para revisar el frontend de manera reproducible y documentable. No se limita a ejecutar ESLint; también valida criterios de mantenibilidad, experiencia de usuario y arquitectura que requieren inspección técnica.

## 2. Alcance

La revisión cubre el repositorio `project-frontend` y los siguientes aspectos:

| Área | Alcance de revisión |
|---|---|
| Arquitectura React | Separación de componentes, utilidades, constantes y cliente API. |
| Hooks | Uso correcto de `useState`, `useEffect` y `useEffectEvent`. |
| Estado | Manejo de sesión, eventos, tickets, reservas, checkout y mensajes. |
| API | Cliente HTTP centralizado, token JWT y manejo de errores. |
| UI/UX | Jerarquía visual, estados vacíos, feedback y flujo de reserva/pago/ticket. |
| Accesibilidad | Labels, roles, alertas, foco, navegación y textos de ayuda. |
| Calidad estática | ESLint para JavaScript, React Hooks y React Refresh. |
| Build | Vite build exitoso. |
| Mantenibilidad | Nombres claros, bajo acoplamiento y componentes con responsabilidad definida. |

## 3. Stack evaluado

| Tecnología | Uso dentro del frontend |
|---|---|
| React | Construcción de componentes y manejo de estado. |
| React DOM | Render de la aplicación en el navegador. |
| Vite | Servidor de desarrollo y build de producción. |
| JavaScript / JSX | Lenguaje del frontend. |
| CSS global | Sistema visual dark/glass propio del proyecto. |
| ESLint | Linter para JavaScript y React. |
| @eslint/js | Reglas base recomendadas de JavaScript. |
| eslint-plugin-react-hooks | Reglas de hooks y dependencias. |
| eslint-plugin-react-refresh | Reglas relacionadas con Fast Refresh. |
| globals | Configuración de entorno browser/es2024. |

## 4. Arquitectura revisada

El frontend está organizado en módulos separados por responsabilidad:

| Ruta | Responsabilidad esperada |
|---|---|
| `src/main.jsx` | Punto de entrada y render principal de React. |
| `src/App.jsx` | Orquestación de vistas, estado principal y flujos de negocio de interfaz. |
| `src/api.js` | Cliente HTTP centralizado, manejo de JWT y lectura de errores. |
| `src/constants.js` | Estados iniciales de formularios. |
| `src/utils/formatters.js` | Formateo de fechas e iniciales. |
| `src/utils/labels.js` | Traducción de estados, tipos y modalidades. |
| `src/components/` | Componentes reutilizables de UI y vistas. |
| `src/styles.css` | Sistema visual, layout, formularios, cards, tickets y responsive. |

La arquitectura esperada puede representarse así:

```text
main.jsx
  -> App.jsx
     -> api.js
     -> constants.js
     -> utils/
     -> components/
        -> AuthPanel
        -> Header
        -> EventsSection
        -> EventCard
        -> CreateEventForm
        -> CheckoutForm
        -> TicketsView
        -> ValidatorForm
        -> Notice
```

## 5. Principios de diseño aplicados

### 5.1 Componentes con responsabilidad clara

Cada componente debe representar una responsabilidad concreta. Por ejemplo, `EventCard` muestra un evento, `CheckoutForm` representa el pago simulado, `ValidatorForm` maneja la validación de tickets y `Notice` comunica estados de carga o error.

### 5.2 Estado controlado y explícito

Los formularios usan estado controlado. Esto permite mantener sincronía entre UI y datos enviados al backend, validar entradas y limpiar formularios después de acciones exitosas.

### 5.3 Flujos de usuario completos

El frontend debe representar flujos reales del producto:

- Registro e inicio de sesión.
- Exploración de eventos.
- Creación y edición de eventos.
- Reserva pendiente.
- Pago simulado.
- Generación de ticket.
- Validación de ticket como check-in.

### 5.4 Accesibilidad básica obligatoria

La interfaz debe usar etiquetas de formulario, roles para mensajes, estados de carga accesibles y navegación comprensible. La accesibilidad no debe depender únicamente del diseño visual.

### 5.5 Calidad visual consistente

El diseño debe usar una jerarquía clara y evitar componentes gigantes o estados vacíos poco informativos. Las cards, formularios, mensajes y tickets deben mantener consistencia visual.

### 5.6 Calidad estática

ESLint debe ejecutarse sin errores ni advertencias relevantes. Las reglas de React Hooks deben respetarse para evitar efectos inconsistentes y bugs difíciles de reproducir.

## 6. MUST Have

Las reglas MUST son obligatorias. Si una regla MUST falla, la skill no puede considerarse aprobada.

| ID | Regla MUST | Criterio de aceptación | Evidencia esperada |
|---|---|---|---|
| F-MUST-01 | El frontend debe compilar correctamente. | `npm run build` termina sin errores. | Captura o salida de build Vite. |
| F-MUST-02 | ESLint debe ejecutarse sin errores. | `npm run lint` finaliza sin problemas. | Captura de ejecución final. |
| F-MUST-03 | Las reglas de React Hooks deben cumplirse. | No hay warnings de `react-hooks/exhaustive-deps`. | ESLint limpio. |
| F-MUST-04 | El cliente API debe estar centralizado. | Las llamadas HTTP usan `src/api.js`. | `apiRequest`, `getToken`, `setToken`, `clearToken`. |
| F-MUST-05 | El token JWT debe manejarse de forma consistente. | Login guarda token, logout lo elimina y requests agregan Authorization. | `api.js`, `App.jsx`. |
| F-MUST-06 | Los formularios deben usar labels asociados. | Inputs tienen label y `htmlFor`/`id`. | `Input.jsx`. |
| F-MUST-07 | Los errores deben ser visibles para el usuario. | `Notice` muestra errores con `role="alert"`. | `Notice.jsx`. |
| F-MUST-08 | El flujo de reserva no debe generar ticket sin pago. | Reserva crea checkout; ticket aparece solo tras pago aprobado. | `CheckoutForm.jsx`, `App.jsx`. |
| F-MUST-09 | La validación de tickets debe mostrar resultado claro. | UI indica aprobado, rechazado o ya usado. | `ValidatorForm.jsx`. |
| F-MUST-10 | Los estados internos del backend deben traducirse a etiquetas de usuario. | No se muestran estados crudos como `sold_out` si existe etiqueta. | `utils/labels.js`. |
| F-MUST-11 | Las acciones destructivas deben pedir confirmación. | Cancelar evento requiere confirmación. | `MyEvents.jsx`. |
| F-MUST-12 | La UI debe funcionar en desktop y móvil. | CSS tiene media queries y layout responsive. | `styles.css`. |

## 7. SHOULD Have

Las reglas SHOULD son recomendadas. No bloquean automáticamente la aprobación, pero su incumplimiento debe justificarse.

| ID | Regla SHOULD | Justificación | Evidencia esperada |
|---|---|---|---|
| F-SHOULD-01 | Los componentes deben ser pequeños y legibles. | Facilita mantenimiento y testing. | Componentes en `src/components/`. |
| F-SHOULD-02 | Las constantes de formularios deben estar centralizadas. | Evita duplicación de estados iniciales. | `src/constants.js`. |
| F-SHOULD-03 | Las etiquetas de negocio deben centralizarse. | Evita mezclar valores técnicos con UI. | `src/utils/labels.js`. |
| F-SHOULD-04 | Las fechas deben formatearse con locale. | Mejora comprensión del usuario. | `formatDate` con `es-CO`. |
| F-SHOULD-05 | Los estados vacíos deben ser accionables. | Ayuda al usuario a entender qué hacer. | Empty states en eventos/tickets/mis eventos. |
| F-SHOULD-06 | Los formularios deben incluir ayuda contextual. | Reduce errores de entrada. | Helper text en `Input.jsx`. |
| F-SHOULD-07 | La portada debe permitir explorar eventos sin login. | Mejora conversión y comprensión del producto. | Catálogo público en `App.jsx`. |
| F-SHOULD-08 | La interfaz debe refrescar datos al volver a la pestaña. | Evita cupos desactualizados entre pestañas. | `window.focus` + refresh en `App.jsx`. |
| F-SHOULD-09 | El CSS debe usar tokens de color y espaciado. | Mantiene consistencia visual. | Variables CSS en `:root`. |
| F-SHOULD-10 | Los mensajes de carga deben ser accesibles. | Usuarios con lector de pantalla reciben feedback. | `role="status"` y `aria-live`. |
| F-SHOULD-11 | Las imágenes de eventos deben reemplazar placeholders genéricos cuando existan. | Mejora presentación visual. | `image_url` en `EventCard.jsx`. |
| F-SHOULD-12 | Los comandos de calidad deben estar en `package.json`. | Permite ejecución repetible. | Script `lint`. |

## 8. Checklist de ejecución de la skill

Esta sección se completa cuando la skill se aplique formalmente sobre el repositorio.

| Paso | Acción | Comando o evidencia | Estado |
|---|---|---|---|
| 1 | Instalar dependencias | `npm install` | Pendiente de evidencia final |
| 2 | Ejecutar linter | `npm run lint` | Pendiente de evidencia final |
| 3 | Ejecutar build | `npm run build` | Pendiente de evidencia final |
| 4 | Revisar hooks | ESLint react-hooks sin warnings | Pendiente de evidencia final |
| 5 | Revisar accesibilidad básica | Labels, alertas, status, navegación | Pendiente de evidencia final |
| 6 | Revisar flujo reserva/pago/ticket | Exploración manual o checklist | Pendiente de evidencia final |
| 7 | Revisar responsive | Desktop y móvil | Pendiente de evidencia final |
| 8 | Documentar hallazgos | Tabla de PASS / FAIL / CORRECTED | Pendiente de evidencia final |

## 9. Plantilla de resultado de ejecución

Cuando se ejecute esta skill, los resultados deben registrarse con esta tabla:

| Regla | Resultado | Evidencia | Observación |
|---|---|---|---|
| F-MUST-01 | PASS / FAIL / CORRECTED | Captura o comando | Comentario breve |
| F-MUST-02 | PASS / FAIL / CORRECTED | Captura o comando | Comentario breve |
| F-MUST-03 | PASS / FAIL / CORRECTED | Captura o comando | Comentario breve |
| F-SHOULD-01 | PASS / FAIL / N/A | Ruta o captura | Comentario breve |

Estados permitidos:

| Estado | Significado |
|---|---|
| PASS | La regla se cumple sin cambios adicionales. |
| CORRECTED | La regla falló inicialmente, se corrigió y ahora cumple. |
| FAIL | La regla no cumple y requiere acción. |
| N/A | La regla no aplica al contexto evaluado. |

## 10. Evidencia esperada

Para considerar ejecutada esta skill, se deben adjuntar o referenciar evidencias como:

- Captura de `npm run lint` sin errores ni advertencias.
- Captura de `npm run build` exitoso.
- Captura de la interfaz en desktop.
- Captura de la interfaz en móvil o viewport reducido.
- Evidencia del flujo `Reservar -> Pago simulado -> Ticket`.
- Evidencia de validación de ticket.
- Resumen de correcciones realizadas.

## 11. Criterio de aprobación

La skill frontend se considera aprobada cuando:

1. Todas las reglas MUST están en estado `PASS` o `CORRECTED`.
2. No hay reglas MUST en estado `FAIL`.
3. Las reglas SHOULD no cumplidas están justificadas.
4. ESLint no reporta errores ni advertencias relevantes.
5. `npm run build` termina exitosamente.
6. El flujo principal de usuario puede ejecutarse sin inconsistencias graves.
7. La UI mantiene una experiencia clara en desktop y móvil.

## 12. Conclusión esperada

Después de ejecutar esta skill, el frontend debe demostrar que cumple buenas prácticas de React, accesibilidad, calidad estática, diseño de componentes y experiencia de usuario. La revisión debe dejar evidencia de que el linter y el build finalizaron correctamente y de que las reglas obligatorias fueron verificadas antes de la revisión final.
