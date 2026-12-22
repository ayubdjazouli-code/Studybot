# Checklist de tests manuels — EduNova

Cette checklist sert à vérifier les parcours essentiels avant d'intégrer une modification à `main` ou de publier une nouvelle version.

## Précautions

- Utiliser des données fictives (aucun nom, e-mail, établissement ou cours personnel).
- Exporter une sauvegarde avant un test qui peut modifier ou effacer des données.
- Ne jamais coller de mot de passe, clé API ou jeton dans un rapport de test.
- Noter le navigateur, l'appareil, la date et le résultat. Ne pas publier de capture contenant des données personnelles.

## Parcours fonctionnels

- [ ] Ouvrir l'application et vérifier qu'aucune erreur visible ne bloque l'accueil.
- [ ] Créer une fiche à partir d'un court texte fictif, puis la retrouver.
- [ ] Créer une carte mémoire, afficher la question puis révéler la réponse.
- [ ] Répondre à un quiz et vérifier le score et les corrections.
- [ ] Ajouter une tâche ou une note, recharger la page et vérifier la persistance locale.
- [ ] Exporter une sauvegarde, puis l'importer dans un profil de test.
- [ ] Annuler un import et vérifier que les données existantes restent intactes.
- [ ] Tester un fichier de sauvegarde invalide : l'application doit afficher une erreur compréhensible sans remplacer les données existantes.

## Mobile et accessibilité

- [ ] Sur iPhone Safari et Android Chrome, vérifier l'absence de défilement horizontal involontaire.
- [ ] Vérifier que les champs et boutons restent visibles avec le clavier mobile ouvert.
- [ ] Agrandir le texte à 200 % : aucun contenu essentiel ne doit disparaître.
- [ ] Parcourir les actions principales au clavier, avec un ordre de focus logique et un focus visible.
- [ ] Avec VoiceOver ou TalkBack, vérifier que les boutons ont un nom compréhensible et que les messages de statut sont annoncés.
- [ ] Vérifier que les couleurs ne sont pas le seul moyen de distinguer une bonne ou mauvaise réponse.
- [ ] Vérifier que les zones tactiles sont assez grandes et suffisamment espacées.

## Résultat à consigner

Pour chaque test, noter : **Réussi / Échoué / Non testé**, appareil et navigateur, étapes de reproduction, résultat attendu et résultat observé. Corriger les échecs bloquants avant toute publication.

> Cette checklist ne remplace pas des tests automatisés. Les cases ne doivent être cochées qu'après une vérification réelle sur l'appareil concerné.
