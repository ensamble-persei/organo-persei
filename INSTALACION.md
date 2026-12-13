# Instalación del Órgano Persei

Necesitas dos cosas: **Decent Sampler** (el programa, gratuito) y la **carpeta del órgano** (`Organo-Persei-Universal.zip`, en [Releases](../../releases/latest)).

**Regla de oro:** descomprime el órgano completo y no cambies la estructura de la carpeta. Los presets buscan sus muestras e imágenes por rutas relativas, así que la carpeta puede vivir donde quieras, pero tiene que estar entera.

---

## Windows

1. **Decent Sampler.** Entra en <https://www.decentsamples.com/product/decent-sampler-plugin/>, escribe tu correo y descarga el instalador de Windows. Ejecútalo: instala la aplicación independiente y el plugin VST3 (y AAX, si usas Pro Tools).
2. **Órgano.** Descarga `Organo-Persei-Universal.zip`.
   - Haz clic derecho sobre él, elige **Extraer todo…** y escoge una carpeta de ruta corta, por ejemplo `C:\Organo`. Windows a veces falla con rutas muy largas.
   - Te quedará `C:\Organo\Órgano Persei Universal\`.
3. **Abrir.**
   - En **Decent Sampler**, carga una librería desde su menú y elige `Órgano Persei Universal.dspreset`, o la versión Lite.
   - En un DAW (Reaper, Cubase, Ableton, FL Studio…), inserta el plugin **Decent Sampler** en una pista de instrumento y carga el mismo archivo desde su menú.

## macOS

1. **Decent Sampler.** En la misma página, descarga el instalador de macOS y ábrelo.
   - Instala la aplicación y los plugins AU, VST3 y AAX, en Intel o Apple Silicon.
   - En macOS 10.15 o posterior usa el instalador firmado. Para 10.11 a 10.14 hay uno aparte, «para sistemas antiguos».
2. **Órgano.** Descarga `Organo-Persei-Universal.zip` y haz doble clic para descomprimirlo. Mueve la carpeta `Órgano Persei Universal` a donde la quieras tener, por ejemplo a **Documentos** o **Música**.
3. **Abrir.** En **Decent Sampler**, o en Logic, GarageBand, Reaper u otro DAW con el plugin AU o VST3, carga `Órgano Persei Universal.dspreset` desde el menú del plugin.

## Linux

1. **Decent Sampler.** En la misma página, descarga la versión de Linux para tu procesador (x86-64 o ARM64).
   - Trae aplicación independiente y plugin VST3.
   - Copia el plugin `.vst3` a `~/.vst3/` para que lo vean Reaper, Ardour, Bitwig y los demás.
2. **Órgano.** Descomprime el zip con tu gestor de archivos, o con `unzip Organo-Persei-Universal.zip -d ~/Música/`.
3. **Abrir.** Carga `Órgano Persei Universal.dspreset` en la aplicación o en el plugin dentro de tu DAW.

## iPad y iPhone

1. **Decent Sampler.** Instálalo desde el App Store. Funciona como aplicación y como plugin AUv3 dentro de AUM, Loopy Pro, GarageBand, Cubasis y otros.
2. **Órgano.** Abre la página de [Releases](../../releases/latest) en Safari y descarga `Organo-Persei-Universal.zip`. Queda en **Archivos › Descargas**.
   - Toca el zip y se descomprime.
   - Mueve la carpeta `Órgano Persei Universal` a **En mi iPad** (o **En mi iPhone**), por ejemplo dentro de la carpeta **Decent Sampler**, para que no ocupe Descargas.
3. **Abrir.** En Decent Sampler, usa su explorador de archivos para ir a esa carpeta y abre `Órgano Persei Universal.dspreset`.
   - En iPad conviene empezar por la versión **Lite**: abre más rápido y usa menos memoria.
   - Si lo usas como AUv3, agranda la ventana del plugin **antes** de cargar el órgano, para que la consola se dibuje completa.

---

## Tus combinaciones (todos los sistemas)

1. Abre el **[editor de combinaciones](https://ensamble-persei.github.io/organo-persei/)**.
2. Arma las 12 combinaciones, ponle nombre al proyecto, elige la versión (*Universal* o *Lista propia de temperamentos*) y toca **Descargar proyecto (.zip)**.
3. Descomprime ese zip. Pon sus dos elementos dentro de la carpeta `Órgano Persei Universal`, junto a los presets de fábrica:
   - el archivo `.dspreset`;
   - la carpeta `Imagenes_…`.
4. Abre ese `.dspreset` en Decent Sampler.

Para cambiar un proyecto después, ábrelo en el editor con **Abrir un preset tuyo**. El editor recupera sus combinaciones y su lista de temperamentos.

## En la consola

- **Registros partidos:** cada registro tiene su botón principal (teclado entero) y dos laterales, *bajo* y *tiple*, que dividen el teclado entre Do4 (MIDI 60) y Do#4 (MIDI 61). Los registros con barra a la izquierda solo existen en el bajo.
- **Combinaciones:** con los 12 botones de abajo o con las teclas MIDI 24 a 35, la octava bajo un teclado de 61 notas.
- **Quitar todos los registros:** el botón ovalado rojo.
- **Temperamento y La (Hz):** el menú y la rueda que están bajo los Subgraves. Se pueden cambiar en cualquier momento.
- **Celestes:** sus ruedas regulan el batimiento. Al cambiar de temperamento vuelven a 100 %.
- **Temblor:** se enciende con su botón; las ruedas de *Amplitud* y *Velocidad* lo regulan.
- **Menú «Tuning» de Decent Sampler:** déjalo en *Default*, porque el órgano ya trae su afinación.

Más detalles en el manual en PDF que viene en la carpeta.
