Caso Practico - Almacen Natural
Este comercio vende artículos como las dietéticas, en paquetes y a granel. 

## Módulo 4: Integraciones Avanzadas e Interconexión de Sistemas

### 1. Descripción de la Solución
Workflow automatizado en n8n que procesa correos electrónicos entrantes, normaliza y extrae la información clave mediante modelos LLM con salida estructurada, consulta y actualiza el estado de los clientes en el CRM (con respaldo en Google Sheets para mantener la consistencia del nodo utilizado en módulos anteriores), y orquesta un agente de inteligencia artificial con herramientas específicas para generar respuestas en borrador y notificar novedades por Slack.

---

### 2. Arquitectura del Flujo
1. **Disparador y Lectura:** Ingesta de correos entrantes (`Get many messages` / `Filtro mail entrante`). 
los correos que utilizo son: Clientee1@proton.me y sequito.corredor.4s@icloud.com
2. **Extracción y Normalización:** Extracción estructurada de remitente, motivo y pedidos (`Information Extractor` con Gemini).
3. **Lógica de Bifurcación (Triage):**
   - **Usuario Recurrente (Camino True):** Recupera historial y estado previo desde el CRM/Memoria.
   - **Usuario Nuevo (Camino False):** Registra el nuevo contacto en el CRM y en Google Sheets de respaldo.
4. **Agente Resolutor (Manager AI):** Genera la resolución y respuesta utilizando sus herramientas (`Especialista_Inventario` y `Gestor_Post_Venta`).
5. **Acciones Finales:**
   - Creación del borrador de respuesta en Gmail.
   - Actualización del estado del caso en el CRM/Memoria mediante un asistente estructurado.
   - Notificación de resumen del lote en Slack.

Nota: la versión del n8n que pude descargar en mi compu es más antigua que la que se ve en las clases, esto hace que en algunas situaciones tenga que ajustar los nodos por la falta de las opciones de las configuraciones necesarias. Esto me paso en el primero que inicia el trigger, en lugar de usar "get a message" tuve que cambiarlo por "get many messages". 
El ticher de coder me ayudo con estos ajustes.
---

### 3. Instrucciones para la Prueba y Evaluación

Para validar ambos caminos de ejecución (cliente nuevo y cliente recurrente):

1. **Estado inicial de la base de datos / CRM:**
   - El contacto recurrente ( Clientee1@proton.me) debe figurar previamente registrado con su estado (`Estado del caso`) con información previa. 
   - El contacto nuevo (sequito.corredor.4s@icloud.com) **no debe existir** en la base antes de iniciar la prueba.
2. **Ejecución del Workflow:**
   - Al ejecutar el flujo, el correo del cliente nuevo tomará la rama `False`, creando el registro correspondiente.
   - El correo del cliente habitual tomará la rama `True`, leyendo su contexto anterior y actualizando el seguimiento.
   - Se probo la lectura de dos correos -noreply- en diferentes variantes para validar la entrada al nodo "IF" con output false y se evidencia luego en que no continua camino al nodo "loop Over"
3. **Reinicio de prueba (Reset):**
   - Para volver a correr la prueba desde cero, eliminar el registro creado del cliente nuevo en el CRM y en la hoja de cálculo de respaldo "Memoria_Agente"

---

### 4. Variables de Entorno y Credenciales
El flujo requiere las siguientes conexiones configuradas en n8n:
- **Google Gemini:** API Key configurada en los nodos de modelo de chat. (esto ya esta configurado de módulos anteriores)
- **Gmail / Email:** OAuth2 para lectura y creación de borradores. (esto ya esta configurado de módulos anteriores)
- **CRM / Google Sheets:** Credenciales de lectura y escritura. (esta configuración se hizo a partir de este módulo)
- **Slack:** token de bot para el canal de notificaciones. (esta configuración se hizo a partir de este módulo)
