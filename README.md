# AtarraIA

Página del semillero de redes neuronales de la Universidad Nacional de Colombia, sede Medellín: https://atarraia.github.io/

Es una página estática, sin instalación: abre `index.html` en el navegador.

## Agregar o actualizar una sesión

**Sigue [AGENTS.md](AGENTS.md)**: es la guía paso a paso, para personas y para agentes. En resumen:

1. El contenido se escribe en `contenido/` (sesiones, cronograma, playgrounds y textos).
2. `python3 herramientas/actualizar.py` lo revisa y lo pone en la página.
3. Se sube a `main`.

La próxima sesión pasa sola a «Sesiones anteriores» cuando termina.

## Cambiar los textos de la página

Están en [`contenido/textos.txt`](contenido/textos.txt). Se puede editar directamente en GitHub: la página muestra el cambio en uno o dos minutos.

## Qué hay en cada carpeta

- `contenido/`: lo único que se edita cada semana.
- `herramientas/`: `actualizar.py` arma la página y convierte flyers y videos; `ver.js` toma fotos para revisarla; `grabar.js` graba la vista previa de unas diapositivas.
- `img/`, `video/`: flyers (`afiche-*` y su copia pequeña `mini-*`), vistas previas y fondos.
- `lenguaje/`, `redes-neuronales/`, `convolucion/`, `intro-semillero/`, `feature-visualization-playground/`, `strudel/`: las presentaciones y los playgrounds. Sus direcciones ya se han compartido: no se mueven ni se renombran.
- `diapositivas/`: presentaciones en PDF. `playgrounds/`: los tres que también se usan en Hogar.
- `RAG/`: la dirección anterior del proyecto RAG, que lleva a la nueva.
- `js/datos.js`: el contenido, generado por la herramienta. `js/ingles.js`: la traducción al inglés (botón EN, o `?lang=en` en la dirección).
- `js/pagina.js`, `js/dibujos.js`, `js/grafo.js`, `js/pescador.js`, `css/`, `fuentes/`: el diseño.

## Tipografías

Open Sans, Archivo, JetBrains Mono, League Gothic, Manufacturing Consent y Pinyon Script son libres (SIL Open Font License).

El desplazamiento suave usa [Lenis](https://github.com/darkroomengineering/lenis) (MIT).
