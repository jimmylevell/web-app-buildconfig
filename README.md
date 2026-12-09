# web-app-buildconfig

Startprojekt für **Auftrag 6.5: OpenShift BuildConfig & ImageStream**.
Die Aufgabenstellung finden Sie in [AUFTRAG.html](AUFTRAG.html).

Das Projekt entspricht dem Stand nach Auftrag 6.3: eine statische HTML-Seite in einem
`nginx-unprivileged` Container, deployt mit Deployment, Service und Route.

## Struktur

| Pfad | Inhalt |
| :--- | :--- |
| `app/web/index.html` | Die HTML-Seite |
| `dockerfiles/Dockerfile.web.openshift` | Dockerfile aus 6.3 (nur noch für den lokalen Test mit Docker) |
| `openshift/030-Deployment.yml` | Deployment – zieht das Image heute noch von ghcr.io |
| `openshift/040-Service.yml` | Service auf Port 8080 |
| `openshift/050-Route.yml` | HTTPS-Route (edge) |

Die Nummern `010` und `020` sind noch frei – dort kommen in diesem Auftrag
der **ImageStream** und die **BuildConfig** hin.

## Befehle

```bash
# Alle Ressourcen anlegen (Reihenfolge nach Dateiname)
oc apply -f openshift

# Alles wieder löschen
oc delete all --selector=app=web-app
```
