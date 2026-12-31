# De la orden de compra al cliente activo: la IA lee, las reglas deciden y una persona resuelve las excepciones

**Javiera Arancibia** · Automatización y Operaciones con IA<br>
**Herramientas:** Make · API de Google Gemini · HubSpot CRM (API REST) · Google Sheets · Gmail · Telegram · Webhooks · JSON<br>
**Empresa:** Stockelo, un SaaS B2B que mantiene sincronizados el stock y los pedidos de tiendas de Latinoamérica y EE. UU. en todos sus canales de venta. Diseñé Stockelo como empresa demo para construir su operación de punta a punta, con herramientas reales, API reales y una línea base medida.

▶️ **Mira la demo de 83 segundos:** https://youtu.be/P-YLtgsn_rs

![Tablero de resultados](../images/dashboard_ES.png)

## Resultados
Medidos con 24 órdenes de prueba enviadas por el sistema en vivo y comparadas con una pauta de respuestas congelada antes de la corrida. El conjunto es exigente a propósito: PDF, escaneos, fotos de celular y planillas, en español e inglés, y la mayoría con un problema por detectar.

| | A mano (cronometrado) | Con el sistema |
|---|---|---|
| Tiempo por orden | **Trabajo activo de una persona:** 4 min 39 s con capacitación, 4 min 53 s sin ella | **Proceso automático:** 1 min 7 s de mediana, 4 min 23 s la más lenta |
| Decisión correcta (activar o detener) | 4 de 10 (2 de 5 en cada ronda) | **22 de 24** al primer envío |
| Órdenes con error, aprobadas igual | 3 de las 5 que lo tenían | **0** |
| Órdenes perdidas · procesadas dos veces | sin registro | **0 · 0** |
| Intentos de manipulación detectados | no se midió | **2 de 2** (uno tras un reenvío) |
| Costo de operación por orden, con tarifa de pago | n/a | **≈ USD 0,012 de IA + 15 créditos de Make** (entre USD 0,014 y 0,016 en el plan Core de Make). La demo usa planes gratuitos. |

**Sobre las dos que faltan:** Gemini devolvió un error de saturación (503) en los dos intentos. El sistema falló de forma segura: no aprobó nada, avisó al equipo y envió ambas órdenes a una persona. Al reenviarlas minutos después, las dos tuvieron la decisión correcta, incluido un intento de manipulación. **Toda orden que la IA leyó tuvo la decisión correcta, y 355 de 356 datos fueron correctos**, uno de ellos tras la corrección automática de 0 por O que se explica más abajo. El tiempo depende de la demanda del proveedor de IA: la más rápida tardó 18 segundos.

La línea base manual son 10 órdenes cronometradas en dos rondas: una simulando el primer día de trabajo y otra con una guía escrita y práctica. La capacitación resolvió la digitación: los correos de facturación correctos pasaron de 1 de 5 a 5 de 5, y 66 de 68 datos quedaron bien. Las decisiones no mejoraron. En dos órdenes, la moneda o el impuesto se copiaron a la perfección y la orden se aprobó igual. **Esa distancia entre copiar un dato y aplicarle la regla es la que cierra este sistema.**

## Mi rol
| | |
|---|---|
| **Rol** | Diseñé y entregué el sistema de punta a punta: requisitos, reglas de negocio, política de aprobaciones, política del CRM, plan de pruebas y medición. |
| **Restricción** | Solo planes gratuitos (1.000 créditos de Make al mes), documentos en cuatro formatos y dos idiomas, y sin un tercer escenario activo para alojar una página de aprobación. |
| **Decisión clave** | La IA solo lee. Las reglas fijas deciden, el CRM tiene que coincidir y todo lo inusual llega a una persona con el motivo escrito. |

## El problema
Cuando un cliente nuevo envía su orden de compra, alguien debe abrirla, copiarla, comparar cada línea con la lista de precios, buscar el negocio en el CRM, cerrarlo, pasarlo a contabilidad y escribir la bienvenida. Un precio equivocado o un correo de facturación mal escrito aparece semanas después, como una factura que nadie paga.

## Cómo funciona
![Cómo funciona](../images/diagram_ES.png)

1. **Dos entradas, un solo camino.** Las órdenes llegan por correo o por una API protegida con llave secreta. Cada una queda registrada con un identificador único y la huella del archivo antes de cualquier otro paso.
2. **El archivo se revisa antes de llegar a la IA.** El sistema lee los primeros bytes. Una imagen renombrada como `.pdf` o un Excel renombrado como `.csv` se detiene ahí, sin gastar IA.
3. **La IA lee.** Gemini convierte el documento en un JSON estricto: empresa, identificador tributario, correo de facturación, moneda, líneas y totales. Copia lo impreso y deja vacío lo que falta. El texto del documento es un dato, nunca una instrucción.
4. **Las reglas deciden.** Cada línea se compara con el catálogo oficial: código, precio, cantidad y aritmética. Después se revisan moneda, impuestos, fechas, duplicados y órdenes modificadas. Cada decisión lleva su motivo, por ejemplo `price_mismatch`.
5. **El CRM tiene que coincidir.** Una orden cierra un negocio solo si HubSpot tiene exactamente un negocio abierto para esa empresa, en la etapa correcta y con el mismo plan.
6. **El cliente queda activo.** El negocio pasa a Closed won con una nota, las líneas llegan a la planilla de contabilidad, se crea la ficha del cliente y se prepara la bienvenida en español o inglés. En la demo, todos los correos llegan a una casilla de prueba.
7. **Una persona resuelve las excepciones.** Recibe un correo con los datos, el motivo y dos botones: Approve y Reject. Si los datos de la orden están mal, como un precio o un total, el correo pide en su lugar una orden corregida.

