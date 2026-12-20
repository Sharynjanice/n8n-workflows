# Workflows n8n

Mes workflows d'automatisation et d'agents IA construits avec [n8n](https://n8n.io) : traitement d'e-mails avec validation humaine, assistants personnels sur WhatsApp, alertes de gouvernance IA.

Ils ont été exportés de mon instance n8n, puis nettoyés avant publication : aucune clé d'API, aucun identifiant de compte et aucune donnée personnelle n'est inclus (voir [Sécurité](#sécurité)).

## Les workflows

| Fichier | Ce qu'il fait | Outils |
|---|---|---|
| [`bizpilot-ai-mvp.json`](workflows/bizpilot-ai-mvp.json) | **BizPilot AI.** Lit les e-mails clients d'une agence immobilière fictive, demande à Claude un résumé, une catégorie, une priorité, les informations manquantes et un brouillon de réponse. Les demandes sont exposées à une interface par webhook ; **aucune réponse n'est envoyée sans approbation humaine**. | Gmail Trigger, API Claude (HTTP), Code, Webhooks protégés par clé, Gmail |
| [`sharyn-ai-agent-whatsapp.json`](workflows/sharyn-ai-agent-whatsapp.json) | **Sharyn AI.** Agent personnel sur WhatsApp : comprend le texte, les images et les messages vocaux (transcription), cherche et envoie des e-mails, lit et crée des événements d'agenda, cherche des contacts. Demande une confirmation explicite avant toute action réelle. | WhatsApp Cloud API, AI Agent n8n, OpenAI, Gmail, Google Calendar, Google Contacts, mémoire de conversation |
| [`agent-ia-whatsapp-claude.json`](workflows/agent-ia-whatsapp-claude.json) | **Première version de l'assistant WhatsApp**, construite à la main sans nœud Agent : Claude détecte l'intention (créer un événement, lire l'agenda, lire les mails, prendre une note), un Switch route vers la bonne action, puis Claude reformule la réponse avec une personnalité définie. | Webhook, API Claude (HTTP), Switch, Google Calendar, Gmail, Graph API WhatsApp |
| [`alerte-appel-ia-refuse.json`](workflows/alerte-appel-ia-refuse.json) | **Alerte de gouvernance IA.** Reçoit les appels d'outils IA refusés par une passerelle (rôle, projet, outil, raison), les journalise dans Google Sheets et envoie une alerte par e-mail. Lié au projet [mini-cockpit-gouvernance-ia](https://github.com/Sharynjanice/mini-cockpit-gouvernance-ia). | Webhook, Google Sheets, Gmail |
| [`assistant-gmail-agenda-prototype.json`](workflows/assistant-gmail-agenda-prototype.json) | Prototype d'agent (chat n8n puis WhatsApp) qui consulte Gmail, l'agenda et les contacts. Brouillon qui a mené à Sharyn AI. | AI Agent, OpenAI, Gmail, Google Calendar, Google Contacts, WhatsApp |
| [`resume-actualites-template-n8n.json`](workflows/resume-actualites-template-n8n.json) | Modèle « ready-to-run » proposé par n8n, que j'ai utilisé pour prendre en main les agents : résume des flux RSS d'actualité et envoie le résumé par mail. *Ce n'est pas ma création.* | RSS, AI Agent, OpenAI, Gmail |

## Points de conception

- **Humain dans la boucle** : BizPilot ne fait que préparer les réponses ; l'envoi passe par un webhook d'approbation qui vérifie la clé, le statut de la demande et empêche le double envoi.
- **Sortie IA contrôlée** : la réponse de Claude est demandée en JSON strict, puis validée (clés attendues, réponse tronquée détectée) avant d'être enregistrée.
- **Confirmation avant action** : Sharyn AI demande une confirmation explicite avant d'envoyer un mail ou de créer un événement, et a pour consigne de ne jamais inventer d'information.
- **Évolution** : on voit le passage d'un routage manuel (intention → Switch) à un agent n8n avec outils.

## Importer un workflow

1. Dans n8n : **Workflows → Import from File**, puis choisir le fichier `.json`.
2. Recréer les identifiants (Gmail, Google Calendar, Google Contacts, Google Sheets, WhatsApp, OpenAI, Anthropic) : ils apparaissent en `REPLACE_ME` et doivent être reliés à vos propres comptes.
3. Remplacer les valeurs factices :

| Valeur factice | À remplacer par |
|---|---|
| `REPLACE_WITH_ANTHROPIC_API_KEY` | votre clé API Anthropic (de préférence via un identifiant n8n plutôt qu'en clair dans un en-tête) |
| `REPLACE_WITH_SHARED_SECRET` | une clé partagée entre BizPilot et son interface |
| `YOUR_WHATSAPP_PHONE_NUMBER_ID` | l'identifiant du numéro WhatsApp Business (Meta) |
| `YOUR_GOOGLE_SHEET_ID` | l'identifiant de votre feuille de journal |
| `you@example.com` | l'adresse qui doit recevoir les mails |

4. Tous les workflows sont importés **inactifs** : les activer seulement une fois configurés.

## Sécurité

Avant publication, les exports ont été nettoyés par script : clés d'API et secrets remplacés, identifiants de comptes n8n vidés, numéros WhatsApp, adresses e-mail, numéro de téléphone et identifiant Google Sheets remplacés, données de test (`staticData`, `pinData`) supprimées.

## Autrice

Sharyn Djiodop Foka, étudiante en Bachelor Concepteur Développeur d'Applications Numériques (Igensia Tech Toulouse). [LinkedIn](https://www.linkedin.com/in/sharyn-foka/)
