# Valmira · valmira.tech

Blog técnico en español e inglés, generado con Hugo **0.170.1** y PaperMod.

[Estado y próximas fases](PLAN.md) · [Cómo publicar en Cloudflare](instrucions.md)

## Desarrollo local

Desde la raíz del repo, con Hugo 0.170.1 instalado:

```sh
git submodule update --init --recursive
hugo server -D
```

Abre <http://localhost:1313/es/> o <http://localhost:1313/en/>. La raíz `/` lleva a español.

### Probar desde otro equipo de la red

Detén el servidor anterior con `Ctrl+C`. Para escuchar en todas las interfaces:

```sh
hugo server -D --bind 0.0.0.0 --port 1313
```

Para **navegar desde otro equipo**, usa esta variante: sustituye la IP por la del servidor. Así los enlaces de Hugo y el selector de idioma no te devuelven a `localhost`.

```sh
IP=192.168.1.50
hugo server -D --bind 0.0.0.0 --port 1313 \
  --baseURL "http://${IP}:1313/" --appendPort=false
```

Abre `http://192.168.1.50:1313/en/` o `/es/` usando esa misma IP. `0.0.0.0` es la dirección de escucha, no la dirección del navegador. `-D` incluye borradores; esta configuración es para tu red de desarrollo. La URL pública de `hugo.toml` no cambia.

## Escribir en español e inglés

Guarda las dos versiones y sus imágenes en una misma carpeta:

```sh
hugo new content posts/mi-articulo/index.md
hugo new content posts/mi-articulo/index.en.md
```

`index.md` es español (idioma predeterminado); `index.en.md` es su traducción. Traduce título, descripción y cuerpo. Si añades `slug: "my-article"` al frontmatter inglés, las rutas serán `/es/posts/mi-articulo/` y `/en/posts/my-article/`. Hugo mantiene la relación entre ambos archivos. Para índices de sección se usa `_index.md` y `_index.en.md`.

En Markdown, usa `{{< relref "/posts" >}}` para enlazar al listado en el idioma actual. Los feeds de artículos son `/es/posts/index.xml` y `/en/posts/index.xml`.

Cada versión empieza con `draft: true`. Cuando esté lista, cambia su valor a `false` y ejecuta `hugo --gc --minify` para comprobar el build de producción.

## Prueba A/B de la guía de kubeconfig

¿Ayuda un enlace directo al principio del texto a encontrar la comprobación de permisos? A muestra la guía habitual; B añade solo ese enlace. Ejecuta una variante por sesión:

```sh
hugo server                       # A
hugo server --environment test-b  # B (detén A primero)
```

Abre `/es/posts/kubeconfig-acceso-limitado/` o `/en/posts/limited-access-kubeconfig/`. Asigna al azar una variante a cada lector dentro de su idioma. Desde el inicio de la guía, pide: «Encuentra el comando que comprueba si `guest` puede listar pods en `kube-system`» o «Find the command that checks whether `guest` can list pods in `kube-system`». No hace falta un clúster.

Anota por idioma y variante cuántos lectores encuentran el comando correcto en 60 segundos y cuántos lo intentan. Si la muestra no permite distinguir las variantes, registra «inconcluso». El build de producción sigue usando A.

**Sesión con lectores:** ejecuta `hugo server --environment test-ab` y abre la guía en una ventana privada nueva por participante (cierra las ventanas privadas anteriores). Con JavaScript y almacenamiento de sesión habilitados, el sitio sortea A o B y mantiene la asignación al recargar esa pestaña. Empieza a contar al mostrar la tarea; detén el reloj cuando el lector señale el comando o al llegar a 60 segundos. Después, el moderador puede leer `document.documentElement.dataset.abVariant` en la consola del navegador. Registra idioma, variante y acierto en una hoja local, sin nombres; el sitio no envía resultados.

Para la guía de Oh My Zsh (`/es/posts/instalar-oh-my-zsh/` o `/en/posts/install-oh-my-zsh/`), aplica el mismo protocolo: «Encuentra qué ajuste de VS Code usar para ver los iconos por SSH y en qué equipo aplicarlo» / “Find the VS Code setting for displaying icons over SSH and which computer needs it.” Cuenta como acierto señalar `terminal.integrated.fontFamily` con `Hack Nerd Font Mono` en el cliente dentro de 60 segundos. Lleva los resultados de cada guía por separado.
