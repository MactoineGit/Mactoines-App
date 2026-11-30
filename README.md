# 🎵💪 Mactoine's App

L'appli de musique et de muscu pour iPhone, avec son appli compagnon sur PC.

- 🎵 **Musique** : tu cherches un son, tu le télécharges et tu l'écoutes hors ligne, même sans réseau à la salle. Tu peux faire des playlists et importer une playlist YouTube entière. Il y a aussi les paroles synchronisées et un minuteur de mise en veille.
- 💻 **Lien avec le PC** : le PC et l'iPhone se retrouvent tout seuls sur le même Wi-Fi. Tu peux piloter la lecture de l'un depuis l'autre, et ce que tu télécharges d'un côté arrive de l'autre.
- 💪 **Muscu** : programme de 3 séances aux jours que tu choisis, bibliothèque d'exercices avec schémas, carte des muscles travaillés, coach.
- 🥗 **Nutrition** : suivi de ce que tu manges, avec un scan du code-barres des aliments.

> ⚠️ L'appli n'est pas sur l'App Store. Sur iPhone, on l'installe depuis le PC avec un logiciel gratuit qui s'appelle **Sideloadly**. Suis le guide étape par étape : ça prend environ 15 minutes la première fois.

---

## 📥 Ce qu'il faut télécharger

Tout se trouve dans la page **[Releases](../../releases/latest)** (dans la colonne de droite sur GitHub) :

| Fichier | C'est pour quoi |
|---|---|
| `MactoinesApp.ipa` | L'appli iPhone |
| `Installer-MactoinesApp-PC.exe` | L'appli PC (Windows) |

Il te faut aussi :
- un **câble** pour brancher l'iPhone au PC (celui du chargeur fait l'affaire) ;
- un **identifiant Apple** (le même que sur ton iPhone, ou un compte gratuit créé exprès).

---

## 💻 Partie 1 : Installer l'appli sur le PC

1. Télécharge **`Installer-MactoinesApp-PC.exe`** depuis les [Releases](../../releases/latest).
2. Double-clique dessus.
3. Si un écran bleu affiche **« Windows a protégé votre ordinateur »**, c'est normal, l'appli n'est simplement pas « signée » par Microsoft :
   - clique sur **Informations complémentaires**,
   - puis sur **Exécuter quand même**.
4. L'installation se fait toute seule et l'appli s'ouvre. ✅

---

## 📱 Partie 2 : Installer l'appli sur l'iPhone

### Étape 1 : Installer iTunes et iCloud (c'est ce qui permet au PC de parler à l'iPhone)

> Prends les versions **téléchargées sur le site d'Apple**, pas celles du Microsoft Store, sinon Sideloadly peut ne pas marcher.

1. iTunes : va sur <https://www.apple.com/fr/itunes/>, descends jusqu'à **« Vous cherchez d'autres versions ? » → Windows**, puis télécharge la version **64 bits** et installe-la.
2. iCloud : cherche « iCloud pour Windows téléchargement direct » sur le site d'Apple et installe-le. Tu n'as pas besoin de te connecter dedans.
3. Si iTunes ou iCloud étaient déjà installés depuis le Microsoft Store, **désinstalle-les d'abord** (Paramètres → Applications).
4. Redémarre le PC.

### Étape 2 : Installer Sideloadly

1. Va sur **<https://sideloadly.io>** et clique sur **Download** pour Windows.
2. Installe-le comme un logiciel normal.

### Étape 3 : Brancher l'iPhone

1. Branche l'iPhone au PC avec le câble.
2. Déverrouille l'iPhone. S'il demande **« Faire confiance à cet ordinateur ? »**, appuie sur **Se fier**, puis tape ton code.
3. Ouvre **Sideloadly**. En haut, dans **iDevice**, le nom de ton iPhone doit apparaître.
   - S'il n'apparaît pas, débranche puis rebranche le câble, ou change de port USB. Vérifie aussi l'étape 1 (iTunes).

### Étape 4 : Envoyer l'appli sur l'iPhone

1. Télécharge **`MactoinesApp.ipa`** depuis les [Releases](../../releases/latest).
2. **Glisse le fichier `.ipa`** dans la fenêtre Sideloadly, sur la grande icône à gauche.
3. Dans **Apple Account**, tape ton adresse e-mail Apple.
4. Clique sur **Start**.
5. Sideloadly demande le **mot de passe** de ton compte Apple, puis le **code à 6 chiffres** qui arrive sur ton iPhone. Tape-les.
   - 🔒 Ton mot de passe sert uniquement à demander un certificat à Apple. Si tu préfères, tu peux créer un compte Apple gratuit juste pour ça.
