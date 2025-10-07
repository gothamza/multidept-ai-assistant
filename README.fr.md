# 🤖 Plateforme IA Obystech (Vitrine)

Ce dépôt présente les résultats et l'aperçu produit d'une plateforme IA full-stack privée livrée chez Obystech. Elle comprend un front-end Next.js adaptatif mobile, un back-end FastAPI/LangChain, la génération augmentée par récupération (RAG), la gestion de chat et des espaces de travail sécurisés pour documents/dossiers.

## 📊 Diagramme d'Architecture
![Diagramme d'Architecture Ancien](./architecture-diagram-legacy.png)
*Architecture ancienne (avant l'implémentation du frontend Next.js)*

## 📄 Documentation
[Voir la présentation PDF du Front-End](./MultiDept%20AI%20Assistant%20.pdf)

## 🎯 Aperçu
- Système IA full-stack pour la connaissance d'équipe et la recherche conversationnelle
- Multi-chat avec RAG par chat, contexte de collection et diffusion de messages en continu
- Gestion de documents/dossiers avec espaces de travail d'équipe et accès public/privé
- APIs de qualité production, observabilité et déploiement VPS

## ✨ Fonctionnalités Clés

### 🎨 Front-End (Next.js, adaptatif mobile)
- Espace de travail chat
  - Plusieurs chats, activation RAG par chat, sélection de collection/document
  - Réponses en streaming, actions copier/partager, rendu markdown
- Historique & Listes
  - Pagination basée sur curseur pour l'historique des chats et documents
  - Filtres/tri, mises à jour UI optimistes pour les grands ensembles de données
- Accès & UX
  - Espaces de travail d'équipe, routes protégées, permissions granulaires (public/équipe/privé)
  - Tailwind CSS + bibliothèque de composants ; mise en page responsive/mobile-first

### ⚙️ Back-End (FastAPI · LangChain/LangGraph · MCP)
- APIs LLM
  - Points de terminaison chat, RAG et génération d'images avec schémas typés et validation
  - Authentification OAuth2/JWT ; accès basé sur les rôles aux utilisateurs/collections
- Pipeline RAG
  - Ingestion (PDF/URL), découpage, embeddings HF
  - Recherche hybride/vectorielle avec re-classement MMR ; mémoire par chat limitée par collection
- Agents/Outils
  - Workflows LangGraph ; intégration MCP pour appeler en toute sécurité des outils/services externes
  - Journalisation structurée, limitation de débit, idempotence ; points de terminaison d'historique paginés

### 🔒 Données & Contrôle d'Accès
- Deux bases de données (Dockerisées) : PostgreSQL + ChromaDB (magasin vectoriel)
- Modèle de visibilité : public, équipe, privé ; appliqué au moment de la requête et dans les services
- Couche de service auditable et contrats de réponse cohérents

### 🚀 Déploiement
- Stack multi-services Docker Compose (API, Front-End, Bases de données, service MCP)
- Déploiement VPS avec proxy inverse + SSL, contrôles de santé, redémarrages sans temps d'arrêt
- Parité d'environnement (dev/prod), volumes persistants, secrets basés sur variables d'environnement

## 🛠️ Stack Technologique
- Front-End : Next.js (React), Tailwind CSS
- Back-End : FastAPI, LangChain/LangGraph, MCP
- Bases de données : PostgreSQL, ChromaDB (vectoriel)
- Infrastructure : Docker, Docker Compose, VPS (proxy inverse/SSL)
- Extras : Hugging Face (génération d'images), Sonner/Toasts, React Query

## 🎬 Écrans & Démo
- Présentation complète de l'UI : [PDF](./MultiDept%20AI%20Assistant%20.pdf)
- Ajouts suggérés (optionnel) : GIFs ou captures d'écran dans un dossier `screens/`

## 📝 Notes
- Ce dépôt partage uniquement les résultats et la conception du produit ; le code de l'application est privé.
- Pour une collaboration ou une démo en direct, n'hésitez pas à me contacter.

## 📧 Contact
**Hamza Bouktitiya**  
💼 LinkedIn : [linkedin.com/in/hamza-bouktitiya-604471253](https://linkedin.com/in/hamza-bouktitiya-604471253)  
✉️ Email : bouktitiya.hamza.post@gmail.com

