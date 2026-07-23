# Catalogue d'actions (Tool Catalog) - Founder OS

Ce catalogue recense les actions disponibles pour les agents du système, avec leurs spécifications, permissions et risques associés.

## 1. qualify_lead
* **Mission :** Analyser les informations d'un prospect entrant pour évaluer sa pertinence et son potentiel.
* **Agents autorisés :** Sales Agent
* **Entrées :** `company_name`, `website_url`, `contact_email`, `message_content`
* **Sortie attendue :** JSON structuré avec score de qualification (0-100), segment, angle d'approche et niveau d'intérêt.
* **Permissions :** Lecture seule (API externe ou analyse locale).
* **Risques :** Faux positifs ou analyse erronée si les données du site web sont incomplètes.
* **Approval requis :** Non (automatique).
* **Stack utilisée :** Simulée / LLM local.

## 2. draft_email_reply
* **Mission :** Rédiger un brouillon de réponse personnalisé à un prospect ou client.
* **Agents autorisés :** Outreach Agent, Support Agent
* **Entrées :** `recipient_email`, `context_thread`, `objective`
* **Sortie attendue :** Objet du mail et corps du message au format texte/markdown.
* **Permissions :** Création de brouillon uniquement (pas d'envoi direct).
* **Risques :** Envoi accidentel d'un message non validé ou ton inapproprié.
* **Approval requis :** Oui (validation humaine obligatoire avant envoi).
* **Stack utilisée :** No-code / API (Gmail / Outlook).

## 3. create_mock_quote
* **Mission :** Générer une proposition commerciale ou un devis chiffré fictif basé sur un besoin client.
* **Agents autorisés :** Sales Agent
* **Entrées :** `client_name`, `services_requested`, `estimated_hours`
* **Sortie attendue :** Document structuré (JSON ou Markdown) contenant le détail des prestations et le montant total fictif.
* **Permissions :** Écriture locale (génération de fichier de devis).
* **Risques :** Transmission par erreur d'un devis non validé au client final.
* **Approval requis :** Oui (validation humaine requise).
* **Stack utilisée :** Simulée.

## 4. extract_seo_keywords
* **Mission :** Extraire les mots-clés pertinents d'un texte ou d'une thématique pour l'optimisation de contenu.
* **Agents autorisés :** Content Agent
* **Entrées :** `topic_description`, `target_audience`
* **Sortie attendue :** Liste de mots-clés classés par volume potentiel et intention de recherche.
* **Permissions :** Lecture seule.
* **Risques :** Mots-clés non pertinents ou obsolètes.
* **Approval requis :** Non.
* **Stack utilisée :** Cloud / API.

## 5. search_knowledge_base
* **Mission :** Rechercher des informations internes dans la base de connaissances ou les notes du fondateur.
* **Agents autorisés :** Tous les agents
* **Entrées :** `search_query`, `tags_filter`
* **Sortie attendue :** Extraits de texte pertinents avec source (titre de la note) et score de pertinence.
* **Permissions :** Lecture seule (accès aux notes locales).
* **Risques :** Exposition d'informations sensibles si le filtrage est mal configuré.
* **Approval requis :** Non.
* **Stack utilisée :** Locale.

## 6. write_note_draft
* **Mission :** Rédiger un brouillon de note ou de compte-rendu dans l'espace de travail.
* **Agents autorisés :** Assistant Agent, Content Agent
* **Entrées :** `note_title`, `content_body`, `target_folder`
* **Sortie attendue :** Confirmation de création de fichier et chemin d'accès.
* **Permissions :** Écriture locale (dossier de brouillons).
* **Risques :** Écrasement accidentel de notes existantes si les chemins se croisent.
* **Approval requis :** Oui (validation requise pour toute écriture permanente dans la base principale).
* **Stack utilisée :** Locale.