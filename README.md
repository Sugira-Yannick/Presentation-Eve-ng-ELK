![Laboratoire EVE-NG et ELK](https://repository-images.githubusercontent.com/1142274913/4dacdc78-d228-4933-9761-175831d75b43)

# Lab EVE-NG et stack ELK

Laboratoire réseau et SOC : topologies émulées sous EVE-NG, routage dynamique FRR, collecte des journaux avec Filebeat, analyse dans Elasticsearch et Kibana, puis étude d'une attaque en quatre étapes et des alertes associées.

**Présentation en ligne :** https://sugira-yannick.github.io/Presentation-Eve-ng-ELK/

**Anatomy interactive :** https://sugira-yannick.github.io/Presentation-Eve-ng-ELK/Supervision_SOC_Anatomy.html
31 briques en 8 zones, 8 trajets simulés et 16 captures reconstituées, du laboratoire EVE-NG à l'alerte.

## Schéma du laboratoire

![Architecture du laboratoire](images/Diagramme-1-Architecture-Globale-du-Laboratoire.png)

```text
EVE-NG (Ubuntu, KVM/QEMU)
  ├── pnet0  management, relié à eth0
  ├── vnet   liens entre routeurs, commutateurs, serveurs Linux / Windows
  └── pnet1 à pnet9  réseaux Cloud
        │  journaux système et réseau
        ▼
Filebeat ──► Elasticsearch ──► Kibana   (conteneurs Docker, déployés par Ansible)
```

## Contenu de la présentation

| Partie | Sujet |
|---|---|
| EVE-NG | architecture interne (KVM, QEMU, bridges Linux), installation, import d'images |
| Réseau | interfaces et routage dynamique avec FRR |
| ELK | rôle d'Elasticsearch, Filebeat et Kibana, structure des documents indexés |
| Déploiement | `docker-compose` pour la stack, playbook Ansible |
| SOC | scénario d'attaque en plusieurs étapes, traces attendues, règles d'alerte |

## Captures

| | |
|---|---|
| ![Topologie EVE-NG](images/Capture-Interface-Web-EVE-NG.PNG) | ![FRR](images/Configuration-frr.png) |
| Interface web EVE-NG | Table de routage FRR |
| ![Dashboard Kibana](images/Capture-Dashboard-s%C3%A9curit%C3%A9-Kibana.PNG) | ![Connexions SSH refusées](images/Capture-Dashboard-SOCl.PNG) |
| Tableaux de bord Filebeat | Connexions SSH refusées dans Kibana |

## Contenu du dépôt

```text
index.html                         présentation complète
Supervision_SOC_Anatomy.html       Anatomy interactive de la supervision et de la détection
docs/commandes-images-eve-ng.txt   commandes d'import des images dans EVE-NG
docs/expose*.docx                  versions Word de l'exposé (simple, complète, avancée)
images/                            schémas et captures
```

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
