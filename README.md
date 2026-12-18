# Grunnleggende synth (beta)

En interaktiv, selvstendig HTML-app for å lære grunnleggende subtractiv syntese — laget for bruk i klasserommet. **Vibecodet med Mistral (Vibe).**

⚠️ ** Dette er en beta.** Test gjerne, og kom med tilbakemeldinger!

## Prøv det nå

- **Direkte her på GitHub:** åpne [index.html](https://ketilpetil.github.io/grunnleggende-synth/) via GitHub Pages (aktiver Pages under Settings → Pages hvis lenken ikke virker ennå), eller
- last ned [`index.html`](index.html), lagre den lokalt og dobbeltklikk — appen kjører i alle moderne nettlesere, helt lokalt uten internett.

## Hva er dette?

En liten «analog-ish» synth (à la Juno) i én HTML-fil — ingen avhengigheter, kun Web Audio API:

- **3 oscillatorer** med Sine / Triangle / Saw / Square, hver med Vol, Tune (±1 oktave) og **PWM som fungerer på alle bølgeformer** — med levende bølge-graf per osc
- **ADSR** med grafisk envelope-visning
- **Filter** (Cutoff / Reso / Env) med grafisk filterkurve
- **LFO** (Rate / Depth, mål: Filter / Pitch / PWM) med egen On/Off — knottene og kurvene til målet beveger seg i takt
- **FX**: Drive, Delay (Time/Mix), Reverb
- **Pianoroll** (1–2 takter) med Play/Stop, tempo, tilfeldig mønster og ferdige lyddesign-presets
- **Tastatur** på skjermen + datamaskin-tastatur (`a`=C, `q`=C#, `s`=D …)

Målet er at elevene skal bli komfortable med blokkene oscillator → filter → forsterker (ADSR) + LFO + effekter, slik at overgangen til f.eks. **Vital** blir lett.

## Lisens

[MIT](LICENSE) — bruk det helt fritt, også kommersielt, i klasserommet og videre. Ingen garantier.
