# Homelab — guide d'utilisation (sans jargon)

Homelab est un tableau de bord pour votre maison : météo, thermostat, caméras, musique, agenda, comptes…
Il tourne sur un petit serveur (ou une machine virtuelle) chez vous, et vous l'ouvrez dans un navigateur
(ordinateur, tablette, téléphone).

## 1. Installer

### Option A — Machine virtuelle prête à l'emploi (recommandé)
1. Récupérez le fichier `homelab-os-<version>.qcow2` (publié par la CI).
2. Créez une machine virtuelle **UEFI** (2 Go de RAM, 2 CPU) et donnez-lui ce fichier comme disque.
   Détails pour Proxmox, virt-manager, QEMU : [OS_IMAGE.md](OS_IMAGE.md).
3. Démarrez-la. Au **premier démarrage**, l'écran affiche :
   `Token d'accès Homelab : <48 caractères>` — **notez-le**, c'est votre mot de passe.
   (Vous pourrez le relire plus tard : voir « Mot de passe oublié ».)
4. Sur votre ordinateur, ouvrez `http://homelab.local:8080` (ou `http://<adresse-IP>:8080`).

### Option B — Sur un Linux existant (Debian/Ubuntu)
Voir [DEPLOY.md](DEPLOY.md) : `sudo ./deploy/install.sh <version>`. Le script génère le token et l'affiche.

## 2. Se connecter
Première connexion : la page demande le **token d'accès** (48 caractères, affiché sur la console de la machine ou dans
`/etc/homelab/homelab.env`, ligne `HOMELAB_AUTH_TOKEN=`). Il ne sert **qu'à cela** : il ouvre la page « Créer votre compte »
(identifiant + mot de passe, 8 caractères minimum) pour le compte **administrateur**. Ensuite, la page de connexion demande
identifiant + mot de passe. Déconnexion : bouton ⏻ en bas du menu.

**Utilisateurs** (menu → Utilisateurs, sous Réglages) : l'administrateur ajoute des comptes (identifiant, e-mail, mot de passe, rôle
Administrateur ou Utilisateur), change e-mail, rôle ou mot de passe d'un compte, supprime. Chacun gère son e-mail et son mot de passe
dans « Mon compte ». Le dernier administrateur ne peut pas être supprimé ni rétrogradé.

**Afficher l'utilisateur dans un dashboard** : widget « Utilisateur » (Ajouter un widget → spéciaux), ou dans une Note les variables
`{{user}}`, `{{email}}` et `{{role}}`.

*Mot de passe oublié ?* Demandez à un administrateur de le réinitialiser. Administrateur unique : sur la machine,
`sudo rm /var/lib/homelab/users.json && sudo systemctl restart homelab-ui`, puis reconnectez-vous avec le token et recréez le compte.

**Logos** : chaque intégration a un logo PNG. Pour en changer, déposez `<nom de l'intégration>.png` (ex. `reolink.png`)
dans `/var/lib/homelab/logos/` ; `homelab.png` remplace le logo de la page de connexion. Rechargez la page.

## 3. Ajouter vos appareils et services (« intégrations »)
Menu de gauche → une page par intégration. Celles qui ne sont pas réglées affichent « Non configuré » et
un formulaire :

1. Remplissez les champs demandés (les mots de passe restent masqués et ne sont jamais réaffichés).
2. Cliquez **Enregistrer et recharger** : l'état passe à « Connecté » (ou explique ce qui manque).

| Intégration | À quoi ça sert | Ce qu'il faut |
|---|---|---|
| Météo | prévisions | ville |
| Système | température, charge, mémoire, clés USB | rien |
| Netatmo | thermostat, sondes | identifiants de votre application Netatmo |
| Reolink | caméras (détection mouvement / personne / véhicule / animal / visiteur, relue toutes les 3 s et maintenue 6 s ; réglage `reolink.hold_secs`) | adresse IP, identifiants |
| Sonos, Bose, DLNA | enceintes et lecteurs | rien (détection automatique) |
| Tuya, Matter, Apple TV | prises, lampes, TV | selon l'appareil |
| Agenda (CalDAV) | prochains événements (iCloud…) | URL, identifiant, mot de passe d'application |
| Radio | webradios | liste de stations |
| Comptabilité | comptes, factures, compte pro | import de vos relevés |
| E-mail | envoyer les alertes par e-mail | voir §6 |

Quand une **nouvelle intégration** est ajoutée à Homelab, elle apparaît toute seule dans le menu ;
ses éléments peuvent ensuite être ajoutés à n'importe quel tableau de bord.

## 4. Construire vos tableaux de bord
Un tableau de bord est un **panneau mural** composé de « widgets » (cartes). Pour le modifier :

- **Ajouter un widget** : bouton « + » → choisissez un type (capteur, thermostat, caméra, météo, note, liens,
  mur de caméras, intégration complète…) ou une **maquette** de la galerie.
- **Déplacer / redimensionner** : en mode édition, glissez une carte, ou changez sa taille.
- **Régler un widget** : l'icône « ⚙ » sur la carte (nom, icône, options). Fermez avec « Terminé » ou Échap.
- **Barre latérale du tableau** : se place à gauche, à droite ou en haut, se redimensionne, et vous choisissez
  les blocs affichés (heure, météo, badges…).
