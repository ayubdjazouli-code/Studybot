# EduNova

EduNova est une plateforme web de révision en français pour les élèves du collège et du lycée : fiches, exercices, quiz, cartes mémoire et outils d'apprentissage.

Site public : https://ayubdjazouli-code.github.io/Studybot/

## Fonctionnalités

- Fiches de révision et ressources par matière et niveau.
- Création de fiches et cartes mémoire à partir d'un cours.
- Quiz et entraînements.
- Calculatrice, outils de langues et suivi XP.
- Mode sombre et interface adaptée aux mobiles.
- Compte utilisateur et profil scolaire via Supabase.
- Assistant EduNova AI connecté à l'API OpenAI côté serveur.
- Analyse de photos et prise en charge de documents dans l'assistant, sous réserve des limites de taille et de quotas.

## Utilisation

Ouvre le site dans un navigateur. Sur iPhone, ouvre-le dans Safari, touche **Partager**, puis **Sur l’écran d’accueil**.

Les cours personnels, tâches, notes et préférences locales sont conservés dans le navigateur. Le profil et les XP peuvent être synchronisés avec un compte.

## Assistant EduNova AI

La fonction Supabase `edunova-ai` valide la session utilisateur, traite les pièces jointes autorisées et applique les quotas mensuels côté serveur. Les quotas configurés sont :

| Offre | Demandes/mois | Photos/mois | Documents/mois |
| --- | ---: | ---: | ---: |
| Gratuit | 30 | 6 | 3 |
| Essentiel | 200 | 1 000 | 40 |
| Premium+ | 600 | 1 000 | 120 |

Les abonnements sont reconnus à partir des prix Stripe autorisés et d'un statut d'abonnement actif ou en période d'essai. Les limites du fournisseur IA et les coûts éventuels de l'API restent applicables.

La clé `OPENAI_API_KEY` et les autres secrets doivent rester dans les secrets Supabase, jamais dans le navigateur ni dans GitHub. Le modèle peut être défini par le secret serveur `OPENAI_MODEL`.

## Abonnements Stripe

Les fonctions Supabase `stripe-checkout` et `stripe-webhook` gèrent respectivement la création du Checkout et la synchronisation des abonnements après vérification de la signature Stripe.

Avant d'annoncer les paiements comme entièrement validés, il faut effectuer un achat de test complet : Checkout, webhook, retour au site et vérification de l'activation du bon niveau. Ne jamais placer une clé secrète Stripe dans le dépôt ou le navigateur.

## Données et confidentialité

- L'adresse e-mail sert à l'authentification.
- Le profil peut contenir l'âge, le type d'établissement, la ville facultative, le niveau scolaire et les XP.
- Les cours et préférences locales restent dans le navigateur sauf fonctionnalité de synchronisation explicitement utilisée.
- Ne saisis pas de mot de passe scolaire, d'adresse personnelle ou d'informations sensibles dans tes cours.
- Exporte une sauvegarde locale avant de changer d'appareil.

## Déploiement

Le dépôt utilise GitHub Pages et GitHub Actions. Les changements sur la branche principale déclenchent le workflow défini dans `.github/workflows/pages.yml`.

Les fonctions Edge Supabase doivent être déployées séparément. Après toute modification d'une fonction, vérifier sa version active et consulter ses journaux.

## Qualité des contenus

Les ressources sont des supports généraux de révision. Vérifie les informations avec ton cours et les consignes de ton enseignant. Le scanner de cours affiche les photos sélectionnées, mais cela ne signifie pas que l'OCR est activé dans cette page.
