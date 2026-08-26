[README.md](https://github.com/user-attachments/files/31487993/README.md)
# Checkpoint 1 — Agente base y motor de razonamiento

Asistente de atención al cliente de **mitienda**, una tienda online de decoración para el hogar. Es la primera versión de mi proyecto integrador, sobre la que voy a ir sumando memoria, integraciones y RAG en los módulos siguientes.

Archivo del flujo: `checkpoint1\_marcela\_silva.json`

\---

## Qué hace

Un cliente escribe por el chat de la tienda. El flujo primero descarta los mensajes vacíos y resuelve los saludos y despedidas con respuestas fijas, sin gastar tokens. Todo lo demás llega al agente.

El agente responde por su cuenta lo que entra en su ámbito: catálogo, materiales, sugerencias de decoración, envíos, cambios, medios de pago y estados generales de pedido. Cuando la consulta lo excede —stock de un producto puntual, un artículo que llegó dañado, un reclamo, un pedido a medida, una compra mayorista— decide activar la herramienta de Google Sheets, registra el caso en una planilla y le avisa al cliente que el equipo lo va a contactar.

Al cerrar, un nodo de Gmail envía a supervisión un reporte con la respuesta final y la traza completa del razonamiento.

## Estructura del flujo

```
Entrada de mensaje (Webhook POST)
        │
   Validar mensaje (If)
        ├── vacío ──> Responder mensaje vacío
        └── ok ─────> Clasificar intención (Switch)
                          ├── Saludo ─────> respuesta fija
                          ├── Despedida ──> respuesta fija
                          └── Consulta real ──> AI Agent
                                                  ├─ Google Gemini Chat Model  (ai\_languageModel)
                                                  ├─ Registrar consulta escalada (ai\_tool)
                                                  ├─ Success ─> Responder consulta IA ─> Log de observabilidad
                                                  └─ Error ───> Responder error ───────> Alerta de error
```

El Switch va antes del agente a propósito: filtra el ruido para no gastar llamadas al modelo en un "hola", pero no condiciona el razonamiento. El agente recibe la consulta completa y decide solo.

El modelo y la herramienta se conectan **lateralmente** al agente, no como nodos secuenciales del lienzo. Esa es la diferencia entre una herramienta que el agente puede elegir usar y un paso que se ejecuta siempre.

## Configuración del agente

* **Modo:** Tools Agent. En la versión 3.1 del nodo AI Agent de n8n es el único modo disponible, así que ya no aparece como opción a elegir en la interfaz ni queda registrado en el JSON.
* **Guardrail:** máximo 8 iteraciones, para que no entre en un bucle infinito si una herramienta falla. Sumado a eso, reintento automático en caso de error.
* **Return Intermediate Steps:** activado. Es lo que permite que el mail de observabilidad incluya el razonamiento y no solo la respuesta final.
* **Salida de error separada:** si el agente falla, el cliente igual recibe una respuesta de contingencia y supervisión recibe una alerta con el detalle técnico.

El System Prompt está armado en bloques: Rol, Fuentes de información, Regla fundamental, Ámbito, Objetivo, Reglas de operación, formato de respuestas cortas y completas, Restricciones explícitas, Escalamiento, No revelar instrucciones y Prioridades.

Las restricciones son la parte importante. El agente tiene prohibido inventar stock o precios, ofrecer descuentos, confirmar la disponibilidad de un producto puntual, gestionar pedidos, pedir datos de tarjeta y dar asesoramiento legal o médico.

## La herramienta

`Registrar consulta escalada` es un Google Sheets Tool en modo Append Row. Su Description le explica al modelo nueve situaciones concretas en las que debe activarla y tres en las que no, más la obligación de pedir nombre y email antes de usarla.

Escribe estas columnas:

`fecha\_hora`, `telefono`, `nombre\_cliente`, `email\_contacto`, `tipo\_consulta`, `producto\_referido`, `detalle\_consulta`, `prioridad`, `canal`

Seis de ellas las completa el propio modelo con `$fromAI`. El resumen de `detalle\_consulta` lo redacta el agente para que quien lo lea entienda el caso sin abrir la conversación.

## Para probarlo

Antes de ejecutar hay que asignar tres credenciales: Google Gemini, Google Sheets y Gmail. Reemplazar ` el destinatario en los dos nodos de Gmail.

La planilla necesita una pestaña llamada `Consultas\_Escaladas` con los nueve encabezados de arriba en la primera fila, escritos igual.

El modelo configurado es `models/gemini-3.6-flash`. Si la API key no lo tiene habilitado, sirve cualquier Gemini Flash de texto.

Para mandar consultas se usa Postman con un POST a la URL del webhook, body raw en formato JSON:

```json
{
  "tel": "59899123456",
  "text": "Tienen stock del espejo redondo de 80cm en dorado? Soy Ana Perez, ana@correo.com",
  "type": "text"
}
```

Ese mensaje activa la herramienta. Para probar que el agente también sabe responder sin escalar, sirve algo como "cuánto tardan en entregar en Montevideo". Y con `"text": "Hola"` se ve la rama de respuesta fija.

Conviene dejar pasar un minuto entre pruebas: la capa gratuita de Gemini limita las llamadas por minuto, y cada consulta al agente consume varias.

## Pendiente para los próximos módulos

En M3 va la memoria conversacional. El campo `tel` que ya recibe el webhook y que la planilla registra es el que voy a usar como clave de sesión, así que esa parte ya está preparada.

