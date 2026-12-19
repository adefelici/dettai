<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 Español

Graba, transcribe y resume reuniones y llamadas **en tu PC con Windows**. El audio, los textos y las huellas de voz no
salen nunca del ordenador.

> La aplicación está disponible en **inglés, italiano, francés, alemán y español** (Ajustes → Apariencia → Idioma de
> la aplicación). La transcripción, la traducción y los resúmenes también manejan varios idiomas.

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

- Graba el micrófono, el audio del PC o las llamadas, contigo y los demás en canales separados. Puede empezar sola
  cuando comienza una llamada en Teams, Zoom, Webex y otras.
- Transcribe mientras se habla, reconoce las voces y prepara título, resumen, puntos clave y tareas con un modelo de
  IA que funciona en el ordenador.
- La grabación va primero: el pulido, el vídeo, los resúmenes y las demás tareas después de la llamada van una a
  una, con baja prioridad y un límite de CPU, y se detienen al instante cuando empieza una nueva llamada.
- Durante una grabación, una superposición movible muestra las últimas frases, con botones para añadir una **nota** o
  hacer una **captura de pantalla** en ese instante exacto. Ninguna de las dos se ve cuando compartes la pantalla.
- Organiza las grabaciones en carpetas y subcarpetas; notas y capturas están marcadas en la barra del reproductor y
  listadas junto a la transcripción.
- Si quieres, graba también el vídeo de la reunión o de la ventana que elijas (pocos fotogramas por segundo, MP4 con
  audio, para verlo en la app junto a la transcripción), anota el lugar de las grabaciones, guarda sola las
  diapositivas compartidas y describe las capturas con IA. Exporta el acta a Word, filtra por etiqueta y por persona.
- Traduce, busca en el archivo, responde a preguntas sobre tus grabaciones y permite recortar el audio.

## Privacidad

La transcripción, las voces, la IA y la traducción funcionan en el ordenador. Lo único que va por la red es la
descarga de los modelos, la primera vez, y la comprobación de actualizaciones: una petición anónima a GitHub para
saber cuál es la última versión.

Solo si activas el mapa (opcional), van a OpenStreetMap las teselas del mapa y las coordenadas de las grabaciones,
nunca su contenido.

### Reconocimiento de voces

DettAI separa las voces de una grabación («Persona 1», «Persona 2»). El reconocimiento de las personas a las que pones nombre está **desactivado de entrada**: se activa en Ajustes → Transcripción y voces → Voces → «Reconocer a las personas por la voz», solo tras una hoja de consentimiento.

- **Qué se crea**: para cada voz reconocida una «huella de voz», una secuencia de números que describe la voz, no el audio. Son datos biométricos.
- **Dónde se quedan**: solo en tu PC; el cálculo y la comparación se hacen en el PC y el desarrollador nunca las recibe.
- **Por cuánto tiempo**: mientras la persona esté entre las voces conocidas; en Ajustes → Transcripción y voces → Voces eliges tras cuánto tiempo se olvida a una persona no oída (7 días de entrada, 30 días, 3 meses, 12 meses) y cuánto se conservan las huellas de las voces sin nombre (Enseguida, 1 día, 7 días de entrada, 30 días), para poder reconocerlas y ponerles nombre en «Por identificar». Una grabación consolidada pierde enseguida todas las huellas de sus voces.
- **Cómo borrarlas**: Voces → «Olvidar» (también de las grabaciones) u «Olvidar todas las voces»; desactivar el reconocimiento las borra todas.
- **Lo que no hacemos**: ningún otro uso, ninguna deducción de emociones, edad o sexo, ningún entrenamiento de modelos.
- **Consentimiento**: antes de poner nombre a la voz de otra persona hace falta su consentimiento (en el trabajo, también el de la organización). Informa a los participantes de que estás grabando.

## Comentarios y sugerencias

- Ideas, preguntas y comentarios: [Discussions](https://github.com/adefelici/dettai/discussions). Cada versión tiene
  su propio hilo en Announcements.
- Algo no funciona: [Issues](https://github.com/adefelici/dettai/issues), con la versión (Ajustes → Ayuda y actualizaciones)
  y lo que estabas haciendo. Por favor, no adjuntes grabaciones ni transcripciones de reuniones reales.
- Desde la aplicación (desde la 0.8.14): Ajustes → Ayuda y actualizaciones → **Informar o sugerir**: con **Enviar** llega en privado a quienes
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
