---
title: "Instalar Oh My Zsh y Powerlevel10k en Ubuntu, Rocky Linux y AlmaLinux sin cambiar aún la shell de inicio"
date: 2026-12-10
description: "Configura Zsh con sugerencias, resaltado de sintaxis y Hack Nerd Font. Prueba el prompt en otra shell y conserva una vía de regreso."
tags: ["Linux", "Zsh"]
ShowToc: true
TocOpen: true
---

Para usar Oh My Zsh en estas tres distribuciones no hace falta empezar por `chsh`. Instala el tema y los plugins en tu cuenta, abre Zsh como proceso hijo y comprueba que el prompt funciona. Si un icono aparece como un cuadrado al entrar por SSH, la fuente se elige en el terminal que tienes delante, no en el servidor.

{{< test-shortcut target="fuente-del-cliente" label="Ir a la configuración de la fuente del cliente" >}}

**Requisitos:** una cuenta local con Bash, acceso a los repositorios de tu distribución y a GitHub, `sudo` para instalar paquetes y un terminal interactivo. La guía usa la ubicación habitual de los archivos de Zsh (`ZDOTDIR` sin personalizar) y una instalación nueva de Oh My Zsh. Ejecuta los bloques de Bash con tu usuario, en orden, y deja esa sesión abierta hasta comprobar el nuevo inicio. Si un bloque falla, no pases al siguiente.

## Instalar Zsh y guardar el estado anterior