- **Apparence** : nom, couleur d'accentuation, style des cartes, **fond** (13 fonds ou votre propre image par URL).
- **Actions** : sur les cartes, vous pouvez agir directement (thermostat −/+, modes, boutons de scènes) ;
  les badges cliquables déclenchent leur action.

### Mode tablette
Pour un écran fixe au mur : bouton **Tablette** (plein écran, menus masqués).
La **rotation** entre tableaux de bord est **désactivée par défaut** ; activez-la avec « Rotation : oui ».
Elle ne change de tableau qu'après **45 secondes sans que vous touchiez l'écran**.

## 5. Alertes
Page **Alertes**, deux onglets :
- **Alertes** : alertes en cours et passées, bouton *Acquitter* (pastille dans le menu).
- **Règles** : *+ Nouvelle règle* (ou un modèle rapide), puis le formulaire guidé :
  1. **Nom** et **gravité** ;
  2. **Quand ?** — un appareil change d'état, est dans un état précis, une valeur dépasse un seuil (avec marge de retour et durée minimale), une intégration est déconnectée/dégradée, ou une heure précise (jours choisis) ;
  3. **Que faire ?** — notifier via *Dans Homelab*, *Webhook*, *ntfy*, *E-mail* (les canaux non configurés sont signalés, voir Paramètres) et, en option, commander un appareil.
  Chaque règle peut être activée/désactivée, modifiée ou supprimée. *Tester les notifications* envoie un message de test sur les canaux configurés.
Sans règle, aucune alerte n'est générée. Le bouton **Exemples d'alertes…** propose 9 modèles prêts à ajuster (intégration déconnectée ou dégradée, température trop élevée, risque de gel, batterie faible, porte ouverte trop longtemps, appareil allumé la nuit, changement d'état, rappel quotidien).

**Événements** (sous *Alertes* dans le menu) : journal en direct de tout ce qui se passe — changements d'état, santé des intégrations, actions exécutées. Filtres *Entités / Santé / Actions*, recherche, *Pause* (fige l'affichage) et *Effacer*. Les 200 derniers événements sont rechargés à l'ouverture ; 500 lignes sont gardées en mémoire dans le navigateur.

## 6. Recevoir les alertes par e-mail (Gmail)
1. Dans votre compte Google : activez la **validation en 2 étapes**, puis créez un **mot de passe d'application**
   (Compte Google → Sécurité → Mots de passe des applications).
2. Dans Homelab → intégration **E-mail** : renseignez
   - `mail.smtp_user` : votre adresse Gmail,
   - `mail.smtp_password` : le mot de passe d'application (les espaces sont ignorés),
   - `mail.email_to` : l'adresse qui reçoit les alertes.
   Les autres champs sont **facultatifs** (`mail.smtp_security` : laisser vide pour Gmail).
3. **Enregistrer et recharger** : l'intégration passe à « Connecté » et le bouton **Envoyer un test** apparaît.
   Cliquez : vous devez recevoir un e-mail (pensez aux courriers indésirables).

Si le test échoue : le message d'état de l'intégration indique le réglage manquant ou la raison du refus
(mot de passe d'application incorrect, validation en 2 étapes non activée…).

## 7. Vérifier que tout fonctionne
- Page d'accueil : chaque intégration est listée avec son état (vert = connecté).
- Diagnostic complet : `curl -H "Authorization: Bearer <token>" http://<hôte>:8080/api/v1/diagnostics`
  → `"status": "ok"` si les événements circulent normalement.

## 8. Sécurité, en bref
- Tout (pages et API) est protégé par le token d'accès. Ne le partagez pas ; ne publiez pas le port 8080 sur Internet
  (utilisez un VPN, ou un reverse-proxy HTTPS).
- Les mots de passe enregistrés (e-mail, Netatmo…) sont **masqués** dans l'interface et dans l'API.
- Le mot de passe `root` de la machine virtuelle est `homelab` au départ : changez-le au premier accès (`passwd`).
  SSH refuse la connexion de `root` par mot de passe (clé uniquement).

## 9. Mises à jour et sauvegarde
- **Sauvegarde** : tout ce qui vous appartient est dans `/var/lib/homelab` (réglages, historique, comptabilité)
  et `/etc/homelab/homelab.env`. Copiez ces deux emplacements, ou faites un instantané de la VM.
- **Mise à jour** : sur Linux, relancez `install.sh <nouvelle-version>` ; pour la VM, utilisez la nouvelle image
  et rattachez votre disque de données (ou restaurez la sauvegarde).

## 10. Dépannage
| Symptôme | Piste |
|---|---|
| Page blanche / « 502 » | les services démarrent encore (le premier lancement installe les modules Python : quelques minutes) |
| « Non configuré » | un réglage requis manque : lisez le message dans la page de l'intégration |
| Pas d'e-mail | §6 ; vérifiez `mail.smtp_password` (mot de passe d'application) et `mail.email_to` |
| Tablette qui change de tableau | rotation : bouton « Rotation : non » |
| Connexion refusée en boucle | identifiant/mot de passe faux : utilisez le token (bloc « Mot de passe perdu ») ou relisez `/etc/homelab/homelab.env` |
| Rien ne s'affiche après une panne réseau | patientez : l'état se resynchronise tout seul |
