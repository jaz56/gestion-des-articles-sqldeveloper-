# 🛒 Gestion des Articles, Commandes et Livraisons — Oracle SQL Developer

Projet de base de données réalisé sous **Oracle** avec **SQL Developer**.
Il modélise la gestion d'une entreprise de vente : **articles, clients, commandes, lignes de commande, personnel, livraisons** et **historique des commandes annulées**.
Les règles métier sont appliquées par des **contraintes**, des **triggers PL/SQL**, des **séquences** et des **index**.

---

## 🗂️ Sommaire

1. [Création de l'utilisateur](#-1-création-de-lutilisateur)
2. [Modèle de données](#-2-modèle-de-données)
3. [Séquences](#-3-séquences)
4. [Index](#-4-index)
5. [Triggers et contraintes d'intégrité](#-5-triggers-et-contraintes-dintégrité)
6. [Insertions](#-6-insertions)
7. [Structure du dépôt](#-structure-du-dépôt)
8. [Exécution](#️-exécution)

---

## 👤 1. Création de l'utilisateur

Connecté en `SYSTEM`, on crée le schéma `projet2025` et on lui donne ses privilèges :

```sql
CREATE USER projet2025 IDENTIFIED BY projet2025
DEFAULT TABLESPACE users
TEMPORARY TABLESPACE temp
QUOTA UNLIMITED ON users;

GRANT CONNECT, RESOURCE TO projet2025;
GRANT CREATE VIEW, CREATE SEQUENCE, CREATE TRIGGER, CREATE PROCEDURE TO projet2025;
```

---

## 🧩 2. Modèle de données

```
  Postes ──< Personnel ──< LivraisonCom >── Commandes >── Clients
                                               │
                                               └──< LigCdes >── Articles

  HCommandesAnnulees  (historique des commandes annulées)
```

| Table | Clé primaire | Description |
|---|---|---|
| **Postes** | `codeposte` | Postes du personnel (libellé, indice) |
| **Personnel** | `idpers` | Employés : coordonnées, date d'embauche, login unique, mot de passe → `Postes` |
| **Articles** | `refart` | Désignation, prix, prix d'achat / de vente, code TVA, catégorie, stock |
| **Clients** | `noclt` | Coordonnées, code postal (1000–99999), téléphone, e-mail |
| **Commandes** | `nocde` | Client, date, état (`EC`, `PR`, `LI`, `SO`, `AN`, `AL`) → `Clients` |
| **LigCdes** | `(nocde, refart)` | Lignes de commande : quantité → `Commandes`, `Articles` |
| **LivraisonCom** | `(nocde, dateliv)` | Livraison : livreur, mode de paiement (`avant_livraison` / `apres_livraison`), état (`EC`, `LI`, `AL`) → `Commandes`, `Personnel` |
| **HCommandesAnnulees** | — | Historique : client, nombre d'articles, montant, dates de commande et d'annulation, annulation avant livraison |

---

## 🔢 3. Séquences

Les identifiants sont générés automatiquement :

| Séquence | Table |
|---|---|
| `seq_clients` | Clients |
| `seq_commandes` | Commandes |
| `seq_personnel` | Personnel |

```sql
CREATE SEQUENCE seq_clients START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
```

---

## ⚡ 4. Index

Pour accélérer les recherches et les jointures les plus fréquentes :

| Index | Colonnes |
|---|---|
| `idx_clients_nom_ville` | `Clients(nomclt, villeclt)` |
| `idx_commandes_date` | `Commandes(datecde)` |
| `idx_commandes_noclt` | `Commandes(noclt)` |
| `idx_ligcdes_refart` | `LigCdes(refart)` |
| `idx_livraison_livreur_date` | `LivraisonCom(livreur, dateliv)` |

---

## 🛡️ 5. Triggers et contraintes d'intégrité

### Contraintes

- Le téléphone doit avoir **8 chiffres**
- Le code postal doit être compris entre **1000 et 99999**
- Les états de commande et de livraison, ainsi que le mode de paiement, sont limités à des listes de valeurs (`CHECK`)

### Triggers d'intégrité

| Trigger | Règle |
|---|---|
| `trg_commandes_date_etat` | À l'insertion d'une commande, la date est mise à aujourd'hui et l'état à `EC` |
| `trg_articles_prixA_sup_prixV` | Le prix de vente doit être **supérieur** au prix d'achat |
| Prix positif | Le prix d'un article doit être positif |
| Doublon désignation | Deux articles ne peuvent pas avoir la même désignation |
| Doublon client | Pas deux clients avec le même nom, la même adresse et la même ville |
| Login unique | Le login du personnel doit être unique |
| `trg_livraison_commande_prete` | Une commande ne peut être livrée que si son état est `PR` (prête) |
| Limite livreur | Un livreur ne peut pas faire plus de **15 livraisons par jour et par ville** |
| `trg_livraison_maj_heure` | Une livraison du jour ne se modifie qu'**avant 9 h** (livraison du matin) ou **avant 14 h** (livraison de l'après-midi) |

### Triggers LMD

- Vérification du nombre de livraisons d'un livreur (15 par jour et par ville)
- Vérification des horaires de modification des livraisons

Exemple :

```sql
CREATE OR REPLACE TRIGGER trg_livraison_commande_prete
BEFORE INSERT ON LivraisonCom
FOR EACH ROW
DECLARE
    v_etat CHAR(2);
BEGIN
    SELECT etatcde INTO v_etat FROM Commandes WHERE nocde = :NEW.nocde;
    IF v_etat != 'PR' THEN
        RAISE_APPLICATION_ERROR(-20010, 'La commande n''est pas prête pour la livraison.');
    END IF;
END;
/
```

---

## 📝 6. Insertions

Des jeux de données de test ont été insérés dans toutes les tables : postes, personnel, articles, clients, commandes, lignes de commande et livraisons. Le dossier [`insertions/`](insertions/) en contient les captures.

```sql
INSERT INTO LigCdes(nocde, refart, qtecde) VALUES (21, 'A001', 3);
INSERT INTO LigCdes(nocde, refart, qtecde) VALUES (21, 'A002', 2);
```

---

## 📁 Structure du dépôt

```
├── system~1.sql                               # Création de l'utilisateur (SYSTEM)
├── PROJET2025.sql                             # Script du schéma projet2025
├── Création des tables/                       # Captures : CREATE USER, GRANT, CREATE TABLE
├── Céation des séquence pour gérer les ids/   # Captures : séquences
├── les indexes/                               # Captures : index
├── Triggers d'integrité/                      # Captures : triggers d'intégrité
│   └── constraint/                            # Captures : contraintes
├── Triggers LMD/                              # Captures : triggers LMD
└── insertions/                                # Captures : insertions
```

---

## ▶️ Exécution

1. Ouvrir **Oracle SQL Developer** et se connecter en `SYSTEM`
2. Exécuter `system~1.sql` pour créer l'utilisateur `projet2025`
3. Créer une connexion avec `projet2025` / `projet2025`
4. Exécuter, dans l'ordre : tables, séquences, index, triggers, insertions

---

## 🛠️ Technologies

- **Oracle Database**
- **Oracle SQL Developer**
- **SQL** (LDD, LMD) et **PL/SQL** (triggers)

---

## 👩‍💻 Auteure

**Yassmine** — étudiante en génie logiciel à l'ENICarthage
