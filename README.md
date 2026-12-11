# ROMON Apps - 1ère Année Bac Maroc

**ROMON Apps** est une application de bureau interactive développée en Python (Tkinter et CustomTkinter) conçue spécialement pour aider les élèves de la **1ère année du Baccalauréat marocain** à réviser et à s'entraîner sur les trois œuvres majeures du programme de français :
- *La Boîte à Merveilles*
- *Antigone*
- *Le Dernier Jour d'un Condamné*

L'application intègre l'intelligence artificielle **Google Gemini** (via `gemini-2.5-flash`) combinée à la recherche Google en temps réel (**Google Search Grounding**) pour générer des questions d'examen authentiques accompagnées de corrections détaillées et de sources vérifiées.

---

## Fonctionnalités principales

- **Génération dynamique de questions :** Extraction de vraies questions d'examens ou d'exercices depuis des sources éducatives marocaines fiables.
- **Support des 3 romans du programme :** Accès rapide à des quiz ciblés pour chaque œuvre.
- **Recherche en temps réel (Grounding) :** Utilisation de l'outil Google Search pour garantir l'exactitude des sources pédagogiques.
- **Gestion des erreurs intelligente :** Messages d'erreur clairs et ergonomiques (gestion des quotas, de la connexion, etc.).
- **Interface sombre moderne :** Design épuré, confortable pour les yeux, basé sur une palette de couleurs personnalisée.

---

## Structure du Projet

Le dépôt contient deux applications indépendantes, une par dossier :

```text
ROMAN_Apps/
│
├── LEXIQUE-ROMANS/      # Recherche d'un mot dans le texte intégral des œuvres
│   ├── main.py          # Point d'entrée de l'application (CustomTkinter)
│   ├── app.py           # Interface graphique principale (CustomTkinter) et logique de recherche
│   ├── ai_service.py    # Service de communication avec Gemini API, threading et extraction des sources
│   ├── config.py        # Configuration des thèmes, couleurs et paramètres du modèle Gemini
│   ├── utils.py         # Fonctions utilitaires (gestion du texte arabe, etc.)
│   └── romans/          # Textes intégraux des trois œuvres
│
└── QCM-ROMANS/          # Génération de questions d'examen (QCM)
    ├── main.py          # Point d'entrée de l'application (Tkinter, avec gestion globale des erreurs)
    ├── app.py           # Interface graphique principale (Tkinter) et logique de l'application
    ├── ai_service.py    # Service de communication avec Gemini API, threading et extraction des sources
    └── config.py        # Configuration des thèmes, couleurs et paramètres du modèle Gemini
```

---

## Prérequis et Installation

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/anasselbaghdadi999/ROMAN_Apps.git
   cd ROMAN_Apps
   ```

2. **Installer les dépendances nécessaires :**
   ```bash
   pip install google-genai customtkinter arabic-reshaper python-bidi
   ```

3. **Obtenir et configurer la clé API Gemini :**
   - Rendez-vous sur la plateforme [Google AI Studio](https://aistudio.google.com/).
   - Connectez-vous avec votre compte Google.
   - Cliquez sur **"Get API key"** et générez une nouvelle clé.
   - Créez les fichiers cachés lus par chaque application dans votre répertoire personnel (`~/.`) et ajoutez-y votre clé API :
     ```bash
     # Application QCM-ROMANS
     echo "VOTRE_CLE_API" > ~/.QCM_ROMON_API_GEMINI
     # Application LEXIQUE-ROMANS
     echo "VOTRE_CLE_API" > ~/.EXPLICE_ROMAN_API_GEMINI
     ```

4. **Lancer l'application :** chaque application se lance depuis son propre dossier.

   Application de recherche dans les œuvres :
   ```bash
   cd LEXIQUE-ROMANS
   python main.py
   ```

   Application de génération de QCM :
   ```bash
   cd QCM-ROMANS
   python main.py
   ```

---

## Auteur

Développé par **Anass Elbaghdadi**  
*Étudiant passionné par la programmation et la cybersécurité.*
