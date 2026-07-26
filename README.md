# Toolkit Generationele Vermogensoverdracht

Complete digitale toolkit voor de financieel adviseur als **regisseur van
generationele vermogensoverdracht** — DFO, dienstverlening voor financiële
ondernemers.

Alle tools zijn standalone HTML-bestanden: geen installatie, geen build-step,
geen externe koppelingen. Openen in de browser volstaat.

## Inhoud

| Bestand | Omschrijving |
|---|---|
| `index.html` | Landingspagina met alle onderdelen |
| `regietool.html` | RegieTool: compleet werkdossier (13 tabbladen) met gezinstekening, registers, VermogensoverdrachtScan©, signalering en opslaan/inladen (.json) |
| `handleiding.html` | Handleiding bij de RegieTool, printbaar als A4 |
| `gezinssituatie.html` | Losse gezinstool mét automatisch genogram (SVG-download) |
| `gezinssituatie-eenvoudig.html` | Losse gezinstool zonder tekening |
| `handouts.html` | Negen printbare workshop-hand-outs en werkbladen |
| `presentatie/Workshop_Generationele_Vermogensoverdracht_COMPLEET.pptx` | Volledige workshoppresentatie, 50 slides met docentnotes |
| `presentatie/Aanvullende_slides_workshop.pptx` | De tien aanvullende slides als los bestand |

## Publiceren met GitHub Pages

1. Maak op github.com een nieuwe **public** repository, bijv. `regietool-vermogensoverdracht`.
2. Upload de volledige inhoud van deze map (klik *uploading an existing file*, sleep alles erin, *Commit changes*). Upload de map `presentatie` apart of gebruik *Add file → Upload files* binnen die map.
3. Ga naar **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, map `/ (root)` → **Save**.
4. Na 1–2 minuten staat alles live op `https://<gebruikersnaam>.github.io/regietool-vermogensoverdracht/`.

Updaten: het gewijzigde bestand opnieuw uploaden (*Commit changes*); de URL's blijven gelijk.

## Embedden in Google Sites

*Invoegen → Insluiten → Via URL* met de Pages-URL van het gewenste onderdeel,
bijv. `…/regietool.html`. Printen en downloads (.json, .ics, SVG) werken binnen
het iframe.

## Privacy

De tools slaan **niets** online of in de browser op. Dossiers bewaart de
gebruiker zelf als .json-bestand; die bestanden en de prints bevatten
klantgegevens en horen in de beveiligde dossieromgeving van het kantoor —
niet in deze repository.

## Disclaimer

Deze toolkit ondersteunt het signaleren, inventariseren, agenderen en
regisseren van generationele vermogensoverdracht en vormt geen juridisch,
notarieel of fiscaal advies en geen concreet financieel advies in de zin van
de Wft. Bedragen, vrijstellingen en vormgeving: notaris, estate planner of
fiscalist.

© DFO — dienstverlening voor financiële ondernemers.
