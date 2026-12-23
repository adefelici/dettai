<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 Español

Graba, transcribe y resume reuniones y llamadas **en tu PC con Windows**. El audio y los textos salen del ordenador
solo si tú lo eliges: hacia tu teléfono o en la copia en remoto, siempre cifrados, o solo los textos hacia un asistente de IA.
Las huellas de voz, nunca.

> La aplicación está disponible en **inglés, italiano, francés, alemán y español** (Ajustes → General → Idioma y
> apariencia). La transcripción, la traducción y los resúmenes también manejan varios idiomas.

## Descargar

Desde la página [Releases](https://github.com/adefelici/dettai/releases/latest):

- **DettAI-x.y.z-installazione.exe**: se instala para tu usuario, sin permisos de administrador, y se actualiza sola.
- **DettAI-x.y.z-portabile.zip**: se descomprime y se ejecuta `dettai.exe`. Avisa cuando sale una versión nueva.

Requiere Windows 10 u 11 de 64 bits. En el primer arranque la aplicación descarga sus modelos: unos 700 MB para la
transcripción, los demás cuando hacen falta.

### Verificar el archivo

Cada versión incluye un archivo `SHA256SUMS` con las huellas de sus archivos. En PowerShell:

```powershell
Get-FileHash .\DettAI-x.y.z-installazione.exe -Algorithm SHA256
```

La huella debe coincidir con la que figura en `SHA256SUMS`.

### Aviso de Windows

El instalador no está firmado digitalmente, así que en el primer arranque Windows puede mostrar «Windows protegió tu
PC». Haz clic en **Más información** y después en **Ejecutar de todas formas**.

## Qué hace

- **Graba** el micrófono, el audio del PC (incluso varias salidas a la vez, como auriculares y altavoces) o las
  llamadas, contigo y los demás en canales separados. Eliges las fuentes antes de grabar; durante la grabación el
  micrófono y el audio del PC se silencian y el vídeo se apaga y se vuelve a encender. Puede empezar sola cuando
  comienza una llamada en Teams, Zoom, Webex y otras. La grabación siempre tiene prioridad: las demás tareas van una
  a una, con baja prioridad, y se detienen al instante cuando empieza una llamada.
- **Transcribe** mientras se habla, separa las voces y, si lo activas, reconoce a las personas. Un vocabulario
  escribe nombres y siglas como tú quieras.
- **Resume** con un modelo de IA que funciona en el ordenador: título, resumen, puntos clave, decisiones y tareas
  con quién debe hacerlas. Los números de las decisiones se comprueban en la transcripción; las deducidas sin un
  «hemos decidido» quedan por confirmar con un clic. La IA se puede apagar; en la página de modelos aparece el
  recomendado para tu PC.
- **Hoy y Semana**: las grabaciones del día y tus tareas abiertas para marcar como hechas (las de los demás quedan
  en los resúmenes, para leer), más la síntesis de la semana. Calendario, mapa de lugares, carpetas y filtros por
  etiqueta y persona.
- **Preguntar a DettAI**: preguntas sobre una grabación o sobre todo el archivo, con tablas y gráficos cuando los
  pides, y órdenes con palabras normales (abrir, exportar, revisar, ajustar...).
- **Asistentes de IA** (opcional, desactivado de entrada): un conector permite a Claude, ChatGPT y otros
  asistentes compatibles con MCP leer el texto de las grabaciones (nunca el audio ni las huellas de voz), revisar
  los resúmenes y proponer correcciones, que aceptas o descartas en DettAI. Cada lectura queda registrada.
- **Durante la grabación**, una superposición muestra las últimas frases, con botones para añadir una **nota** o
  hacer una **captura de pantalla** en ese instante exacto y los de las fuentes (micrófono, audio del PC, vídeo,
  diapositivas), con los mismos colores que la app. No se ve cuando compartes la pantalla.
- **Vídeo y diapositivas**, si quieres: el vídeo de la reunión (fijo en la ventana de la llamada, o en la fuente
  que elijas), las diapositivas compartidas guardadas solas, con su texto leído por el OCR de Windows (también se
  puede buscar) y una descripción de la IA a petición.
- **Revisar a pantalla completa**: el vídeo, las diapositivas en una ventanita movible, los subtítulos con quien
  habla, notas, tareas y decisiones en su momento, el resumen al lado.
- **Exporta** a Markdown, texto, subtítulos VTT y acta en Word o PDF, y **en formato DettAI** para pasar una grabación
  completa a un compañero, sin huellas de voz. **Importa** las grabaciones de Teams (MP4 con la transcripción VTT)
  y los archivos DettAI.
- **Borrador de correo** con el resumen: lo relees, lo corriges y lo abres en tu programa de correo. DettAI no envía nada.
- **Con el teléfono** (aplicación para Android, en pruebas): grabas con el teléfono y lo encuentras todo en el PC, que
  distingue quién habla y devuelve resumen, decisiones y tareas. Se conecta escaneando un código, en Ajustes → Teléfono.
- **Copia de seguridad** cada día en la carpeta que elijas y, si quieres, una copia cifrada en tu OneDrive o Google Drive
  (Google Drive aún en pruebas). Se restaura también en un PC nuevo.
- **Filtro de palabrotas** opcional: *** en el texto y en las exportaciones, un pitido al escuchar.
- Traduce, busca en el archivo, recorta y mejora el audio. En italiano, inglés, francés, alemán y español.

## Privacidad

La transcripción, las voces, la IA y la traducción funcionan en el ordenador. Lo único que va por la red es la
descarga de los modelos, la primera vez, y la comprobación de actualizaciones: una petición anónima a GitHub para
saber cuál es la última versión.

Solo si activas el mapa (opcional), van a OpenStreetMap las teselas del mapa y las coordenadas de las grabaciones,
nunca su contenido.

Solo si conectas el teléfono (opcional), las grabaciones pasan entre el teléfono y el PC, cifradas con una clave que está
solo en esos dos dispositivos: directamente en tu red, o a través de tu Google Drive u OneDrive si lo eliges.

Solo si activas la copia cifrada en remoto (opcional), el audio, las capturas y los textos van a tu OneDrive o Google Drive, cifrados en el
PC con una clave que solo tienes tú: ni el servicio ni el desarrollador pueden leerlos.

Solo si activas el conector para asistentes de IA (opcional), el texto de las grabaciones que lee el asistente va
al servicio de ese asistente (por ejemplo Anthropic u OpenAI), según sus condiciones. Al apagar el conector se borra
la copia para los asistentes.

### Reconocimiento de voces

DettAI separa las voces de una grabación («Persona 1», «Persona 2»). El reconocimiento de las personas a las que pones nombre está **desactivado de entrada**: se activa en Ajustes → Datos y privacidad → Huellas de voz → «Reconocer a las personas por la voz», solo tras una hoja de consentimiento.

- **Qué se crea**: para cada voz reconocida una «huella de voz», una secuencia de números que describe la voz, no el audio. Son datos biométricos.
- **Dónde se quedan**: solo en tu PC; el cálculo y la comparación se hacen en el PC y el desarrollador nunca las recibe.
- **Por cuánto tiempo**: mientras la persona esté entre las voces conocidas; en Ajustes → Datos y privacidad → Huellas de voz eliges tras cuánto tiempo se olvida a una persona no oída (7 días de entrada, 30 días, 3 meses, 12 meses) y cuánto se conservan las huellas de las voces sin nombre (Enseguida, 1 día, 7 días de entrada, 30 días), para poder reconocerlas y ponerles nombre en «Por identificar». Una grabación consolidada pierde enseguida todas las huellas de sus voces.
- **Cómo borrarlas**: Voces → «Olvidar» (también de las grabaciones) u «Olvidar todas las voces»; desactivar el reconocimiento las borra todas.
- **Lo que no hacemos**: ningún otro uso, ninguna deducción de emociones, edad o sexo, ningún entrenamiento de modelos.
- **Consentimiento**: antes de poner nombre a la voz de otra persona hace falta su consentimiento (en el trabajo, también el de la organización). Informa a los participantes de que estás grabando.

## Comentarios y sugerencias

- Ideas, preguntas y comentarios: [Discussions](https://github.com/adefelici/dettai/discussions). Cada versión tiene
  su propio hilo en Announcements.
- Algo no funciona: [Issues](https://github.com/adefelici/dettai/issues), con la versión (Ajustes → Ayuda y actualizaciones)
  y lo que estabas haciendo. Por favor, no adjuntes grabaciones ni transcripciones de reuniones reales.
- Desde la aplicación: Ajustes → **Informar o sugerir**: con **Enviar** llega en privado a quienes
  desarrollan DettAI, sin cuenta y sin nombre; o se abre aquí en GitHub, ya rellenada.

## Avisos

Todo se queda en tu ordenador: el desarrollador no recibe ni trata tus grabaciones y no es responsable ni encargado del
tratamiento de esos datos. Quien graba debe informar a las personas implicadas, obtener su consentimiento cuando la ley
lo exija (las huellas de voz, que solo se crean si activas el reconocimiento de personas, son datos biométricos) y cumplir el RGPD y las leyes sobre la grabación de conversaciones.
Las transcripciones y los resúmenes los genera la IA y pueden contener errores. El software se ofrece gratis «tal cual»,
sin garantía; en la medida permitida por la ley, el desarrollador no responde de daños ni de pérdidas de datos. El texto
completo está en la aplicación, en Ajustes → Datos y privacidad → Avisos y condiciones de uso.

## Créditos

Idea y aplicación original: VerbaAI Recorder, de Nico Emanuelli, para iPhone, iPad y Mac. Versión para Windows: Andrea
De Felici. Los componentes y sus licencias se enumeran en la aplicación, en Acerca de.

El código fuente no es público: este repositorio solo aloja las versiones para instalar.

© 2026 Andrea De Felici. Todos los derechos reservados.
