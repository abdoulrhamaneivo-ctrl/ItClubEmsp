# LIVRE D'APPRENTISSAGE — Plateforme IT-CLUB EMSP

> Pour Ivo : comprendre comment ton site a été codé, pouvoir le refaire
> sans vibe-code, et résoudre les bugs tout seul.
> Français simple. Chaque chapitre = une brique réelle de TON projet,
> avec les vrais fichiers et numéros de ligne.

---

## Chapitre 0 — Comment utiliser ce livre

1. Lis les chapitres 1 à 4 dans l'ordre, devant ton code ouvert.
2. À chaque notion, ouvre le fichier cité et retrouve la ligne.
3. Fais les exercices du chapitre 7 (ils sont rangés du plus facile au plus dur).
4. Quand tu as un bug : applique la méthode du chapitre 6 au lieu de demander à l'IA.

**Ce qu'il te faut déjà :** HTML/CSS de base, un peu de JavaScript
(variables, fonctions, `fetch`), Python de base. Le reste est expliqué ici.

---

## Chapitre 1 — Vue d'ensemble : les 3 morceaux du site

Ton site = **3 programmes qui se parlent** :

```
┌──────────────┐   HTTP/JSON    ┌──────────────┐
│   FRONTEND   │  /api/v1/...   │   BACKEND    │
│ React + Vite │ ◄────────────► │ Django + DRF │
│ (ce que tu   │                │ (les données,│
│  vois)       │                │  les règles) │
└──────────────┘                └──────┬───────┘
                                       │ SQL
                                ┌──────▼───────┐
                                │  BASE SQLite │
                                │ (db.sqlite3) │
                                └──────────────┘
```

| Morceau | Dossier | Rôle | Où il tourne |
|---|---|---|---|
| Frontend | `frontend/` | Affiche les pages, envoie les clics | Vercel (`it-club-emsp.vercel.app`) |
| Backend | `backend/` | Stocke les données, vérifie qui a le droit | Render |
| Base | `backend/db.sqlite3` | Fichier qui contient les tables | Sur le serveur Render |

