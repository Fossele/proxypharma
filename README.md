# ProxyPharma - Plateforme d'Achat de Médicaments en Ligne

ProxyPharma est une application web moderne, sécurisée et performante dédiée à la commande et à l'achat de médicaments en ligne. Ce projet adopte une architecture découplée (Monorepo) associant un frontend ultra-rapide et un backend robuste basé sur des API asynchrones.

---

##  Description du Projet

ProxyPharma permet aux utilisateurs de rechercher des médicaments, de consulter des fiches produits détaillées, de gérer un panier d'achat et d'effectuer des paiements sécurisés en ligne. 

L'application intègre également un espace pharmacien pour la gestion des stocks, le suivi des commandes et la validation des ordonnances. L'accent est mis sur la sécurité des données de santé, la rapidité d'affichage et la fluidité de l'expérience utilisateur.

---

## Structure du Projet (Monorepo)

Le projet regroupe le Frontend et le Backend dans le même dépôt Git afin de faciliter la collaboration au sein de l'équipe :

```text
proxypharma/
│
├── README.md              # Ce fichier (documentation générale)
│
├── backend/               # API REST - FastAPI (Python)
│   ├── app/               # Code source de l'application (routes, modèles, etc.)
│   ├── .gitignore         # Fichiers ignorés spécifiques à Python
│   ├── requirements.txt   # Liste des dépendances Python
│   └── main.py            # Point d'entrée de l'API
│
└── frontend/              # Interface Utilisateur - Next.js 14 (TypeScript)
    ├── src/               # Composants, pages (App Router) et logique frontend
    ├── .gitignore         # Fichiers ignorés spécifiques à Node.js/Next.js
    ├── package.json       # Dépendances JavaScript/TypeScript
    └── tailwind.config.ts # Configuration des styles Tailwind CSS