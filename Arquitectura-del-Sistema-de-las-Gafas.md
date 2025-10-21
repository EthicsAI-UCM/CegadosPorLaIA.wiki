El flujo es el siguiente:

- Entrada (Input): Todo comienza con el Módulo de Cámara, que captura el vídeo del entorno en tiempo real.

- Filtro de Privacidad: Antes de procesar nada, el vídeo pasa por un Módulo de Contexto y Privacidad. Este módulo es un "guardián" que también recibe datos de Sensores Adicionales (como GPS o acelerómetros). Su función es cumplir con los requisitos del RGPD. Si detecta que el usuario está en una "zona sensible" (como un baño o vestuario ), puede enviar una orden de Desactivar Cámara  o filtrar el vídeo para que no se procese.

- Procesamiento Local (Edge AI): Si el contexto es seguro, el vídeo "permitido" pasa al Edge AI Chip. Aquí ocurre la "magia" en tres pasos, todo de forma local:


  1. Visión por Computador (CV): Es el primer análisis. Extrae la información básica de la imagen: qué objetos hay, si hay texto, o si hay caras.



  2. Modelo de Lenguaje (LLM): Esta parte recibe los datos de la CV (ej: "objeto=taza", "texto=café") y los convierte en una frase coherente. Es la "generación de lenguaje natural".


  3. Síntesis de Voz (TTS): Toma esa frase de texto y la convierte en audio.

- Salida (Output): El Audio Descriptivo se envía al Altavoz de Hueso para que el usuario lo escuche.

- Bucle de Privacidad (Datos Volátiles): Este es el punto más crítico. El diagrama muestra que, aunque el chip procesa datos (incluyendo datos biométricos como rasgos faciales ), está sujeto a un bucle constante que garantiza:

De esta manera, el sistema cumple con:
- NO almacenamiento (eliminación Inmediata de las imágenes tras el procesamiento)

- NO identificación de personas 




En resumen, es un sistema de circuito cerrado dentro de las propias gafas, donde un filtro de privacidad decide qué se procesa y el chip de IA lo procesa sin guardar ni compartir nada.