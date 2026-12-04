# Debian 13 — instalar con Toolbox (podman)

Guía rápida para instalar darling-lol en Debian 13 (trixie). El instalador
nativo exige Debian 14+ (FFmpeg 8/9); con Toolbox se corre todo dentro de un
contenedor Fedora 44 que ya trae lo necesario.

## Por qué Toolbox

Debian 13 trae FFmpeg 7 (ABI 61), pero el runtime necesita FFmpeg 8 (62) o
9 (63). Fedora 44+ los trae, así que se compila e instala dentro de un
contenedor Fedora.

## Requisito en el host

```sh
sudo apt install podman-toolbox   # toolbox + podman en Debian
```

Alternativa: `sudo apt install podman` + distrobox.

## Instalación

```sh
git clone -b fix/select-clang-compiler https://github.com/facu-sharry/darling-lol
cd darling-lol
bash scripts/install-native.sh --toolbox --region LAS
```

Crea el contenedor `darling-lol`, instala las dependencias de Fedora dentro,
compila e instala el runtime. La primera compilación tarda bastante.

## Ejecutar

```sh
toolbox enter darling-lol                       # o: distrobox enter darling-lol
cd darling-lol
RCLOL_REGION=LAS RCLOL_LOCALE=en_US sh scripts/run.sh
```

Para instalar el Riot Client después: `./scripts/installer.sh las`.

## Notas

- El fix del compilador (`build.sh` selecciona clang) vive en la rama
  `fix/select-clang-compiler`. Cuando se fusione en upstream, se puede clonar
  `lucannez64/darling-lol` directo (sin el `-b ...`).
- No mezcles el build nativo con Toolbox en el mismo checkout: si cambiás de
  método, borrá antes `rm -rf build/darling-src/build`.
