# Reel semanal con Buzzy (video IA + voz + música) — UDEP Connect

Juan pidió: **1 vez por semana se crea contenido con Buzzy y se sube**. Ejemplo aprobado por Juan:
`reels/2026-11-21-administracion-buzzy.mp4` con su spec `contenido/2026-11-21-reel-administracion-buzzy.json`.

## Límites de créditos (obligatorios)
- Tope de Juan: **2,000 créditos de Buzzy al mes** (de 3,600). No se puede consultar el saldo desde la API.
- Por eso: **1 Reel con Buzzy por semana, máximo 5 por mes**. Por Reel: 1 imagen de referencia + máximo 4 clips de video de 6 s
  + 1 voz + 1 música. Máximo 1 reintento por clip que salga mal. Nunca generar variantes "por si acaso".
- Anotar en `BUZZY_USO.md` cada generación (fecha, tipo, modelo, duración) para llevar la cuenta.

## Qué publicación se hace con Buzzy
- La primera publicación tipo **Reel** de la semana que se está produciendo (según PLAN.md). Las demás siguen con `tools/gen.py`.
- Cuenta dentro de las 20 publicaciones del mes (no es adicional).

## Paso a paso
1. `load_workflow` no es necesario. Usa el proyecto de Buzzy existente o crea uno con `create_project` ("UDEP Connect - Reels <mes>").
2. **Personaje**: `generate_image` modelo `Nano Banana 2`, resolución `2K`, aspecto `9:16`. Persona mexicana realista acorde al
   público del programa (adulto que trabaja, mamá/papá, docente, profesionista). Ropa azul marino y acentos naranjas en el
   ambiente. Pide siempre: "No text, no logos, no words anywhere" y equipos **sin marca** ("unbranded laptop/phone").
3. **Clips**: `generate_video` modelo `dreamina-seedance-2-0-fast-260128`, `720p`, `9:16`, duración `6`, con la imagen de
   referencia en `image_urls`. 3 escenas: (a) el problema/sueño, (b) estudiando en línea (celular/laptop, libreta — a Juan le
   gustan las escenas de estudio con libreta y celular, que duren más), (c) el logro. Si una escena debe durar más, genera una
   continuación usando el último cuadro del clip como imagen (publícalo en `buzzy_refs/` del repo y usa la URL raw con el hash
   del commit, no `main`, porque `main` tarda en actualizarse).
4. **Voz**: `generate_audio` modelo `eleven_multilingual_v2`, modo `text_to_speech`, provider `elevenlabs`,
   voz **Diana** `KUvfKweuqSul0lbDIZUB` (acento mexicano neutro). Guion de ~22 s: gancho, programa "cien por ciento en línea con
   UDEP Connect", beneficio, "El costo normal es de ... pesos al mes... pero con Beca UDEP pagas solo ..., y tu inscripción es
   gratis", "Pide informes por WhatsApp". Precios en palabras.
5. **Música**: `generate_audio` modelo `music_v2`, modo `music`, provider `elevenlabs`, 30 s, instrumental, optimista.
6. Descarga todo con curl a `/home/claude/buzzy/<slug>/`. Mide pausas de la voz con
   `ffmpeg -i voz.mp3 -af silencedetect=noise=-35dB:d=0.25 -f null -` para sincronizar textos.
7. Escribe la spec `contenido/<fecha>-reel-<tema>-buzzy.json` (copia el formato del ejemplo): segmentos de clips con textos
   cortos sincronizados + tarjeta `precio` (5.4 s) + tarjeta `cierre` (4.6 s). Total 25–30 s.
   - `"banda": true` (franja azul inferior) cuando en el video aparezcan objetos con posibles logos (laptops, celulares por detrás).
   - En escenas donde la franja taparía lo importante (libreta, celular), usa `"banda": false` en ese segmento y textos con `"y": 520`.
8. Revisa antes de renderizar: `python3 tools/buzzy_reel.py <spec> --preview 1,4,8,12,16,20,25` y ABRE los cuadros con Read.
   Busca: **logos de terceros** (Apple, Samsung, etc.), letras deformes que haya dibujado la IA, caras que cambien entre escenas,
   textos cortados o encimados, logo de UDEP ilegible. Corrige y vuelve a revisar.
9. Renderiza: `python3 tools/buzzy_reel.py <spec>` → `reels/<...>-buzzy.mp4`. Verifica duración y que tenga audio.
10. Commit + push; programa en Metricool como Reel con `instagramData: {"type":"REEL","showReelOnFeed":true,"isAiGenerated":true}`
    (obligatorio marcarlo como hecho con IA). Usa la URL raw con hash de commit.

## Reglas de contenido (además del README)
- Personas IA: nunca presentarlas como alumnos o egresados reales, ni poner testimonios o nombres.
- Precios, datos y textos SIEMPRE los pone `buzzy_reel.py` encima (nunca pedir a la IA que escriba texto en el video).
