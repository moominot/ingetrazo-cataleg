# Catàleg d'extensions d'IngeTrazo (moominot)

**Web de les extensions:** <https://moominot.github.io/extensions-ingetrazo/>

**Aquí hi trobaràs les noves extensions i versions abans que es publiquin al
gestor d'extensions d'IngeTrazo.** El catàleg oficial les ha de revisar, i això
pot trigar uns dies. Aquí hi són sense aquesta revisió: són codi Python amb el
mateix accés al teu ordinador que IngeTrazo, instal·la-les només si hi
confies.

| Extensió | Codi |
|---|---|
| Render Studio | https://github.com/moominot/ingetrazo-render-studio |
| Render Studio Library | https://github.com/moominot/ingetrazo-asset-library |
| Render Studio Library: mobles d'IKEA (no oficial) | https://github.com/moominot/ingetrazo-ikea |
| Render Studio Library: objectes BIM (no oficial) | https://github.com/moominot/ingetrazo-bim-finder |
| LivePath | https://github.com/moominot/ingetrazo-livepath |
| CTE Escales i rampes | https://github.com/moominot/ingetrazo-cte |
| Plant Studio | https://github.com/moominot/ingetrazo-plant-studio |
| Render Studio 360 Tour | https://github.com/moominot/ingetrazo-render-studio-tour |

Els mòduls d'**IKEA** i d'**objectes BIM** (BIMobject) són opcionals i només són
en aquest catàleg. No són oficials ni tenen cap relació amb aquestes empreses, i
no inclouen cap model: cada usuari els baixa sota les condicions d'ús de cada
web. El primer cop surt un avís que cal acceptar.

**Retirades:** «Components dinàmics: opcions i fórmules» i «Components
paramètrics des de .skp» ja no són en aquest catàleg, perquè IngeTrazo 0.6.6 ja
ho fa sense cap extensió. Si tens una versió anterior, en trobaràs els ZIP a les
publicacions: [dc_tools 0.3.9](https://github.com/moominot/ingetrazo-skp-dc-import/releases/tag/dc_tools-v0.3.9)
i [skp_dc_import 0.9.0](https://github.com/moominot/ingetrazo-skp-dc-import/releases/tag/skp_dc_import-v0.9.0)
(s'instal·len [a mà](#b-a-mà), amb el ZIP de la publicació).

## Instal·lació

Quina de les dues maneres has de fer servir depèn de si l'extensió ja surt al
catàleg oficial:

| L'extensió… | Instal·lació |
|---|---|
| encara **no** és al catàleg oficial | [Amb el gestor](#a-amb-el-gestor), afegint aquest catàleg |
| **ja hi és**, però aquí n'hi ha una versió més nova | [A mà](#b-a-mà), amb el ZIP |

El motiu és una limitació del gestor: si una extensió ja surt al catàleg
oficial, ignora la d'un catàleg afegit, encara que sigui més nova.

A 22 de desembre de 2026, Render Studio, Render Studio Library i Render Studio
360 Tour ja són al catàleg oficial (per tenir-ne una versió avançada, cal la
instal·lació a mà), i LivePath, CTE Escales i rampes i Plant Studio encara no
(s'instal·len amb el gestor). Els
mòduls d'IKEA i d'objectes BIM també s'instal·len amb el gestor.

### A. Amb el gestor

Cal IngeTrazo 0.6.3 o posterior. El catàleg només s'afegeix una vegada.

1. Obre **Extensions ▸ Gestiona les extensions…**
2. Prem **Sources…** i després **Add catalog URL**.
3. Enganxa aquesta adreça i confirma:

   ```
   https://raw.githubusercontent.com/moominot/ingetrazo-cataleg/main/online/catalog.json
   ```

4. Instal·la l'extensió des de la llista i reinicia IngeTrazo.

També pots clonar o descarregar aquest repositori i afegir-ne la carpeta amb
**Add local folder**. En aquest cas, per veure les novetats has d'actualitzar
la còpia.

### B. A mà

1. Descarrega el ZIP de l'extensió de la carpeta [`paquets/`](paquets/) (obre
   el fitxer i prem *Download raw file*).
2. Si ja tens l'extensió instal·lada, desinstal·la-la des del gestor.
3. Tanca IngeTrazo.
4. Obre la carpeta d'extensions (també s'hi arriba des d'IngeTrazo amb
   **Obre la carpeta d'extensions**, abans de tancar-lo):
   - Windows: `%APPDATA%\ingetrazo\plugins`
   - Linux i macOS: `~/.local/share/ingetrazo/plugins`
5. Descomprimeix-hi el ZIP. Ha de quedar, per exemple,
   `plugins/render_studio/__init__.py`, sense cap carpeta intermèdia.
6. Obre IngeTrazo.

El gestor la mostrarà com a «Instal·lada a mà» i no l'actualitzarà sol. Per a
una altra versió avançada, tanca IngeTrazo, esborra la carpeta de l'extensió i
repeteix els passos. Per tornar a la versió oficial quan ja s'hagi publicat,
fes servir el gestor per substituir la còpia instal·lada a mà.

## Estructura

- `fitxes/<id>.toml`: les dades de cada extensió (l'única cosa que s'edita).
- `paquets/`: els ZIP exactes de cada publicació.
- `catalog.json`: catàleg per a la carpeta local (rutes relatives).
- `online/catalog.json`: catàleg per URL (adreces https).

## Publicar una versió nova

Canvia `version`, `download` i `sha256` a la fitxa i executa
(Python 3.11 o posterior):

    python tools/construeix.py

Cada extensió manté la seva llicència (GPL-3.0-or-later).
