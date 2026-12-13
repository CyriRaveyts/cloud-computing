# Storingsmelder

Storingsmelder is een applicatie waarmee gebruikers storingen kunnen melden en bekijken. De applicatie draait op Kubernetes en gebruikt PostgreSQL als database.

## Vereisten

- Docker Desktop met een draaiend Kubernetes-cluster.
- kubectl.
- Internetverbinding om de Docker-image te downloaden.

## Installatie

### 1. Download het project

```powershell
git clone https://github.com/cyriraveyts/cloud-computing.git
cd cloud-computing
```

### 2. Maak een namespace

```powershell
kubectl create namespace proef
```

### 3. Start de applicatie en database

```powershell
kubectl apply -f k8s/ -n proef
```

### 4. Controleer de Pods

```powershell
kubectl get pods -n proef
```

Wacht tot de twee applicatie-Pods en de database-Pod draaien.

### 5. Open de applicatie

```powershell
kubectl port-forward service/storingsmelder 8000:80 -n proef
```

Open daarna in je browser:

http://localhost:8000

### 6. Stop de applicatie

Stop de port-forward met Ctrl+C.

Verwijder daarna de namespace met:

```powershell
kubectl delete namespace proef
```

## Docker-image

De applicatie gebruikt deze publieke image:

`ghcr.io/cyriraveyts/storingsmelder:1.0`

## Gebruikte technologieën

- Kubernetes
- Docker
- PostgreSQL
- Python
- GitHub Container Registry

---

## Wat er in deze repo zit

```
app.py              de applicatie
requirements.txt    de pakketten die ze nodig heeft
templates/          de HTML van de webpagina
```

## Wat er bewust niet in zit

Geen Dockerfile en geen compose-bestand. Die schrijf je zelf, dat is precies
wat je in dit vak leert.

---

## Wat de applicatie nodig heeft

| | |
|---|---|
| Python | 3.11 of hoger |
| Pakketten | staan in `requirements.txt` |
| Poort | 8000, tenzij je `PORT` anders instelt |

## Instellingen

Alles wordt geregeld met environment variables. Er staat niets vast in de code,
en er is geen configuratiebestand dat je moet aanpassen.

| Variabele | Standaard | Wat het doet |
|---|---|---|
| `DATABASE_URL` | leeg | Leeg betekent opslaan in een SQLite-bestand. Vul je hier een PostgreSQL-adres in, dan gebruikt de applicatie die database |
| `SQLITE_PAD` | `/data/storingen.db` | Waar het SQLite-bestand komt te staan |
| `APP_TITEL` | `Storingsmelder` | De titel bovenaan de pagina |
| `PORT` | `8000` | De poort waarop de applicatie luistert |

### Twee standen

De applicatie draait met of zonder aparte database.

**Zonder `DATABASE_URL`** schrijft ze naar een SQLite-bestand. Dat werkt meteen
en je hebt niets anders nodig. Let op waar dat bestand terechtkomt, want daar
kom je later op terug.

**Met `DATABASE_URL`** praat ze met PostgreSQL. Bijvoorbeeld:

```
DATABASE_URL=postgresql://storing:geheim@db:5432/storingen
```

Je hoeft de tabel niet zelf aan te maken. De applicatie doet dat bij het
opstarten als ze nog niet bestaat.

---

## Controleren of ze draait

Naast de gewone pagina is er een adres dat kort antwoordt of alles in orde is:

```
GET /health
```

Draait alles, dan krijg je `{"status": "ok", ...}` met code 200. Kan de
applicatie haar database niet bereiken, dan krijg je code 503. Dat adres komt
later in het semester nog van pas.

---

## Wat je er dit semester mee doet

| Blok | Wat je doet |
|---|---|
| Week 1 tot 4 | Je zet deze applicatie in een container en laat ze samen met een database draaien |
| Week 5 tot 9 | Je zet diezelfde applicatie op een Kubernetes-cluster en maakt ze bereikbaar in je browser |
| Week 10 tot 11 | Je laat een pipeline het image bouwen en klaarzetten |

Je begint dus nooit opnieuw. Elke opdracht bouwt verder op de vorige.

---

## Deze repo is van jou

Je hebt hem gemaakt vanaf het sjabloon, dus dit is jouw kopie. Werk erin, commit
elke les, en push. Indienen doe je met de link naar een commit. Hoe dat precies
gaat, staat in de opdrachtbundel op Toledo.
