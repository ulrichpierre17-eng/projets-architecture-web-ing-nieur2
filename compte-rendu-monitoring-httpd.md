# TP : Observer HTTP, du navigateur à Wireshark

**Étudiant :** Droh Sigbeu Ulruch, ESATIC | **Cours :** Architectures et applications web

**Environnement :** OS, XAMPP (Apache/PHP), navigateur, version de Wireshark : `[à relever]`

Pages de test : [`formulaire.php`](formulaire.php), [`redirige.php`](redirige.php).

---

## Partie 1 : navigateur (onglet Réseau, F12)

### Étape 1 : requête simple

| Élément | Valeur observée |
| --- | --- |
| Méthode | GET |
| URL complète | http://localhost/mondossier/formulaire.php |
| Code de statut | 200 OK |
| Version de HTTP | HTTP/1.1 |
| `Host` | localhost |
| `User-Agent` | `[à relever]` |
| `Content-Type` (réponse) | text/html; charset=UTF-8 |
| `Content-Length` | `[à relever]` |
| `Server` | `[à relever]` |
| Durée totale | `[à relever]` |

### Étapes 2 à 7

- **GET :** le nom saisi (« Ulruch ») apparaît dans l'URL : `formulaire.php?nom=Ulruch`. Les données sont dans l'URL et arrivent en PHP dans `$_GET`.
- **POST :** l'URL ne change pas, la méthode est `POST` et le nom est dans le corps de la requête (`nom=Ulruch`). `Content-Type` de la requête : `application/x-www-form-urlencoded`. Les données arrivent dans `$_POST`.
- **Erreur 404 :** `absent.php` renvoie le code **404 Not Found** et la page affiche « Not Found » : le fichier n'existe pas.
- **Redirection :** `redirige.php` renvoie un **302 Found** avec `Location: formulaire.php`. Le navigateur lit cet en-tête et fait automatiquement une 2e requête GET vers `formulaire.php`, qui répond 200. Il y a donc deux allers-retours pour une seule page affichée.
- **Cache :** avec le cache activé, le 2e chargement d'un fichier statique renvoie **304 Not Modified**. Le navigateur envoie `If-Modified-Since` et `If-None-Match`, et le serveur confirme que sa copie est à jour sans renvoyer le contenu.
- **Vrai site :** site testé, nombre de requêtes, volume transféré, temps de chargement : `[à relever]`. Versions de HTTP vues : `http/1.1`, `h2`, `h3` (HTTP/2 et 3 envoient plusieurs ressources en parallèle sur une connexion).

---

## Partie 2 : Wireshark

Wireshark (avec Npcap et l'option *Support loopback traffic* sous Windows) capture et décode les paquets d'une interface réseau. On ne capture que sur sa propre machine.

---

## Partie 3 : analyse Wireshark

Interface : boucle locale (*Adapter for loopback traffic capture* sous Windows, *Loopback: lo* sous Linux). Filtre de capture : `tcp port 80`. Filtre d'affichage `http` : il reste la requête `GET /mondossier/formulaire.php` et la réponse `HTTP/1.1 200 OK`.

![Filtre http](screenshots/wireshark-filtre-http.png)

### Lecture des couches

| Couche | Ligne dans Wireshark | Information |
| --- | --- | --- |
| Accès réseau | Null/Loopback (ou Ethernet II sous Linux) | Trame de la boucle locale |
| Internet | Internet Protocol | Source 127.0.0.1, destination 127.0.0.1 |
| Transport | Transmission Control Protocol | Port source : `[à relever]` (port éphémère), port destination : 80 |
| Application | Hypertext Transfer Protocol | GET, `/mondossier/formulaire.php`, en-têtes `Host`, `User-Agent`... |

Chaque couche ajoute son en-tête autour de celle du dessus : HTTP est dans TCP, dans IP, dans la trame.

### Connexion TCP (filtre `tcp.port == 80`)

On voit `[SYN]`, `[SYN, ACK]`, `[ACK]` avant la requête HTTP, puis `[FIN, ACK]` à la fermeture.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur (port 80)
    C->>S: [SYN]
    S-->>C: [SYN, ACK]
    C->>S: [ACK]
    C->>S: GET /mondossier/formulaire.php
    S-->>C: HTTP/1.1 200 OK
    C->>S: [FIN, ACK]
    S-->>C: [FIN, ACK]
```

```
Client                         Serveur
  |-- [SYN] ------------------>|
  |<-- [SYN, ACK] -------------|
  |-- [ACK] ------------------>|
  |-- GET formulaire.php ----->|
  |<-- 200 OK + HTML ----------|
  |-- [FIN, ACK] ------------->|
  |<-- [FIN, ACK] -------------|
```

### Flux TCP

![Flux TCP](screenshots/flux-tcp.png)

Le flux contient les mêmes informations que l'onglet Réseau (requête, en-têtes, réponse, HTML), en texte brut et tel qu'il a circulé.

### Formulaire POST

Avec le filtre `http.request.method == "POST"`, la section *HTML Form URL Encoded* montre `nom=Ulruch` **en clair** : sans HTTPS, n'importe qui qui capture le trafic peut lire un mot de passe.

![POST](screenshots/wireshark-post.png)

### DNS

`nslookup www.wikipedia.org` : Wireshark montre une requête *Standard query A* pour `www.wikipedia.org` et une réponse qui contient l'adresse IP : `[à relever]` (identique à celle de `nslookup`).

### HTTPS

Avec le filtre `tls`, le *Client Hello* montre le nom du site (*Server Name Indication*) : `fr.wikipedia.org`. Les paquets *Application Data* sont illisibles : ni URL, ni en-têtes, ni données ne sont visibles.

Capture enregistrée dans `captures/tp2-http.pcapng`.

---

## Partie 4 : Git

```bash
git add formulaire.php redirige.php captures/tp2-http.pcapng compte-rendu-monitoring-httpd.md
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
```

---

## Questions

**1. Pourquoi HTTP est-il sans état ?** Chaque requête est indépendante : le serveur ne garde pas de mémoire des précédentes. Il reconnaît un visiteur grâce aux **cookies** (identifiant de session `PHPSESSID` renvoyé à chaque requête), aux sessions côté serveur ou aux jetons dans un en-tête (`Authorization`).

**2. Où sont les données en GET et en POST ?** En GET, dans l'**URL** (`?nom=...`) : visibles dans l'historique et les journaux. En POST, dans le **corps** de la requête. Aucune des deux n'est sûre sans HTTPS : le corps POST est lisible dans Wireshark.

**3. Que contient la réponse à `HEAD` ?** Seulement la ligne de statut et les en-têtes (`Content-Type`, `Content-Length`, `Server`...), **sans corps**. Commande : `curl -I http://localhost/mondossier/formulaire.php`. Résultat :

```
[à relever : coller la sortie de curl -I]
```

**4. Combien de paquets pour ouvrir une connexion TCP ?** Trois : `[SYN]` (le client demande l'ouverture), `[SYN, ACK]` (le serveur accepte), `[ACK]` (le client confirme). Ils synchronisent les numéros de séquence des deux côtés.

**5. Que montre Wireshark pour HTTPS ?** *Visible :* adresses IP, ports, nom du site (SNI), paramètres TLS, taille et volume des paquets. *Caché :* l'URL complète, les en-têtes, le corps des pages et des formulaires.

---

## Conclusion

Le navigateur montre les échanges HTTP déjà décodés ; Wireshark montre les paquets réels, couche par couche. En HTTP, les données circulent en clair, ce qui justifie l'usage de HTTPS.
