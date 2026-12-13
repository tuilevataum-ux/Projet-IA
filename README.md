# Projet-IA

# TraducAdmin : L'assistant qui simplifie vos courriers administratifs

Construire un projet de cours sur l’IA (Building AI — Université de Helsinki & Reaktor).

## Summary

TraducAdmin est un assistant basé sur l’IA qui traduit les courriers administratifs, bancaires ou juridiques complexes en français simple, résume les points clés et identifie les actions urgentes à réaliser pour éviter tout oubli ou stress inutile.

## Contexte

- **Le problème résolu :** Les courriers officiels (impôts, assurances, banques, organismes sociaux) sont souvent rédigés dans un jargon complexe. Beaucoup de personnes peinent à comprendre ce qu'on leur demande réellement ou ratent des délais importants par peur ou incompréhension.
- **Fréquence et importance :** Ce problème touche des millions de personnes au quotidien, en particulier les jeunes adultes, les personnes âgées ou celles dont le français n'est pas la langue maternelle.
- **Motivation personnelle :** Tout le monde a déjà ressenti de l'anxiété face à une lettre officielle incompréhensible. Rendre l'information administrative accessible à tous grâce à l'IA est un moyen concret de réduire la fracture numérique et administrative.

## Techniques de données et d’IA

- **Sources de données :** Modèles de lettres administratives publiques (Service-Public.fr, formulaires types), lexiques juridiques et financiers simplifiés, ainsi que le texte fourni ponctuellement par l'utilisateur (sans conservation des données personnelles).
- **Techniques d’IA envisagées :**
  - **Reconnaissance optique de caractères (OCR) :** pour extraire le texte d'une photo ou d'un scan de courrier papier.
  - **Traitement automatique du langage naturel (NLP) :** utilisation de grands modèles de langage (LLM) pour reformuler le texte en langage clair, résumer en 3 points essentiels et extraire les dates limites ou montants à payer.

## Comment est-elle utilisée

- **Utilisateurs principaux :** Les particuliers recevant un courrier administratif, fiscal ou bancaire chez eux et souhaitant comprendre rapidement la marche à suivre depuis leur smartphone ou ordinateur.
- **Autres parties prenantes :** Les travailleurs sociaux, les associations d'aide aux démarches et les proches aidants, qui peuvent utiliser l'outil comme support pour expliquer plus facilement une situation à une personne accompagnée.

## Défis et limites

- **Ce que le projet ne résout pas :** TraducAdmin explique le contenu d'un document, mais ne remplace pas un avocat, un expert-comptable ou un conseiller officiel pour des litiges complexes.
- **Limites techniques et confidentialité :** L'IA peut parfois mal interpréter une nuance juridique ou une exception propre à un dossier. De plus, les courriers contenant des informations très sensibles (numéro fiscal, IBAN, santé), il est indispensable d'anonymiser automatiquement les données avant traitement.

## Et ensuite

- **Améliorations futures :** Ajouter une fonction de traduction dans plusieurs langues étrangères pour aider les nouveaux arrivants, proposer des modèles de lettres de réponse automatiques, et intégrer des rappels de calendrier pour les échéances détectées.
- **Collaboration :** Le projet est ouvert aux développeurs et designers souhaitant créer un prototype d'interface simple et sécurisée respectant strictement la vie privée (RGPD).

## Remerciements

- **Sources d’inspiration :** Le cours *Elements of AI* et *Building AI* de l'Université de Helsinki et Reaktor, ainsi que les initiatives d'accessibilité administrative comme le langage « Facile à lire et à comprendre » (FALC).
- **Outils et ressources :** Concepts d'OCR open source (comme Tesseract) et modèles de traitement du langage naturel.
