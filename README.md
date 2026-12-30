# Láminas para colorear

Web estática (GitHub Pages) para montar un PDF con láminas sueltas de varios libros de colorear escaneados, con botón aleatorio.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/colorear/)

Las imágenes **no están en el repositorio**: la web las lee de una carpeta de MEGA (o de una carpeta local) cuyo enlace se guarda solo en el navegador.

## Instalación

No hace falta: usa la [versión pública](https://volteret4.github.io/colorear/). Para tener tu propia copia:

```bash
git clone https://github.com/volteret4/colorear.git && cd colorear
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>.

## Uso

Abre <https://volteret4.github.io/colorear/>, pega el enlace de tu carpeta de MEGA o elige una carpeta local, marca láminas (o deja que salgan al azar) y genera el PDF. Antes hay que [preparar las láminas](#preparar-las-láminas).

## Preparar las láminas

```bash
python3 tools/preparar.py /ruta/a/los/pdf /ruta/salida/colorear-web
```

Necesita `pdftoppm` (poppler) y Pillow. Genera `index.json`, una carpeta por libro con `pNNN.jpg` y `thumbs.jpg`. Se puede relanzar: salta los libros ya hechos.

Sube la carpeta de salida a MEGA, crea un enlace de carpeta y pégalo en la web. También se puede abrir con `#mega=<enlace>` al final de la URL.