6. Attends que le message **« Done »** s'affiche en bas. ✅

### Étape 5 : Autoriser l'appli sur l'iPhone (une seule fois)

Si tu ouvres l'appli maintenant, iOS va la bloquer. Il faut deux réglages :

**A. Activer le Mode développeur** (iOS 16 et plus récent) :
1. **Réglages → Confidentialité et sécurité**, puis tout en bas **Mode développeur**.
2. Active-le. L'iPhone redémarre.
3. Après le redémarrage, appuie sur **Activer** et tape ton code.
   - *Si tu ne vois pas « Mode développeur », essaie d'abord d'ouvrir l'appli une fois : l'option apparaît ensuite.*

**B. Faire confiance au profil** :
1. **Réglages → Général → VPN et gestion de l'appareil**.
2. Appuie sur ton adresse e-mail Apple (sous « App de développeur »).
3. Appuie sur **Faire confiance à « ton e-mail »**, puis confirme.

### Étape 6 : Premier lancement

1. Ouvre **Mactoine's App** 🎉
2. Si elle demande l'accès au **Réseau local**, appuie sur **Autoriser**. C'est ce qui lui permet de trouver l'appli PC sur ton Wi-Fi.
3. Elle peut aussi demander l'accès à la **Caméra**. Ça ne sert qu'au scan des codes-barres dans Nutrition.
4. **Remplis ton profil** : au premier lancement, un formulaire te demande ton prénom, ton sexe, ton âge, ta taille, ton poids, ton objectif (prendre du muscle, garder ton poids ou perdre du gras) et ton niveau d'activité. Il te demande aussi **quel jour et à quelle heure** tu fais chaque séance (A, B et C). Appuie ensuite sur **C'est parti**. Tes objectifs de calories et de protéines sont calculés tout seuls.
   - Tu pourras tout changer plus tard dans **Réglages → Mon profil**.

---

## 🔁 Important : l'appli « expire » au bout de 7 jours

Avec un compte Apple **gratuit**, Apple fait expirer les applis installées comme ça **au bout de 7 jours**. Après ça, l'appli ne s'ouvre plus (tes données restent là, pas de panique).

Pour la relancer pour 7 jours de plus, il suffit de **refaire l'étape 4** : brancher l'iPhone, glisser le `.ipa` et cliquer sur Start. Ça prend 1 minute.

💡 **Astuce** : dans Sideloadly, clique sur **Advanced options** et coche **Automatic refresh**. Le renouvellement se fera ensuite tout seul tant que le PC est allumé, que Sideloadly tourne et que l'iPhone est sur le même Wi-Fi.

---

## ⬆️ Mettre à jour l'appli

Quand une nouvelle version sort dans les [Releases](../../releases/latest) :
- **iPhone** : refais simplement l'étape 4 avec le nouveau `.ipa`. L'appli est remplacée et **tes sons, playlists et séances sont gardés**.
- **PC** : lance le nouvel installeur, il remplace l'ancienne version.

---

## 🆘 Ça ne marche pas ?

| Problème | Solution |
|---|---|
| Sideloadly ne voit pas l'iPhone | Déverrouille l'iPhone, appuie sur « Se fier », change de câble ou de port, et réinstalle iTunes depuis le site d'Apple (pas le Store). |
| Erreur de mot de passe ou « Apple ID » | Vérifie l'e-mail et le mot de passe. Si ça bloque toujours, crée un nouveau compte Apple gratuit et utilise celui-là. |
| « Maximum number of apps » | Un compte gratuit peut avoir **3 applis** de ce type en même temps. Supprime-en une autre ou utilise un autre compte Apple. |
| L'appli s'ouvre puis se ferme direct | Elle a sûrement expiré (7 jours) : refais l'étape 4. Vérifie aussi l'étape 5. |
| « Développeur non approuvé » | Fais l'étape 5B (faire confiance au profil). |
| L'iPhone ne trouve pas le PC | Les deux doivent être sur le **même Wi-Fi**, l'appli PC doit être ouverte, et le **Réseau local** doit être autorisé (Réglages → Confidentialité et sécurité → Réseau local → Mactoine's App). |
| Windows bloque l'installeur PC | « Informations complémentaires » puis « Exécuter quand même » (voir la partie 1). |

Toujours bloqué ? Envoie une capture d'écran du message d'erreur à Mactoine 😉
