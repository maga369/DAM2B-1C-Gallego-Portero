# Pràctica 1C — Contactes (DAM2B)

Aplicació nativa per a Android desenvolupada en Kotlin que mostra una agenda de contactes obtinguts d'una API REST pública (amb suport per a funcionament sense connexió) i permet interactuar amb cada contacte mitjançant intents implícits del sistema.

## Funcionalitats principals

* **Càrrega de dades en segon pla:** Descàrrega dels contactes des de `jsonplaceholder.typicode.com/users` mitjançant `HttpURLConnection`, un fil `Thread` secundari i retorn al fil principal amb `Handler`.
* **Mode fora de línia (Fallback):** Si no hi ha connexió a internet, l'aplicació carrega automàticament les dades locals de `assets/contactes.json` i mostra un avís visual a l'usuari.
* **Llista i cerca en temps real:** Visualització amb `RecyclerView`, inicials en monograma, gestió de contactes favorits i filtratge instantani per nom, ciutat o correu electrònic.
* **Pantalla de detall i 6 intents implícits:**
  1. **Trucar** (`Intent.ACTION_DIAL`)
  2. **Escriure correu** (`Intent.ACTION_SENDTO`)
  3. **Veure ubicació al mapa** (`Intent.ACTION_VIEW` amb esquema `geo:`)
  4. **Obrir pàgina web** (`Intent.ACTION_VIEW` amb esquema `https://`)
  5. **Programar alarma** (`AlarmClock.ACTION_SET_ALARM` amb el permís `SET_ALARM`)
  6. **Seleccionar foto de la galeria** (`Intent.ACTION_OPEN_DOCUMENT` amb persistència de permisos)
* **Notificacions i permisos:** Creació d'un canal de notificacions i sol·licitud del permís `POST_NOTIFICATIONS` en temps d'execució (Android 13+).
* **Adaptabilitat:** Suport per a idiomes (català, castellà i anglès), tema clar/fosc i gestió de marges de sistema (*edge-to-edge*).

## Requisits i execució

* **IDE:** Android Studio (versió recent amb suport per a Kotlin).
* **SDK mínim:** API 24 (Android 7.0) — **SDK objectiu:** API 35 (Android 15).
* **Instruccions:**
  1. Clona el repositori i obre el projecte a Android Studio.
  2. Espera que finalitzi la sincronització de Gradle.
  3. Executa l'aplicació (`Run ▶`) en un emulador o dispositiu físic (es recomana un emulador amb Google Play Services per provar el mapa i el correu).

## Estructura del projecte

```text
app/src/main/
├── AndroidManifest.xml               # Permisos (INTERNET, POST_NOTIFICATIONS, SET_ALARM) i activitats
├── assets/
│   └── contactes.json                  # Dades de còpia de seguretat sense connexió
├── java/cat/institut/dam/contactes/
│   ├── Contacte.kt                     # Model de dades i parseig JSON
│   ├── ContactesRepository.kt          # Singleton amb l'estat en memòria (llista, favorits, fotos)
│   ├── ContactesService.kt             # Descàrrega HTTP, lectura d'assets i descàrrega d'imatges
│   ├── ContacteAdapter.kt              # Adaptador del RecyclerView
│   ├── MainActivity.kt                 # Pantalla principal, cerca i gestió de permisos
│   ├── ContacteDetallActivity.kt       # Pantalla de detall i llançament d'intents implícits
│   ├── Notificacions.kt                # Gestió del canal i enviament de notificacions
│   └── Finestres.kt                    # Ajust d'insets de sistema (edge-to-edge)
└── res/
    └── layout/
        ├── activity_main.xml           # Disseny de la pantalla principal
        ├── item_contacte.xml           # Disseny de cada fila de la llista
        └── activity_detall.xml         # Disseny de la pantalla de detall
```

## Autor

* **Nom i cognoms:** [Marina Gallego Portero]
* **Cicle:** 2n DAM — Grup B (Curs 2025-2026)