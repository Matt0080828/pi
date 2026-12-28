# Ejecutar pi en una Raspberry Pi 2 Model B (ARMv7)

> Idioma／Language：[繁體中文](armv7-pi2b.md) ｜ [English](armv7-pi2b.en.md) ｜ [简体中文](armv7-pi2b.zh-CN.md) ｜ [日本語](armv7-pi2b.ja.md) ｜ [한국어](armv7-pi2b.ko.md) ｜ **Español**

**Veredicto: sí, funciona — el paquete npm oficial v1.12.0 se probó en una Pi 2B real.** No hace falta
cambiar el código del agente para ejecutar el paquete publicado. Esta rama añade dos pequeños cambios
"habilitadores" para que «compilar desde el código fuente en armv7» y «un futuro helper nativo para
armv7» no queden bloqueados por la arquitectura (véase [Qué cambia esta rama](#4-qué-cambia-esta-rama)).
La aceptación aislada de v1.5.0 (2026-11-04), la de v1.5.2 (2026-11-16) y la actualización in situ de v1.12.0 (2026-12-28) en la placa superaron las 11 comprobaciones.

- Placa objetivo: Raspberry Pi 2 Model B (armv7l, 4×900 MHz, 921 MiB de RAM), Raspbian GNU/Linux 13 (trixie)
- Prueba de hardware más reciente: **2026-12-28 con `@earendil-works/pi-coding-agent@1.12.0`**, que actualizó in situ la instalación global de la placa de 1.10.0 a 1.12.0; además, solicitudes a un modelo local con 8K de contexto (fría 189 s / caliente 17 s).
- Estado de sincronización: `main` del fork incluye la versión estable upstream **v1.12.0**; no incluye otros commits aún no publicados de upstream `main`.
- Informe de v1.12.0: [`armv7-pi2b-verification-v1.12.0.md`](armv7-pi2b-verification-v1.12.0.md); el [informe de v1.5.2](armv7-pi2b-verification-v1.5.2.md) queda como histórico; el registro anterior [`armv7-pi2b-verification.md`](armv7-pi2b-verification.md) documenta la aceptación v1.5.0 (2026-11-04, 11/11).
- La prueba del modelo v1.12.0 verificó el inicio de la CLI y solicitudes locales; **no probó llamadas a herramientas ni compilación desde código fuente**.

---

## 1. Tres hechos decisivos

| Hecho | Evidencia |
| --- | --- |
| **Node 22 tiene compilaciones oficiales para armv7l; Node 23+ no** | `nodejs.org/dist/index.json`: las **35/35** versiones de v22 incluyen `linux-armv7l` (incluidas las 11 que son >= 22.19; la última es v22.23.2); ninguna de las 12 versiones más recientes (v23+) la incluye. Este repositorio exige `engines.node >= 22.19.0` → **solo la línea v22 lo cumple** |
| **Los binarios precompilados oficiales no incluyen armv7** | Los recursos de la versión son solo `linux-x64` / `linux-arm64` / `darwin-x64|arm64` / `windows-x64|arm64`, y `build-binaries.yml` contempla exactamente esos cuatro casos → el tarball oficial **no sirve** |
| **La ruta del paquete npm no tiene obstáculo nativo** | `@earendil-works/pi-coding-agent@1.12.0`: **sin restricción `os`/`cpu`**, incluye una CLI ya empaquetada (`dist/bundle/*.js`), sus dependencias son JS puro o wasm (`photon-node` incluye `photon_rs_bg.wasm`), `canvas` solo está en `devDependencies` y el backend de sesión usa el `node:sqlite` integrado |

La única pérdida funcional: el helper nativo X11/portapapeles de la TUI (`linux-platform-x11.node`)
solo existe precompilado para x64/arm64, y el cargador `packages/tui/src/native-platform.ts` devuelve
`undefined` en cualquier otra arquitectura. El propio `packages/tui/native/linux/README.md` lo dice:
"Coding-agent falls back to command-line tools when native reads are unavailable"; en armv7 esto es una
**degradación prevista y documentada**: nada se cae, solo se pierde la integración con portapapeles e
imágenes.

Medido en la placa con el paquete 1.5.0 ya instalado:

```text
process.arch = arm, process.platform = linux
getNativeClipboard()      -> undefined
getNativePlatformHelper() -> undefined
```

## 2. Mediciones históricas de aceptación v1.5.0 (2026-11-04)

| Comprobación | Valor medido |
| --- | --- |
| Arquitectura | `armv7l` (Raspbian 13 trixie) |
| Identidad | uid 1000, **sin sudo en ningún momento** (todo en `$HOME`) |
| Node | **v22.23.2** (tarball oficial `linux-armv7l`, 26.338.176 bytes) |
| `node:sqlite` | **disponible** → el backend de sesión no necesita módulos nativos |
| CLI | **`pi --version` → 1.5.0**; `pi --help` imprime con normalidad |
| Instalación npm | `changed 123 packages in 4m` (npm 10.9.8, reinstalación 1.4.0 → 1.5.0; la primera actualización fue `added 2 packages, and changed 121 packages in 3m`) |
| Precompilados incluidos | solo `darwin-arm64|x64`, `linux-arm64|x64`, `win32-arm64|x64` — **ningún `linux-arm` (armv7)** |
| Arranque | `pi --version` **5,35 s** (verificación), **4,69–6,06 s** en repeticiones |
| Memoria | RSS base de `node` **39 MiB**; pico del hijo `pi --version` 77 MB; 587 MiB disponibles, sin OOM |
| Disco | Node 187 MB + paquete pi 158 MB (1,2 GB libres en `$HOME`) |

> Turno real de modelo: **verificado en la placa el 2026-10-01, re-verificado con 1.4.0 el 2026-10-27 y con 1.5.0 el 2026-11-04**
> (la Pi ejecuta su propio `llama-server`;
> sin PC y sin API externa). Receta y mediciones: sección 8. La ruta local integrada de pi 0.99.2 sigue
> siendo el router de llama.cpp vía `LLAMA_BASE_URL` (no usa la API compatible con OpenAI de LM Studio).

## 3. Instalación y uso

En la Pi 2B (**no hace falta sudo**; todo se instala en `$HOME`):

```sh
# 1) Node 22 armv7l (tarball oficial; no usar NodeSource ni v23+)
curl -fsSLO https://nodejs.org/dist/v22.23.2/node-v22.23.2-linux-armv7l.tar.xz
mkdir -p ~/opt && tar -xJf node-v22.23.2-linux-armv7l.tar.xz -C ~/opt
ln -sfn ~/opt/node-v22.23.2-linux-armv7l ~/opt/node22

# 2) CLI
export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"
node -v                      # v22.23.2
npm install -g --prefix ~/.local @earendil-works/pi-coding-agent
pi --version                 # 1.12.0

# 3) Persistencia (añadir a ~/.bashrc)
echo 'export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Para compilar **desde el código fuente** (este repositorio):

```sh
git clone https://github.com/matttest0080-prog/pi.git && cd pi
npm ci && npm run build      # en armv7 requiere el cambio de build.sh descrito abajo
```

> Esa ruta de compilación desde el código fuente **no** se ha verificado de principio a fin en la placa.
> Lo que sí se midió allí es la propia comprobación de arquitectura: el `packages/tui/native/linux/build.sh`
> de upstream sale con **1** ("Unsupported Linux architecture: armv7l"), mientras que el de este fork
> imprime un aviso de omisión y sale con **0**. Lo que viene después (compilar todo el monorepo
> TypeScript en una placa de 921 MiB) sigue sin probarse.

Esta rama incluye tres scripts probados en hardware real y una autoprueba (`scripts/pi2-armv7/`):

```sh
scripts/pi2-armv7/install-pi-on-pi2.sh              # en la Pi: comprobaciones → instalación → verificación → medición
scripts/pi2-armv7/install-pi-on-pi2.sh --dry-run    # solo imprime los pasos, no cambia nada
scripts/pi2-armv7/install-pi-on-pi2.sh --check-only # solo inspecciona el estado actual, no instala
scripts/pi2-armv7/pi2-pi-agent.sh probe|install|verify|all   # se maneja desde el PC por SSH
scripts/pi2-armv7/selftest.sh                       # autoprueba de las herramientas (incluye rutas negativas)
```

Son deliberadamente **fail-closed**: si la arquitectura no es `armv7l`, si se ejecuta como root, si el
Node no es v22, si aparece un precompilado específico de ARMv7, si hay cualquier rastro de un Node que
no sea v22 en el registro, o si falla algún paso, se rechaza de forma explícita con salida distinta de cero.

## 4. Qué cambia esta rama

**Ejecutar la CLI no requiere ningún cambio de código** (el resultado en hardware es la prueba). Los dos
cambios siguientes solo evitan que se bloqueen «compilar desde el código fuente en armv7» y «un helper
nativo para armv7, si alguien lo compila»; ambos llevan el motivo en un comentario:

| Archivo | Cambio | Por qué |
| --- | --- | --- |
| `packages/tui/native/linux/build.sh` | para `armv7l`/`armv6l` imprime un aviso explícito y **sale con 0** (sin compilar) | el `case` original solo conocía `x86_64`/`aarch64` y salía con `exit 1` en todo lo demás, así que `npm run build` fallaba en una Pi 2. ARMv7 no tiene precompilado y el cargador nunca lo pide, así que omitir explícitamente es correcto donde «fallar todo el workspace» no lo es |
| `packages/tui/src/native-platform.ts` | la comprobación de arquitectura del cargador también acepta `arm` | para que quien **compile localmente** un helper ARMv7 pueda usarlo; sin helper el comportamiento no cambia (el `require` falla y la función devuelve `undefined`). Nota: el paquete npm trae JS ya compilado, así que el cambio solo surte efecto tras **recompilar** |

Ninguno de los dos afecta al comportamiento en x64/arm64.

## 5. Revertir

```sh
# quitar solo la parte de pi (~/.local puede compartirse con otras herramientas, p. ej. hermes en la misma placa)
rm -rf ~/.local/lib/node_modules/@earendil-works ~/.local/bin/pi
rm -rf ~/opt/node22 ~/opt/node-v22.23.2-linux-armv7l
```

## 6. Reproducir esta verificación

```sh
scripts/pi2-armv7/selftest.sh                                   # autoprueba (en el PC, sin tocar la placa)
scripts/pi2-armv7/pi2-pi-agent.sh all                            # probe → install → verify
scripts/pi2-armv7/pi2-pi-agent.sh verify docs/armv7-pi2b-verification.md
```

## 7. Notas y errores que atrapó este trabajo

- **Los dos errores reales de la instalación los detectaron las comprobaciones, no se descubrieron
  después**: el tarball oficial de Node se descomprime en un directorio que conserva el prefijo `v`
  (`node-v22.23.2-linux-armv7l`, que al principio omití); y mi primer criterio de aceptación decía
  «`node_modules` no debe contener ningún `.node`», lo cual es incorrecto: el paquete incluye
  legítimamente precompilados de otras plataformas. El invariante correcto es «**no existe un
  precompilado específico de ARMv7** *y* la CLI arranca».
- **Los metadatos del paquete 1.4.0 se revalidaron**: sigue sin restricción `os`/`cpu` y `pi-tui` sigue
  incluyendo exactamente seis precompilados (x64/arm64 para darwin/linux/win32), sin `linux-arm`.
- **La sincronización con upstream no toca el trabajo de ARMv7**: tras fusionar upstream `fbad9bea7`
  (157 commits, v1.3.0 → 1.4.0), los archivos del delta de ARMv7 (12 documentos, 4 scripts, el apartado
  del README y los dos cambios de código) son idénticos byte a byte. Lo único que upstream modificó en
  este ciclo es `.gitignore` (añade `.pi/settings.json`), y la línea `scripts/pi2-armv7/cache/` del fork
  se conserva.

## 8. Turnos de modelo locales a la placa (verificado en hardware real, 2026-10-01)

pi 0.99.2 completó turnos reales en una Raspberry Pi 2 Model B con **el modelo y el servidor ejecutándose
en la propia placa** - sin PC y sin API externa:

- **Compilación cruzada de `llama-server`** cuando la placa no tiene cmake y el host no tiene toolchain
  cruzada: descargar los `.deb` armhf-cross de Ubuntu con `apt-get download` y descomprimirlos en `$HOME`
  con `dpkg -x` (sin sudo). El ensamblador necesita
  `LD_LIBRARY_PATH=<prefix>/usr/lib/x86_64-linux-gnu` (ahí queda `libbfd-2.38-armhf.so`) y el enlazado
  necesita `--sysroot=<prefix>` más `-static-libstdc++ -static-libgcc`. Artefacto medido: 13.5 MB; en la
  placa `llama-server --version` informa `0.3.0-dev (build 10734)`.
- **Ejecutarlo en modo router**: `llama-server --models-preset <ini>`. El preset es obligatorio (los
  modelos reportan `source=preset`); con `--models-dir` reportan `source=models_dir` y
  `modelIsSelectable()` de pi los filtra (síntoma: `/models` los lista pero pi dice "Unknown provider").
- **Declara el proveedor y los modelos en `~/.pi/agent/models.json`, con `contextWindow` mayor que
  prompt + salida máxima + 4096**: `clampMaxTokensToContext()` calcula
  `contextWindow - prompt estimado - 4096` y aplica suelo 1, así que una ventana pequeña hace que pi
  envíe `max_completion_tokens: 1` y el modelo pare tras un token con `finish_reason=length`. Valores
  medidos: 8192 declarado, 512 de salida máxima, `ctx-size` del router también 8192 (q8_0 KV es lo que
  permite 8K en 921 MiB).
- **Otras dos trampas medidas**: la URL guardada en `~/.pi/agent/auth.json` **tiene prioridad** sobre la
  variable `LLAMA_BASE_URL`; y pi consume stdin cuando no es un TTY, así que en remoto hay que usar
  `pi ... < /dev/null`.
- **Mediciones** (Pi 2B, `-t 4`, 8K ctx, q8_0 KV): 270M Q4 - prompt 10.95 tok/s, generación 2.76 tok/s,
  46 s por turno; 0.5B Q4 - 77 s el primer turno (`stopReason: stop`), 16 s en caliente. RSS del hijo
  llama-server 530 MiB, 636 MiB libres en la placa.
- **Turnos locales con 1.5.2 (2026-11-16)**: se instaló en un prefijo y HOME temporales; la instalación
  global 1.5.0 existente no se modificó. Con el router llama.cpp local, Qwen2.5-0.5B Q4, contexto de 8K,
  `maxTokens: 64` y un `models.json` aislado, usando `--no-tools --no-session`: la petición en frío tardó
  52 s y devolvió `OK.`; la caliente tardó 10 s y devolvió `no reply.`; ambas terminaron con `rc=0` y
  `stopReason: stop`. Quedaban unos 675 MiB de RAM disponibles. Se usó una configuración estática de
  endpoint local compatible con OpenAI, no el descubrimiento dinámico de llama.cpp; se valida la ruta
  petición/respuesta, no el uso de herramientas ni la calidad. Se borraron los temporales y se detuvo el servidor.
- **Turno local con 1.5.0 (2026-11-04)**: con `-nt`, un system prompt corto y `maxTokens: 64`, el turno
  en frío tardó 95,5 s (llamada al modelo 84,8 s) y el caliente 8,36 s (1,83 s), salida `OK`,
  `stopReason: stop`. Con el **conjunto de herramientas por defecto** (prompt de 1.326 tokens, tope de
  512) no terminó en 330 s; el turno en frío de 1.4.0 midió 638 s, así que es cuello de botella de
  prefill, no una regresión de 1.5.0. En un Pi 2B use `-nt` / lista de herramientas y un `maxTokens` bajo.
- Nota: lo verificado es la **tubería**; no dice nada sobre la exactitud factual de un modelo pequeño
  (las respuestas del 0.5B fueron incorrectas y no se oculta).