**Le contrat entre les deux s'appelle une API REST :**
le frontend envoie des requêtes HTTP (`GET /api/v1/cellules`),
le backend répond en JSON (une liste d'objets).
Si tu retiens une seule chose : **tout échange passe par `/api/v1/...`**.

Fichiers-pont à connaître :
- Côté front : `frontend/src/lib/api.js` (toutes les requêtes partent d'ici)
- Côté back : `backend/apps/api_urls.py` (toutes les routes arrivent ici)

---

## Chapitre 2 — Le backend Django (le garde-manger + le vigile)

Django = framework Python. DRF (Django REST Framework) = l'extension
qui transforme Django en API JSON. Les 4 couches à comprendre :

### 2.1 Les MODÈLES = les tables de la base (`models.py`)

Un modèle = une classe Python = une table SQL. Exemple réel,
`backend/apps/governance/models.py` (le Bureau et les cellules) :

- `MembreBureau` : poste, nom, mission, ordre d'affichage
- `Cellule` : slug, nom, couleur, description, image
- `Adhesion` / `Candidature` : qui veut rejoindre quoi

Autres fichiers modèles :
- `backend/apps/events/models.py` — événements, inscriptions, présences
- `backend/apps/comms/models.py` — actualités, messages du forum, sondages
- `backend/apps/accounts/models.py` — utilisateurs + rôles (`P1`…`P10`, `ADMIN`…)
- `backend/apps/notifications/models.py` — notifications
- `backend/apps/resources/models.py` — (presque vide : 1 ligne, les documents
  sont gérés ailleurs)

**Idée-clé :** quand tu veux un nouveau champ (ex. "slogan" d'une cellule),
c'est ici qu'il naît. Et Django exige ensuite une **migration**
(`manage.py makemigrations`) = le PV qui dit à la base "ajoute cette colonne".

### 2.2 Les SÉRIALISEURS = les traducteurs (`core_serializers.py`, 722 lignes)

La base parle Python/SQL, le frontend parle JSON.
Le sérialiseur traduit dans les deux sens ET filtre ce qu'on montre
(ex. : ne jamais envoyer le mot de passe — règle de sécurité `AGENTS.md`).

Retiens : **chaque modèle exposé a son sérialiseur**.

### 2.3 Les VUES / VIEWSETS = les guichets (`views_core.py` 910 lignes, `views_emails.py`)

Un ViewSet = un guichet qui offre gratuitement 5 opérations sur une table :
lister, voir un, créer, modifier, supprimer.
Exemple : `CelluleViewSet` répond à `/api/v1/cellules/`.

Détail qui t'a déjà fait un bug réel (dernier commit `b13825a`) :
`CelluleViewSet` sait retrouver une cellule **par slug OU par id**,
parce que le back-office utilise l'id et le site public le slug.
Deux clients, deux habitudes → le guichet parle les deux.

### 2.4 Les URLS = le plan du bâtiment (`apps/api_urls.py`)

Toutes les routes sont listées ici. Extrait réel :

```python
router.register('cellules', CelluleViewSet)   # → /api/v1/cellules/
router.register('bureau', BureauViewSet)      # → /api/v1/bureau/
router.register('actualites', ActualiteViewSet)
```

Règle apprise dans la douleur (commentaire dans le fichier) :
les routes spéciales (`.ics`, `.csv`) doivent être déclarées
**AVANT** le router, sinon DRF les confond avec un suffixe de format.

### 2.5 L'AUTH = le badge d'entrée (JWT)

1. Tu envoies email + mot de passe à `POST /api/v1/auth/token`
   (`backend/apps/auth_views.py` → `TokenAvecUserView`).
2. Le backend rend 2 jetons : `access` (valable 30 min) + `refresh` (7 jours),
   plus ton profil `{ nom, roles }`.
3. Le frontend colle `Authorization: Bearer <access>` sur chaque requête
   privée (fonction `authHeaders()` dans `api.js:63`).
4. Quand `access` expire → 401 → le frontend utilise `refresh` tout seul
   pour en redemander un (`refreshEnCours`, `api.js:91`).
   Sans ce mécanisme, tu serais déconnecté toutes les 30 minutes.

Les rôles (`P1`…`ADMIN`, `CHEF_CELLULE`) sont dans `user.roles`.
Le helper `hasRole(user, codes)` (`stores/auth.js:34`) décide
qui voit le back-office. **Jamais de `AllowAny` par facilité** (AGENTS.md).

### 2.6 Les TESTS = le filet (75 tests)

Avant de toucher au code : `cd backend && .venv/bin/python manage.py test apps`
doit être vert. Après chaque modif : on relance. Sinon on annule.
Les tests DRF utilisent `self.client.force_authenticate(user=...)`
(avec `self.`, pas `client.` seul — piège classique noté dans AGENTS.md).

---

## Chapitre 3 — Le frontend React (la vitrine)

React = on décrit l'écran avec des **composants** (fonctions qui
renvoient du HTML). Vite = l'outil qui construit le site.
MUI = la bibliothèque de boutons/cartes. framer-motion = les animations.

### 3.1 Les ROUTES = les pièces de la maison (`src/routes/AppRoutes.jsx`)

`BrowserRouter` + `Routes` : une URL = un assemblage de composants.

```jsx
<Route path="/" element={<Vitrine />} />           // accueil : tout le site vitrine
<Route path="/galerie" element={<><Navbar /><Galerie /></>} />
<Route path="/forum" element={<RequireAuth><><Navbar /><Forum /></></RequireAuth>} />
<Route path="/espace" element={<RequireAuth><Espace /></RequireAuth>} />
<Route path="/backoffice/*" element={<RequireAuth roles={[...]}><BackofficeLayout /></RequireAuth>} />
<Route path="*" element={<Page404 />} />           // URL inconnue → page 404 maison
```

À retenir :
- `RequireAuth` = le videur : pas connecté → redirection `/login`.
  Avec `roles={...}` → en plus, il faut le bon rôle.
- `ScrollToTop` (ligne 116) : à chaque changement de page, remonte en haut…
  **sauf s'il y a un `#hash`** (il laisse alors le navigateur gérer l'ancre).
  Ce détail est la moitié de ton bug navbar (chapitre 6).
- `FrontiereErreur` : si un module plante, message + bouton "Recharger"
  au lieu d'une page blanche infinie.
- ⚠️ `src/App.jsx` contient une vieille `Vitrine` incomplète
  (sans QuiSommesNous, Documentation, Galerie). **Le vrai fichier,
  c'est `src/routes/AppRoutes.jsx`** (lignes 34-64). Ne te perds pas
  dans l'ancien.

### 3.2 La page d'accueil = un empilage de SECTIONS

`Vitrine` (AppRoutes.jsx:34) empile dans `<main>` :

```
Hero (id="club") → BandeauDefilant → QuiSommesNous (id="qui-sommes-nous")
→ Bureau (id="bureau") → Cellules (id="cellules") → Activites (id="activites")
→ Actualites (id="actualites") → Galerie embarquée → Documentation (id="documentation")
```

Chaque section pose son `id` sur une `<Box>` MUI (qui rend une `<div>`) :
- `Hero.jsx:42` → `id="club"`
- `QuiSommesNous.jsx:48` → `id="qui-sommes-nous"`
- `Bureau.jsx:61` → `id="bureau"`
- `Cellules.jsx:68` → `id="cellules"`
- `Activites.jsx:70` → `id="activites"`
- `Actualites.jsx:29` → `id="actualites"`
- `Documentation.jsx:54` → `id="documentation"`

**C'est ÇA, le "HTML des tags" que tu cherches :**
la navbar ne fait que scroller vers ces `id`.
Pas de `id` = pas de destination = retour à l'accueil (chapitre 6).

### 3.3 La NAVBAR (`src/components/navbar/Navbar.jsx`, 256 lignes)

Le tableau `liens` (lignes 25-38) mélange 2 espèces :
- **ancres** : `{ label:'Bureau', cible:'bureau' }` → scroller vers `#bureau`
  sur la page d'accueil ;
- **routes** : `{ label:'Galerie', cible:'/galerie', route:true }` → changer de page.

La fonction `allerVers(cible)` (lignes 58-80) :
1. Cherche `document.getElementById(cible)` et scrolle avec `scrollDoux`
   (décalage -76px pour passer sous la barre fixe).
2. Si absent (on est sur une autre page) : `navigate('/')`, puis réessaie
   toutes les 150ms (40 fois max), puis re-cale après 900ms
   (les images qui chargent décalent la page).

`scrollDoux` (`src/lib/scrollDoux.js`) = scroll fluide maison en 550ms
(easeOutCubic), préféré au smooth natif que framer-motion peut annuler.

### 3.4 Les DONNÉES côté front : `api.js` + React Query + mocks

`frontend/src/lib/api.js` (827 lignes) :
- `BASE_URL = import.meta.env.VITE_API_URL ?? ''`. **Pas d'URL → mode mock**
  (`USE_MOCK`) : le site affiche des fausses données locales au lieu de
  planter. En dev sans backend, tu vois quand même quelque chose.
- `fetchJson()` : fetch + dépliage de la pagination DRF
  (`{ count, results }` → on renvoie `results` directement).
- Backend injoignable → `return null` → les composants affichent
  leurs replis (`?? repli`) au lieu d'une erreur.

`frontend/src/hooks/useApi.js` : des hooks prêts (`useBureau()`,
`useCellules()`, `useActivites()`…) servis par React Query
(cache 60s, déduplication). Contrat stable :
`{ data, loading, error, refetch }` — les composants n'ont jamais changé
quand on est passé de fetch simple à React Query.

`frontend/src/stores/auth.js` (37 lignes, zustand) : `user`, `login()`,
`logout()`, `mettreAJour()`. Le user + les tokens vivent dans
`localStorage` (`access_token`, `refresh_token`, `user`).

### 3.5 Le THÈME et le responsive

- Couleurs/typos : `src/theme.js` (+ `themeSombre.js`). Ne crée jamais
  de couleur libre (règle AGENTS.md) : pioche dans la charte.
- Mobile d'abord, 375px de référence. Cibles tactiles ≥ 44px
  (ex. boutons du menu mobile `width:44, height:44`, Navbar.jsx:217).
- Animations framer-motion ≤ 300ms, avec `useReducedMotion` respecté.

---

## Chapitre 4 — Le pont front ↔ back, pas à pas

Exemple complet : afficher le Bureau.

1. `Bureau.jsx` appelle `useBureau()` (hooks/useApi.js).
2. Le hook appelle `api.getBureau()` (lib/api.js).
3. Si `VITE_API_URL` est vide → renvoie les mocks (la liste des 10
   membres écrite en dur en haut de `api.js:13`). Sinon :
   `GET https://<back>/api/v1/bureau/` + header JWT si connecté.
4. Django : `api_urls.py` → `BureauViewSet` → sérialiseur → JSON.
5. React Query met en cache 60s et donne `{ data, loading, error }`.
6. `loading` → skeleton ; `error` → message + Réessayer ;
   `data` → les cartes.

**Pour ajouter une rubrique, tu répètes ces 6 marches.**
C'est tout le "secret" du vibe-code : il n'a fait que répéter ce motif.

---

## Chapitre 5 — Travailler comme un pro (sans IA)

```bash
# Backend
cd backend && .venv/bin/python manage.py test apps   # DOIT être vert avant/après
.venv/bin/python manage.py runserver 8000            # API sur :8000

# Frontend
cd frontend && npm run build                         # DOIT être vert après chaque modif
npm run dev                                          # site dev (VITE_API_URL vide = mocks)
```

Déploiement : push sur `main` → Vercel reconstruit le front,
Render reconstruit le back (`render.yaml`, `backend/build.sh`).
Variables Cloudinary/Render : jamais dans le code, toujours
en variables d'environnement (ton historique : "explique, c'est déjà
implémenté ou j'ajoute des variables sur Render ?" — réponse : sur Render).

Règles d'or (AGENTS.md) : un commit = un sujet (`fix:`/`feat:`… en français),
ne touche jamais à `settings.py`, `render.yaml`, modèles/migrations,
`.env`, `storage_cloudinary.py` sans validation du chef de projet.

---

## Chapitre 6 — Méthode DEBUG + ton bug navbar (cas réel corrigé ensemble)

### 6.1 La méthode en 5 pas (à appliquer à chaque bug)

1. **Reproduire** : décris le clic exact et la page de départ.
2. **Lire l'erreur** : console navigateur (F12), onglet Network.
3. **Isoler** : quel fichier ? quelle ligne ? (`getElementById` ? `navigate` ?)
4. **Hypothèse unique** : une seule cause probable, on la vérifie.
5. **Réparer petit + tester** : un fix, puis tests back + `npm run build`.

### 6.2 Ton bug : "je clique un lien navbar, je reviens à l'accueil sans aller à la section"

**Où regarder (le "HTML des tags") :**
- Les destinations : les `id=` listés au §3.2
  (`Hero.jsx:42`, `Bureau.jsx:61`, `Cellules.jsx:68`, …).
- Le pilote : `allerVers()` dans `Navbar.jsx:58-80`.
- Le saboteur n°1 : `ScrollToTop` dans `AppRoutes.jsx:116-138`.

**Les 3 causes trouvées :**

1. **Clic molette / "ouvrir dans un nouvel onglet" / copier le lien
   `/#cellules`.** Le navigateur charge `/` avec le hash `#cellules`,
   mais React ne scrolle jamais vers un hash tout seul, et `ScrollToTop`
   l'ignore volontairement (`if (!hash)`). Résultat : tu arrives en haut
   de l'accueil. C'est exactement ton symptôme. En navigation normale
   (clic gauche), `allerVers` fait le travail ; en ouverture nouvel onglet,
   personne ne le fait.
2. **Course `ScrollToTop` vs `allerVers` depuis une autre page.**
   `navigate('/')` change le pathname → `ScrollToTop` remonte en haut
   (pas de hash dans l'URL) → 700ms plus tard `allerVers` scrolle vers
   la section. Ça marche, mais si les images/sections chargent entre-temps,
   la cible a bougé. D'où le re-calage à 900ms — fragile par construction.
3. **Menu mobile (`Drawer`, Navbar.jsx:229-252).** Les liens "routes"
   (`/projets`…) n'ont pas de `preventDefault` : le navigateur fait un
   vrai rechargement au lieu d'une navigation SPA. Les liens "ancres"
   ont `href='#'` qui pollue l'historique.

**Le fix à appliquer (petit, 2 points) :**
- a) Dans `ScrollToTop`, quand il y a un hash (`/#cellules`), attendre
  le montage puis scroller vers `document.getElementById(hash)` avec le
  même décalage (-76px). Ça répare les nouveaux onglets et les liens copiés.
- b) Dans le `Drawer`, `preventDefault` systématique + `navigate()` pour
  les routes (comme sur desktop), `allerVers()` pour les ancres.

