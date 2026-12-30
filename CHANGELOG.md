# 📋 Journal des versions — Site Ultra Brest Elite

Ce fichier documente l'évolution du site ultrabrestelite.fr.
Chaque version correspond à un jalon fonctionnel ou de sécurité.

---

## [1.4.1] — 30 décembre 2026 — Consentement RGPD au formulaire de contact

### Ajouté
- **Case de consentement obligatoire** (contact.html) : « En soumettant ce formulaire, j'accepte la politique de confidentialité » avec lien vers confidentialite.html, envoi bloqué tant que la case n'est pas cochée

---

## [1.4.0] — 29 décembre 2026 — Interface admin complète

### Ajouté
- **Modification des actualités** : bouton "✏️ Modifier" sur chaque publication, formulaire pré-rempli, remplacement sans doublon
- **Suppression des actualités** : bouton "🗑️" avec confirmation
- **Liste des publications** : affichée automatiquement après déverrouillage (lecture via API publique, sans jeton)
- Le jeton GitHub n'est plus requis que pour écrire (publier, modifier, supprimer)

### Corrigé
- Bug d'ordre d'exécution : `listerActus()` appelé depuis le bloc porte-admin avant sa définition dans le bloc fonctions (correctif : exposition globale `window.ubeChargerListe`)
- Bug de jeton vide : la liste était chargée avec un jeton vide au déverrouillage (correctif : lecture publique)

---

## [1.3.0] — 26 décembre 2026 — Nouvelles fonctionnalités

### Ajouté
- **Calendrier ICS synchronisable** (calendrier.ics) : 3 entraînements récurrents + 9 trails 2027, boutons Google Calendar / Outlook / Apple Calendar
- **Widget météo Brest** : prévisions à maintenant, +6h, +12h et +24h (API Open-Meteo, gratuite, sans cookie), conseil coureur adapté aux conditions
- **Section GR34** : le sentier des douaniers comme terrain d'entraînement du club (Où / Quand / Pourquoi)
- CSP mise à jour pour autoriser api.open-meteo.com

---

## [1.2.0] — 25 décembre 2026 — Conformité légale

### Ajouté
- **Politique de confidentialité** (confidentialite.html) : 10 sections RGPD, droits CNIL, tableau des tiers
- **Conditions générales** (conditions.html) : mentions légales, pré-commande maillot, participation aux sorties
- **Bandeau de consentement cookies** sur 9 pages : choix réel (Accepter / Continuer sans)
- **Consentement préalable YouTube** (logo.html) : lecteur bloqué tant que l'accord n'est pas donné
- Liens croisés Confidentialité ↔ Conditions dans le footer de toutes les pages
- Pages légales ajoutées au sitemap

### Modifié
- Les adresses e-mail en clair remplacées par des liens vers le formulaire de contact (0 e-mail exposé sur tout le site)

---

## [1.1.0] — 25 décembre 2026 — Durcissement sécurité

### Ajouté
- **Porte admin** (creer-actu.html) : mot de passe hashé SHA-256, anti brute-force progressif (30 s puis 5 min)
- **HTTPS forcé** : directive CSP upgrade-insecure-requests sur 9 pages + redirection 301
- **Anti-spam renforcé** (contact.html) : analyse du contenu (max 3 URLs, détection CAPS LOCK, répétitions, mots-clés spam), rate-limiting progressif (30 s → 2 min → 5 min), maxlength sur tous les champs
- **En-têtes de sécurité** sur toutes les pages : Content-Security-Policy, Referrer-Policy, Permissions-Policy
- E-mails obfusqués en base64 sur les pages fonctionnelles
- Honeypots et délais anti-bots sur tous les formulaires

### Corrigé
- Bouton "Pré-commander par mail" cassé (mailto invalide) remplacé par un lien vers le formulaire de contact avec sujet et message pré-remplis

---

## [1.0.0] — Décembre 2026 — Lancement initial

### Ajouté
- **Site public** : accueil (actus dynamiques, planning des entraînements, présentation du club), calendrier des trails 2027, maillot officiel, page logo
- **Formulaire de contact** : envoi direct via FormSubmit (sans ouvrir de messagerie), honeypot, rate limiting
- **Interface admin** (creer-actu.html) : création d'actualités avec titre, texte, image (upload GitHub), aperçu en direct, publication via API GitHub
- **Hébergement** : GitHub Pages, domaine ultrabrestelite.fr (OVH), HTTPS avec certificat Let's Encrypt auto-renouvelé
- **Sécurité de base** : CSP, protection XSS (échappement HTML, validation des URLs), robots.txt bloquant la page admin
- **Compteur de visites** anonyme (Abacus)
- **Sitemap** et fiche Google Search Console

---

## Convention de versionnement

| Segment | Signifie | Exemple |
|---|---|---|
| **MAJEUR** (1.x.x) | Refonte complète ou rupture de compatibilité | v2.0.0 : nouveau design |
| **MINEUR** (x.1.x) | Nouvelle fonctionnalité | v1.3.0 : calendrier ICS |
| **CORRECTIF** (x.x.1) | Correction de bug | v1.4.1 : fix d'affichage |

---

*Prochaine version planifiée : v1.5.0 (en discussion)*
