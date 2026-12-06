# Macchiato_BitwigTheme
Tema para Bitwig Studio inspirado en la paleta de colores [Catppuccin Macchiato](https://catppuccin.com/palette).
Todos los colores del tema pertenecen a la paleta oficial de Macchiato.

## Requisitos
- Bitwig Studio 6.x (probado en 6.1.7)
- [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor) 2.5.0 o superior
- Java 8 o superior (64-bit)

## Instalación
1. Descarga [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor/releases) y parchea tu `bitwig.jar` siguiendo sus instrucciones (**haz una copia de seguridad de `bitwig.jar` antes**).
2. Abre Bitwig Studio una vez para que se genere la carpeta de configuración del tema.
3. Descarga el archivo [`macchiato.bte`](macchiato.bte).
4. Reemplaza el archivo `theme.bte` de tu versión de Bitwig por el contenido de `macchiato.bte`:

   | Sistema | Ruta |
   |---|---|
   | Windows | `%APPDATA%\.bitwig-theme-editor\versions\<versión>\theme.bte` |
   | macOS | `~/.bitwig-theme-editor/versions/<versión>/theme.bte` |
   | Linux | `~/.config/bitwig-theme-editor/versions/<versión>/theme.bte` |

   También puedes importarlo desde el editor en **File → Import file**.
5. Con Bitwig abierto, haz clic en el botón **Dashboard** o cambia el tamaño de la ventana para recargar el tema.

De manera **opcional** puedes usar la paleta de colores que se encuentra en la carpeta `palette`.

### Bitwig 5.x (formato antiguo)
El archivo [`macchiato.json`](macchiato.json) se mantiene para versiones anteriores del Theme Editor, pero el formato `.json` está **obsoleto**. Este archivo no incluye las claves nuevas de Bitwig 6 y no recibirá más mejoras.

## Notas del tema
- `Gradient: false` desactiva los degradados de la interfaz, para que los botones queden planos y uniformes.
- `Deactivated Overlay` usa el color Crust de Macchiato, así los dispositivos y pistas desactivados mantienen el tono del tema.
- Las pistas dentro de un grupo se ven con un fondo un poco distinto: Bitwig mezcla alrededor de un 10 % del color del grupo sobre `Dark Timeline Background`. No existe ninguna clave del tema para controlarlo. Para que el fondo siga en el tono de Macchiato, usa colores fríos de la paleta en los grupos (Lavender `#b7bdf8`, Blue `#8aadf4`, Sapphire `#7dc4e4`, Mauve `#c6a0f6`); los colores cálidos (amarillo, naranja, rojo) producen un gris marrón.

## Capturas
Configuración de las capturas en Bitwig:
- Medios tonos: 0%
- Nivel de negro: 85%
- Líneas de la rejilla: 50%

![Captura1](img/Bitwig_Macchiato.png)
![Mixer](img/Bitwig_Macchiato_Mixer.png)
![TheGrid](img/Bitwig_Macchiato_the_grid.png)
![Devices](img/Bitwig_Macchiato_Devices.png)
