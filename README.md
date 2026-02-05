
🤖 FinBrief Agent

Este proyecto consiste en la creación de un sistema automatizado capaz de generar un briefing financiero diario utilizando datos de mercado, noticias económicas y modelos de lenguaje open‑source. Todo el flujo está construido en n8n, y el resultado final se envía automáticamente a un bot de Telegram.

El objetivo principal ha sido integrar varias herramientas (APIs, automatización e IA) en un flujo real que funcione de forma estable y autónoma.

🚀 Descripción del proyecto
El sistema obtiene información de índices bursátiles, divisas, criptomonedas y materias primas mediante APIs externas. También recopila noticias económicas y geopolíticas del día. Todos estos datos se limpian y se normalizan para que el modelo de lenguaje pueda procesarlos correctamente.

Una vez preparados, los datos se envían a un modelo open‑source a través de OpenRouter, utilizando un nodo HTTP para garantizar estabilidad y control total sobre la petición. El modelo genera un briefing profesional con Market Mood, volatilidad, TL;DR y secciones temáticas. Finalmente, el briefing se envía automáticamente a Telegram.

🧠 Tecnologías utilizadas
n8n (automatización del flujo)

APIs financieras (TwelveData, NewsAPI)

OpenRouter (modelos open‑source)

Modelo utilizado: gpt‑4o‑mini por su equilibrio entre calidad, velocidad y coste

Telegram Bot API (entrega del briefing)

VS Code + GitHub (control de versiones y documentación)

🔧 Funcionalidades principales
Obtención automática de datos financieros actualizados

Descarga y filtrado de noticias económicas y geopolíticas

Normalización de datos en un único JSON

Generación del briefing mediante un modelo open‑source

Envío automático del informe a Telegram

Ejecución diaria sin intervención manual

🧩 Problemas encontrados y soluciones
Durante el desarrollo surgieron varios problemas que fueron clave para el aprendizaje:

Los modelos open‑source no funcionaban bien con nodos específicos de n8n, así que se optó por usar un nodo HTTP, que resultó ser la opción más estable.

Las APIs devolvían datos con estructuras diferentes, lo que obligó a normalizar y limpiar la información antes de enviarla al modelo.

Telegram devolvía errores al enviar mensajes, lo que se solucionó revisando la salida de cada nodo y asegurando que el formato fuera el correcto.

Intenté añadir gráficas generadas automáticamente, pero Telegram las mostraba en blanco y no conseguí resolverlo del todo. Aun así, el proceso ayudó a entender mejor cómo funcionan las URLs de imágenes y las validaciones del bot.

🎓 Conclusiones y aprendizajes
Este proyecto me ha permitido aprender a integrar APIs, automatización e IA en un flujo real. He entendido la importancia de preparar bien los datos, depurar errores y probar alternativas cuando algo no funciona. También he aprendido a trabajar con modelos open‑source mediante peticiones HTTP y a gestionar la comunicación con Telegram.

El resultado final es un sistema estable, útil y totalmente automatizado, pero lo más valioso ha sido el proceso: comprender cómo se conectan todas las piezas y cómo construir una solución funcional desde cero.

📁 Contenido del repositorio
/workflow.json → Export del flujo completo de n8n

/notebook/ → Documentación del proyecto en formato notebook

README.md → Este archivo

📬 Autor
Rvs  
Bootcamp IA – KeepCoding
2025–2026