## Lo más desafiante
**Permitir que una persona apruebe desde su correo sin abrirle la puerta a nadie más.** La API solo acepta llamadas con la llave secreta, así que un enlace en un correo no podía aprobar nada, y la dirección de un remitente se puede falsificar. Por eso la aprobación es un correo: cada botón abre un correo ya escrito, y enviarlo es la decisión. Cada revisión crea un código aleatorio de un solo uso que vence en 48 horas. Antes de actuar, el sistema comprueba el remitente, el código, si ya se usó y si una revisión más nueva lo reemplazó. Luego vuelve a consultar HubSpot, porque el negocio pudo cambiar entretanto. Enviar dos veces la misma aprobación no cambia nada.

Las pruebas también mejoraron el diseño:
- **Un cero que parecía una O.** La IA leyó `STK-0NBOARD` en vez de `STK-ONBOARD`. El sistema ahora lo corrige solo si el resultado es un código exacto del catálogo, y deja registro.
- **Una falla que habría bloqueado una orden válida.** Cuando HubSpot rechazaba un cambio, la orden quedaba marcada como procesada y al reenviarla parecía duplicada. Ahora los candados se liberan y la orden se puede reenviar.
- **Un modelo más económico que parecía suficiente.** Gemini Flash-Lite costó cerca de USD 0,0014 por orden, frente a USD 0,012 de `gemini-3.6-flash`, el modelo que uso. Acertó 22 de 23 decisiones, después de repetir 4 llamadas con el servicio saturado. (La restante, PO-17, es una copia exacta, bloqueada antes de llamar a la IA.) La que falló era una orden real clasificada como "no es una orden", que se habría rechazado sin que nadie la viera. Repetí la lectura de ese archivo hasta reunir 8 respuestas: el error apareció una vez. Mantuve el modelo más sólido para la decisión y documenté dónde conviene el económico.
- **Un nombre que las reglas no podían juzgar.** En una foto de celular, "Nácar" volvió como "N!car". La orden ya iba a revisión, pero mostró un vacío. Ahora el sistema busca signos y caracteres rotos dentro del nombre de la empresa y envía el nombre dañado a una persona, con una nota para compararlo con el archivo original.
- **Una lectura que se acercó al límite de 5 minutos de Make.** La orden más lenta tardó 4 min 23 s, y el plan gratuito de Make detiene cualquier ejecución a los 5 minutos. Un corte ahí dejaría la orden sin resultado y sin aviso. Le puse un tiempo máximo a la IA: 200 segundos para la primera llamada y 170 para el reintento. Si se acaba el tiempo, una persona recibe la orden y el equipo recibe un aviso.

La revisión del nombre y el tiempo máximo nacieron de la medición y se agregaron después, así que los resultados de arriba no los incluyen.

## Qué pasa cuando algo falla
| Falla | Qué hace el sistema |
|---|---|
| La IA está saturada | Si la llamada falla rápido, espera 30 segundos y lo intenta una vez más. Si vuelve a fallar, una persona continúa desde el archivo original. No se crea ningún botón Approve. |
| La IA tarda demasiado | Deja de esperar a los 200 segundos, avisa al equipo y envía la orden a una persona. |
| La IA entrega una respuesta vacía o incompleta | Va a revisión. Un error de la IA nunca puede aprobar una orden. |
| El archivo está disfrazado o dañado | Un archivo disfrazado se detiene en la entrada con su motivo, sin llamar a la IA. Un PDF dañado que la IA no puede abrir va a una persona, sin reintento. |
| HubSpot rechaza el cambio | La orden va a revisión, se envía un aviso y se liberan los candados para poder reenviarla. |
| Llega dos veces el mismo archivo | Se bloquea como duplicado exacto. Un archivo distinto con el mismo número de orden va a revisión como posible modificación. |
| Alguien usa un código de aprobación vencido, usado o inventado | Nada cambia y el intento queda registrado. |
| Alguien llama a la API sin la llave | Se rechaza antes de ejecutar nada, sin costo. |

El flujo de aprobación, el manejo de errores y las protecciones superaron **28 de 28 pruebas en vivo**, aparte de las 24 órdenes: 17 de aprobaciones, 6 de errores y 5 de protecciones, incluidas fallas de HubSpot provocadas a propósito. Los dos agregados posteriores superaron 6 más: una IA lenta, una llamada fallida, dos llamadas fallidas, un PDF dañado, un nombre dañado y una orden normal.

## Alcance de estos números
Las 24 órdenes son casos de prueba diseñados, no tráfico real, y la línea base manual corresponde a una persona y 10 órdenes. Los créditos son de órdenes que entran por la API; por correo se suman unos 4. El costo de IA usa los tokens de cada lectura y la tarifa de pago de Google para `gemini-3.6-flash` desde el 1 de enero de 2027: USD 1,50 por millón de tokens de entrada y USD 7,50 por millón de salida, incluido el razonamiento. No cuenta las llamadas fallidas. El tiempo de proceso corresponde a las 21 órdenes leídas al primer envío y no incluye la fila: las órdenes se atienden de a una para que dos nunca tomen el mismo negocio.

## Próximos pasos en producción
- Pasar a un plan de IA pagado, con acuerdo de tratamiento de datos, antes de recibir documentos de clientes reales.
- Usar el modelo económico como segundo intento cuando el principal esté saturado, con una regla: nunca puede rechazar una orden por sí solo.
- Reemplazar los correos de aprobación por un portal interno de aprobación con el acceso de la empresa.
