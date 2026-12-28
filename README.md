<p align="center"><img src="docs/logo.svg" width="112" alt=""></p>
<h1 align="center">YT Limpio</h1>
<p align="center">YouTube en el iPhone, sin anuncios y sin Shorts.</p>
<p align="center">
  <a href="#instalar"><b>Instalar</b></a> ·
  <a href="#qué-hace">Qué hace</a> ·
  <a href="#cambiarlo-a-tu-gusto">Cambiarlo a tu gusto</a> ·
  <a href="#lo-que-hay-que-saber">Lo que hay que saber</a>
</p>

<p align="center"><img src="docs/cover.webp" alt="Un limpiacristales deja limpia la pantalla de un móvil y se lleva pegatinas y confeti"></p>

> **In English:** YouTube on the iPhone without ads or Shorts. A small app around the mobile site, built in the cloud by GitHub Actions, so no Mac is needed.

## Antes y después

<p align="center"><img src="docs/antes-despues.webp" alt="La misma página en dos móviles: en el de la derecha desaparecen el anuncio, la fila de Shorts y su pestaña"></p>
<p align="center"><sub>Una página de prueba con vídeos inventados y el filtro de la app funcionando de verdad.</sub></p>

Es una app pequeña, con su icono y a pantalla completa, que abre la web de YouTube y la limpia antes de que arranque el reproductor. La compila GitHub, así que no te hace falta un Mac.

## Qué hace

- **Quita los anuncios** de los vídeos antes de que el reproductor los vea. Si alguno se cuela, lo silencia, lo acelera y lo salta en cuanto se puede.
- **Quita los Shorts** del inicio, de la búsqueda y de la barra de abajo. Si te mandan uno, se abre como un vídeo normal.
- **Retira el aviso de «usas un bloqueador»** y sigue con el vídeo, sin pulsar nada en tu nombre.
- **Bloquea rastreadores** de terceros.

## Instalar

Necesitas un PC con Windows, un cable y tu Apple ID.

**1. Descarga la app.** En la pestaña [Actions](https://github.com/VortexJer/ytlimpio/actions), abre la última ejecución en verde y baja `YTLimpio-ipa` de **Artifacts** (hay que haber iniciado sesión en GitHub). Dentro del ZIP está `YTLimpio.ipa`.

**2. Pásala al iPhone.**

1. Instala [Sideloadly](https://sideloadly.io) y, si no lo tienes, Apple Devices o iTunes.
2. Conecta el iPhone y pulsa **Confiar** en el teléfono.
3. Arrastra `YTLimpio.ipa` a Sideloadly, escribe tu Apple ID y pulsa **Start**. Si usas verificación en dos pasos, crea una [contraseña específica de app](https://account.apple.com).
4. En el iPhone: **Ajustes → General → VPN y gestión de dispositivos** → tu Apple ID → **Confiar**.

**3. Repítelo cada semana.** Con una cuenta gratuita, Apple hace caducar estas apps a los 7 días. [AltStore](https://altstore.io) la renueva sola por wifi mientras tengas el PC encendido.

## Si algo falla

- **La app ya no se abre.** Han pasado los 7 días: vuelve a instalarla con Sideloadly.
- **Sideloadly rechaza tu contraseña.** Con verificación en dos pasos necesitas una contraseña específica de app.
- **«No se ha podido instalar».** La cuenta gratuita solo admite tres apps de este tipo; quita una.
- **Vuelve a salir algún anuncio.** YouTube habrá cambiado algo. Baja la última versión de [Actions](https://github.com/VortexJer/ytlimpio/actions) y, si sigue, abre un *issue*.
- **«Desarrollador no fiable».** Falta el paso 4: confiar en tu Apple ID en Ajustes.

## Cambiarlo a tu gusto

| Quieres… | Cambia |
|---|---|
| volver a ver los Shorts | `QUITAR_SHORTS = false` en `ytlimpio.user.js` |
| la web de escritorio | `m.youtube.com` por `www.youtube.com` en `App/YouTubeViewController.swift` |
| otro nombre | `CFBundleDisplayName` en `App/Info.plist` |

En tu propia copia (*fork*), cada cambio que subes compila una app nueva.

**¿Prefieres no instalar nada?** `ytlimpio.user.js` funciona también en Safari, con la app gratuita Userscripts.

## Lo que hay que saber

- El sonido con la pantalla apagada funciona a veces: Apple no lo garantiza en este tipo de apps.
- No descarga vídeos, y no hay versión para CarPlay ni Apple Watch.
- Una cuenta gratuita de Apple admite tres apps instaladas así a la vez.
- Quitar los anuncios va contra los términos de YouTube. Es decisión tuya.

## Pruebas

```bash
node test_poda.js      # quitar anuncios de los datos
node test_shorts.js    # quitar Shorts
```