Elige el bloque de tu sistema. **Ubuntu** (incluido el [playground Ubuntu 24.04](https://labs.iximiuz.com/playgrounds/ubuntu-24-04) de las capturas):

```bash
sudo apt-get update && sudo apt-get install -y zsh git ca-certificates
```

**Rocky Linux 9 o AlmaLinux 9:** `util-linux-user` proporciona `chsh` para el cambio opcional de shell de inicio; `diffutils` proporciona `cmp` para verificar la restauración.

```bash
sudo dnf install -y zsh git ca-certificates util-linux-user diffutils
```

A partir de aquí, los pasos son comunes a las tres distribuciones.

`state` es la carpeta privada para la copia y `framework` el destino estándar de Oh My Zsh. La preparación se detiene si ya hay una instalación o una copia en esos destinos. No borres una instalación existente para forzar el paso. Los archivos de configuración existentes deben ser archivos normales, no enlaces.

```bash
state="$HOME/.local/state/zsh-migration"
framework="$HOME/.oh-my-zsh"
(
  set -eu
  umask 077
  test ! -e "$framework" && test ! -L "$framework" || exit 1
  for name in .zshrc .p10k.zsh; do
    test ! -L "$HOME/$name"
    test ! -e "$HOME/$name" || test -f "$HOME/$name"
  done
  mkdir -p "$(dirname "$state")"
  mkdir "$state"
  previous=$(getent passwd "$(id -un)" | cut -d: -f7)
  test -x "$previous"
  grep -Fxq "$previous" /etc/shells
  printf '%s\n' "$previous" > "$state/login-shell.before"
  for name in .zshrc .p10k.zsh; do
    if test -f "$HOME/$name"; then cp -p -- "$HOME/$name" "$state/$name.before"; fi
  done
  touch "$state/backup-complete"
)
```

`getent` consulta la shell registrada en la cuenta; `$SHELL` puede seguir reflejando una sesión anterior. Si la shell original no figura en `/etc/shells`, no continúes: es posible que `chsh` no te permita volver a ella.

## Clonar Oh My Zsh, Powerlevel10k y los plugins

La instalación manual evita que un instalador modifique los archivos de inicio o ejecute `chsh`. Los repositorios contienen código que Zsh ejecutará con tu identidad. `git` y `sudo` son plugins incluidos en Oh My Zsh; los otros dos se clonan por separado.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  git clone --depth 1 https://github.com/ohmyzsh/ohmyzsh.git "$framework"
  custom="$framework/custom"
  git clone --depth 1 https://github.com/romkatv/powerlevel10k.git "$custom/themes/powerlevel10k"
  git clone --depth 1 https://github.com/zsh-users/zsh-autosuggestions.git "$custom/plugins/zsh-autosuggestions"
  git clone --depth 1 https://github.com/zsh-users/zsh-syntax-highlighting.git "$custom/plugins/zsh-syntax-highlighting"
)
```

{{< lab-figure src="instalacion.png" alt="Zsh 5.9, Git 2.43.0 y cuatro mensajes de inicio de clonación bajo .oh-my-zsh." caption="El registro ~/clones.log, creado solo para la captura en iximiuz Labs, indica en qué carpetas empezó a clonarse cada repositorio; no confirma que la descarga terminara." >}}

## Configurar el prompt y las sugerencias

Prepara ambos archivos fuera de su destino. `.p10k.zsh` define los segmentos: `ssh` distingue una sesión remota, `dir` muestra el directorio y `vcs` muestra la rama en un repositorio. `.zshrc` carga esos ajustes antes del tema y deja el resaltado de sintaxis al final de la lista de plugins. No necesita leer `.bashrc`.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  cat > "$state/p10k.new" <<'ZSH'
typeset -g POWERLEVEL9K_MODE=nerdfont-v3
typeset -ga POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(os_icon ssh dir vcs)
typeset -ga POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(status command_execution_time background_jobs)
typeset -g POWERLEVEL9K_DISABLE_CONFIGURATION_WIZARD=true
ZSH
  cat > "$state/zshrc.new" <<'ZSH'
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"
plugins=(git sudo zsh-autosuggestions zsh-syntax-highlighting)
source "$HOME/.p10k.zsh"
source "$ZSH/oh-my-zsh.sh"
alias ll='ls -alF'
ZSH
  zsh -n "$state/p10k.new"
  zsh -n "$state/zshrc.new"
  install -m 600 "$state/p10k.new" "$HOME/.p10k.zsh"
  install -m 600 "$state/zshrc.new" "$HOME/.zshrc"
)
```

## Configurar Hack Nerd Font en el cliente {#fuente-del-cliente}

**Selecciona `Hack Nerd Font Mono` en el perfil del terminal que dibuja el texto.** Para SSH, ese perfil está en tu ordenador. No cambies `sshd_config`. Anota la fuente anterior por si quieres restablecerla.

En un **cliente Linux** con Bash, `curl`, `unzip` y Fontconfig, este bloque instala las cuatro variantes Mono de [Hack de Nerd Fonts](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.5.1). La suma SHA-256 corresponde a ese archivo y esa versión; no reutilices la suma con otra descarga.

```bash
(
  set -eu
  release=v3.5.1
  digest=fa24da7de7cefe7766614d27762570b20453c852fc1d5b657111666df9a5e449
  dest="$HOME/.local/share/fonts/HackNerdFontMono"
  archive=$(mktemp)
  trap 'rm -f "$archive"' EXIT
  curl -fLsS "https://github.com/ryanoasis/nerd-fonts/releases/download/$release/Hack.zip" -o "$archive"
  printf '%s  %s\n' "$digest" "$archive" | sha256sum -c -
  mkdir -p "$dest"
  unzip -njq "$archive" 'HackNerdFontMono-*.ttf' -d "$dest"
  fc-cache -f "$dest"
  fc-match -f '%{family}\n' 'Hack Nerd Font Mono'
)
```

`fc-match` debe nombrar `Hack Nerd Font Mono`, no una fuente de sustitución. Después selecciona la familia en las preferencias del perfil. **En Windows o macOS**, extrae los cuatro archivos `HackNerdFontMono-*.ttf` del mismo `Hack.zip` e instálalos con el gestor de fuentes del sistema. En Windows Terminal, abre la configuración de apariencia del perfil y elige la fuente; en el terminal integrado de VS Code, establece `"terminal.integrated.fontFamily": "Hack Nerd Font Mono"`.

## Probar Zsh antes de usar chsh {#probar-zsh}

Desde Bash, abre un proceso hijo en el mismo terminal. **No uses `exec`:** necesitas poder volver con `exit`. En el primer arranque Powerlevel10k puede descargar su componente `gitstatus`.

```bash
zsh -il
```

Ya en Zsh, ejecuta:

```zsh
print -r -- "$ZSH_VERSION $ZSH_THEME"
whence -w p10k _zsh_autosuggest_start _zsh_highlight sudo-command-line ll
bindkey '^[^['
printf '\uF489  \uE0B0  \uF07C\n'
```

Debes ver una versión de Zsh y `powerlevel10k/powerlevel10k`, cuatro funciones y un alias. La combinación de dos pulsaciones de Esc debe indicar `sudo-command-line`. En la última línea deben aparecer los símbolos de terminal, separador y carpeta: la salida de `fc-match` por sí sola no comprueba que el perfil esté usando la fuente. Para probar las sugerencias, ejecuta `echo zsh-demo`, vuelve a escribir `echo zsh-d` y pulsa → para aceptar el resto. Al terminar escribe `exit` para volver a Bash.

{{< lab-figure src="plugins.png" alt="Zsh reconoce las funciones de resaltado, sugerencias y sudo; el doble Esc está vinculado a sudo-command-line." caption="En XTerm de iximiuz Labs, whence identifica las tres funciones cargadas y bindkey muestra qué comando tiene asignado el doble Esc." >}}

## Cambiar la shell de inicio y verificar otra sesión

Solo si las comprobaciones anteriores pasan y quieres Zsh en los siguientes inicios, ejecuta como tu usuario:

```bash
zsh_path=$(command -v zsh)
grep -Fxq "$zsh_path" /etc/shells && chsh -s "$zsh_path"
getent passwd "$(id -un)" | cut -d: -f7
```

El último comando debe devolver la ruta elegida. Conserva la sesión de Bash y abre **otro inicio de sesión** (por ejemplo, una conexión SSH nueva). `print -r -- "$ZSH_VERSION $ZSH_THEME"` debe mostrar la versión y el tema sin que tengas que invocar `zsh` manualmente. Si no es así, revisa si el perfil del terminal fuerza otra shell.

{{< lab-figure src="prompt.png" alt="La cuenta tiene /usr/bin/zsh como shell de inicio. Zsh 5.9 muestra el tema Powerlevel10k y aparecen los símbolos de terminal, separador y carpeta." caption="En el XTerm de iximiuz Labs se ven los tres glifos. Al conectar por SSH, su aspecto depende del perfil del terminal de tu equipo." >}}

## Volver a la shell y a los archivos anteriores {#restaurar}

Desde Bash, usa la copia del primer paso. Si has cerrado aquella sesión, abre `bash` y vuelve a asignar `state` con la línea de preparación. El bloque guarda la configuración que estás retirando en `after`, repone los originales y deja ausente cada archivo que antes no existía. Se detiene si `after` ya existe, para no sobrescribir otra restauración.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  previous=$(cat "$state/login-shell.before")
  test ! -e "$state/after"
  test ! -L "$state/after"
  current=$(getent passwd "$(id -un)" | cut -d: -f7)
  if test "$current" != "$previous"; then chsh -s "$previous"; fi
  mkdir -m 700 "$state/after"
  for name in .zshrc .p10k.zsh; do
    if test -e "$HOME/$name" || test -L "$HOME/$name"; then
      mv -- "$HOME/$name" "$state/after/$name"
    fi
    if test -f "$state/$name.before"; then cp -p -- "$state/$name.before" "$HOME/$name"; fi
  done
  test "$(getent passwd "$(id -un)" | cut -d: -f7)" = "$previous"
  for name in .zshrc .p10k.zsh; do
    if test -f "$state/$name.before"; then
      cmp -- "$state/$name.before" "$HOME/$name"
    else
      test ! -e "$HOME/$name" && test ! -L "$HOME/$name" || exit 1
    fi
  done
  printf 'OK\n'
)
```

Esto no desinstala los paquetes, los repositorios ni la fuente del cliente. Puedes volver a elegir la fuente anterior en el perfil sin tocar el servidor. `OK` confirma que la cuenta registra la shell original y que los dos archivos coinciden con su estado previo. Abre un inicio de sesión nuevo antes de cerrar la sesión de rescate.
