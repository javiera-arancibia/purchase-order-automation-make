# De la orden de compra al cliente activo · Make + Gemini + HubSpot

**Las órdenes de compra en PDF, escaneo, foto o CSV se leen con IA, se revisan línea por línea contra la lista de precios y el CRM, y se convierten en clientes activos. Todo lo inusual espera a una persona, que aprueba o rechaza desde su correo.**

![Make](https://img.shields.io/badge/Make-automation-6D00CC) ![HubSpot](https://img.shields.io/badge/HubSpot-CRM-FF7A59) ![Gemini API](https://img.shields.io/badge/Gemini-API-4285F4) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**▶️ [Mira la demo de 83 segundos](https://youtu.be/P-YLtgsn_rs)** · 📄 [Caso de estudio completo](case-study/CASO_ESTUDIO_ES.md) · [Read in English](README.md)

![Tablero de resultados](images/dashboard_ES.png)

## Resultados

Medidos con 24 órdenes de prueba en español e inglés, enviadas por el sistema en vivo y comparadas con una pauta congelada antes de la corrida. La mayoría trae un problema a propósito.

| | A mano (10 órdenes cronometradas) | Con el sistema |
|---|---|---|
| Tiempo por orden | **Trabajo activo de una persona:** 4 min 39 s con capacitación | **Proceso automático:** 1 min 7 s de mediana, 4 min 23 s la más lenta (21 archivos leídos por la IA al primer envío) |
| Decisión correcta | 4 de 10 | **22 de 24** al primer envío |
| Órdenes con error, aprobadas igual | 3 de las 5 que lo tenían | **0** |
| Perdidas · procesadas dos veces | sin registro | **0 · 0** |
| Costo de IA por orden, tarifa de pago | n/a | **≈ USD 0,012** |

**Sobre las otras 2 órdenes:** el servicio de IA estaba saturado. El sistema no aprobó nada, envió ambas a una persona y avisó al equipo. Al reenviarlas minutos después, las dos tuvieron la decisión correcta.

## Cómo funciona

![Cómo funciona](images/diagram_ES.png)

**La IA lee, las reglas deciden, el CRM confirma y una persona resuelve las excepciones.**

- **IA con límites.** Copia lo impreso en un JSON estricto. El texto de un documento es un dato, nunca una instrucción, y un error de la IA nunca puede aprobar una orden.
- **Reglas auditables.** Catálogo, precio, aritmética, moneda, impuestos, fechas, duplicados y órdenes modificadas. Un nombre de empresa que parece dañado va a una persona. Cada decisión lleva su motivo.
- **Aprobación desde el correo.** Códigos de un solo uso, vencimiento a las 48 horas y una segunda consulta a HubSpot antes de cambiar nada.
- **Cada falla tiene un camino.** Si la IA está saturada, el sistema lo intenta una vez más. Si tarda más de 200 segundos o vuelve a fallar, sigue una persona y el equipo recibe un aviso. Los candados se liberan para poder reenviar una orden válida. Aprobaciones, errores y protecciones superaron 34 de 34 pruebas en vivo.

## Mi rol y decisiones clave

- **Rol**: diseñé y entregué el sistema de punta a punta: requisitos, reglas de negocio, políticas de aprobación y de CRM, plan de pruebas y medición.
- **Restricción**: solo planes gratuitos, cuatro formatos de documento y dos idiomas.
- **Decisión clave**: un modelo de IA más económico acertó 22 de 23 decisiones, pero la que falló habría rechazado una orden real sin revisión humana. Mantuve el modelo más sólido y documenté dónde conviene el económico.

## El sistema en acción

**Parte del escenario principal en Make** (208 módulos): la entrada a la izquierda, los correos de revisión arriba a la derecha y el reintento de la IA abajo.

<img src="images/make_scenario.png" alt="Parte del escenario principal en Make" width="720">

| Una excepción espera a una persona | Una instrucción oculta para la IA, detectada |
|---|---|
| ![Correo de revisión con botones Approve y Reject](images/review_email_approve_reject.png) | ![Correo de revisión por posible manipulación](images/review_email_hidden_instruction.png) |

**HubSpot después de la corrida:** las 6 órdenes aprobadas están en Closed won. Los dos negocios que no calzaban con su orden quedaron sin cambios.

![Negocios en HubSpot](images/hubspot_deals_closed_won.png)

**Correo de bienvenida**, escrito en el idioma del cliente:

<img src="images/welcome_email_ES.png" alt="Correo de bienvenida en español" width="720">

*Haz clic en cualquier captura para verla en tamaño completo.*

## Qué hay en este repositorio

```
├── README.md / README.es.md   Esta página, en inglés y en español
├── LICENSE                    MIT
├── case-study/                Caso de estudio completo (EN + ES): problema, diseño, pruebas y manejo de fallas
├── workflows/                 2 blueprints de Make con marcadores + guía de importación
├── metrics/                   Resultados de la corrida de 24 órdenes
└── images/                    Tablero, diagramas y capturas
```

## Para usarlo

1. Prepara tu planilla de Google, la base de datos de Make y las propiedades de HubSpot con la [guía de importación](workflows/IMPORT_GUIDE.md) (en inglés).
2. Reemplaza los marcadores e importa en Make los dos blueprints de [workflows/](workflows/): primero órdenes y decisiones, después el relay de correo.
3. Elige tus propias conexiones y crea el webhook y el mailhook.
4. Configura ambos escenarios en ejecución inmediata (Make cambia el horario al importar) y envía una orden de prueba.

Los blueprints no contienen llaves, direcciones ni identificadores de cuenta.

---

**Diseñado y construido por Javiera Arancibia** · Automatización y Operaciones con IA · [Perfil de GitHub](https://github.com/javiera-arancibia)

Disponible para roles remotos en AI Operations, Automatización y RevOps.

**También en esta serie:** [Calificación de interesados con IA para un SaaS B2B](https://github.com/javiera-arancibia/ai-lead-qualification-n8n) · n8n + Gemini + HubSpot. Cubre el paso anterior a este: del primer mensaje a la demo agendada.

Stockelo es una empresa demo SaaS B2B que diseñé para construir su operación de punta a punta, con herramientas reales, API reales y una línea base medida.
