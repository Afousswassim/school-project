# SchoolPro

SchoolPro est une application de gestion scolaire qui aide les enseignants et l’administration à suivre la scolarité et à traiter les rapports disciplinaires.

## Fonctionnalités

- Espaces dédiés à l’administration, aux enseignants et aux élèves.
- Gestion des élèves, des enseignants, des classes et des matières. Suivi des notes et des présences.
- Rédaction et analyse des rapports disciplinaires, validation par l’administration, consultation par l’élève, demandes de réexamen et export PDF des rapports validés.

## Technologies

React pour l’interface, PHP pour l’API, MySQL pour les données, Python et Flask pour l’analyse des rapports, Docker Compose pour le lancement.

## Démarrage

Installez Git et Docker avec Compose v2. Sous Windows, démarrez Docker Desktop en mode conteneurs Linux. Une connexion Internet est requise pour la première installation.

```bash
git clone --branch feature/rapports-disciplinaires https://github.com/Afousswassim/school-project.git
cd school-project
docker compose build ml
docker compose run --rm --no-deps ml python -m ml.train
docker compose run --rm --no-deps -e HF_HUB_OFFLINE=0 ml python -c 'from nlp.nlp_service import load_classifier; load_classifier()'
docker compose up -d --build --wait
```

Les commandes de préparation des modèles sont à exécuter lors de la première installation. Pour arrêter le projet en conservant les données, utilisez `docker compose stop`.

## Accès

| Service | Adresse par défaut | Accès |
| --- | --- | --- |
| Frontend | [http://localhost:8080](http://localhost:8080) | Navigateur |
| API PHP | [http://localhost:8000/api](http://localhost:8000/api) | Machine hôte, URL de base de l’API |
| Service ML | `http://ml:5000` | Réseau Docker uniquement |

## Comptes de démonstration

Les trois premiers comptes sont créés à l’initialisation de MySQL. Une fois le service ML opérationnel, chargez le jeu scolaire pour créer les autres comptes et les rapports fictifs.

```bash
docker compose exec -T backend php /var/www/html/demo/seed.php
```

| Rôle | E-mail | Mot de passe de test |
| --- | --- | --- |
| Administrateur | `admin@school.test` | `password` |
| Enseignant | `teacher@school.test` | `password` |
| Élève | `student@school.test` | `password` |
| Enseignant | `teacher.demo.b@school.test` | `password` |
| Élève | `mila.demo@school.test` | `password` |
| Élève | `yanis.demo@school.test` | `password` |
| Élève | `noa.demo@school.test` | `password` |
| Élève | `student.demo.other@school.test` | `password` |
| Élève | `hana.demo@school.test` | `password` |
| Élève | `ilyes.demo@school.test` | `password` |
| Élève | `sara.demo@school.test` | `password` |

## Analyse des rapports

- **BERT et mots-clés.** La méthode propose une gravité à partir de mots-clés et utilise l’analyse de sentiment de BERT lorsqu’aucun mot-clé ne correspond.
- **TF-IDF et régression logistique.** Deux modèles entraînés sur des rapports fictifs proposent la gravité et le type d’incident et signalent les prédictions incertaines.

L’administration valide la décision finale.