Vérification : clic gauche depuis `/projets` vers "Cellules" → arrive sur
la section ; nouvel onglet sur `/#bureau` → arrive sur le Bureau ;
menu mobile → pas de rechargement complet.

### 6.3 Journal : fix appliqué le 13/09/2026 (à relire pour apprendre)

Preuve de la méthode ci-dessus, sur ce bug exact :
1. **Avant** : `manage.py test apps` → 76 tests verts (sinon on ne touche à rien).
2. **Fix a)** `frontend/src/routes/AppRoutes.jsx` : import de `scrollDoux`
   + `ScrollToTop` scrolle vers `getElementById(hash)` (40 essais × 150ms,
   décalage -76px) au lieu d'ignorer le hash. Leçon : dans une SPA, le
   navigateur ne gère jamais les ancres tout seul.
3. **Fix b)** `frontend/src/components/navbar/Navbar.jsx` (Drawer) :
   `href='#'` → `` `/#${l.cible}` `` + `preventDefault()` systématique +
   `navigate()` / `allerVers()`. Leçon : un `<a>` sans `preventDefault`
   dans React = rechargement complet du site.
4. **Après** : tests back verts + `npm run build` vert (18s) → on garde.
   Sinon : revert (`git checkout -- <fichier>`), pas de honte.
5. **Hors périmètre signalé, non touché** (règle AGENTS.md) : les boutons
   desktop "Rejoindre le club" / "Connexion" (`Navbar.jsx:182-211`) naviguent
   encore en rechargement complet (pas de `onClick`). Même remède quand tu veux.

---

## Chapitre 7 — Exercices (du facile au dur)

1. **Lire** : ouvre `Navbar.jsx:25-38` et liste quelles étiquettes sont des
   ancres et lesquelles sont des routes. Vérifie chaque ancre dans son fichier.
2. **Ajouter une ancre** : ajoute une section "Partenaires" (`id="partenaires"`)
   après `Actualites` dans `Vitrine`, + son entrée dans `liens`. Teste.
3. **Mock → réel** : avec le backend éteint, repère d'où viennent les données
   du Bureau (mocks `api.js:13`). Démarre le backend et `VITE_API_URL`,
   compare.
4. **Permission** : crée un endpoint qui exige un rôle (copie un ViewSet
   existant + `RequireAuth roles=` côté front). Teste connecté ET déconnecté.
5. **Bug provoqué** : renomme `id="cellules"` en `id="celluleX"`, clique le lien,
   observe. Remets en place. Tu viens de comprendre `getElementById`.
6. **Le fix du chapitre 6** : applique a) puis b), teste les 3 cas, puis
   `manage.py test apps` + `npm run build` verts avant de committer.

---

## Annexe — Mémo commandes + glossaire

| Commande | Effet |
|---|---|
| `manage.py test apps` | Filet backend (vert exigé avant/après) |
| `npm run build` | Filet frontend |
| `git log --oneline -5` | Derniers commits |
| `grep -rn "id=\"" src/components` | Toutes les ancres du site |

**Glossaire :** API REST = guichets JSON ; ViewSet = guichet 5 opérations ;
Sérialiseur = traducteur Python↔JSON ; JWT = badge temporaire ;
Router = plan des guichets ; Migration = PV de modification des tables ;
Ancre (`id` + `#`) = signet dans une page ; SPA = site qui change de page
sans recharger (React Router) ; Mock = fausses données de secours.

*Fin du livre — v1, écrite depuis ta session « it » et ton code réel.
Quand tu maîtrises les exercices, tu n'as plus besoin du vibe-code :
tu as la méthode.*
