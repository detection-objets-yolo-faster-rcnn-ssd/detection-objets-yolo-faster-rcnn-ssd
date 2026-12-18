# Sujet 5 — Détection d'objets par apprentissage profond

**Module :** Traitement numérique d'images — Licence Informatique Appliquée (Digitalisation)  
**Année :** 2026/2027  
**Enseignant :** Othmane Farhaoui — Université Moulay Ismaïl, FS Errachidia  
**Groupe G6 :** Soufiane Taibi, Imrane Mourtadi, Mohamed El Allaoui

**Dépôt GitHub :** https://github.com/detection-objets-yolo-faster-rcnn-ssd/detection-objets-yolo-faster-rcnn-ssd

## Objectif

Comparer trois détecteurs pré-entraînés sur COCO — **YOLO11n**, **SSD300-VGG16** et **Faster R-CNN ResNet50-FPN** — sur des images de rue et d'intérieur. Les expériences étudient le seuil de confiance, la taille d'entrée YOLO, le seuil IoU de la NMS, la robustesse à des dégradations et le temps d'inférence.

Les images de démonstration n'ayant pas d'annotations de vérité terrain, le notebook ne calcule pas de mAP expérimental. Il mesure les détections, les scores, l'accord entre modèles et les temps d'exécution.

## Installation

```bash
python -m venv .venv
# Windows : .venv\Scripts\activate
# Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
```

Les poids pré-entraînés sont téléchargés automatiquement au premier lancement. Une connexion Internet est donc nécessaire la première fois, sauf si les poids sont déjà dans le cache local.

## Utilisation

Ouvrir puis exécuter toutes les cellules de :

```text
Detection_Objets_YOLO_SSD_FasterRCNN.ipynb
```

Le notebook lit les images dans `experiences/images_input/`, écrit les images annotées dans `experiences/images_output/` et les tableaux dans `experiences/resultats/`. Ces résultats enregistrés servent aussi de plan B si la démonstration en direct échoue.

## Contenu

```text
.
├── Detection_Objets_YOLO_SSD_FasterRCNN.ipynb
├── Presentation_Sujet05_Detection_Objets.pptx
├── Presentation_Sujet05_Detection_Objets.pdf
├── README.md
├── requirements.txt
├── references.md
├── .gitignore
└── experiences/
    ├── images_input/       # 8 images d'entrée
    ├── images_output/      # détections annotées et graphiques
    └── resultats/          # tableaux CSV et métadonnées
```

## Sources des images

Images publiques issues d'Ultralytics, Unsplash et COCO, utilisées uniquement pour la démonstration pédagogique. Les URL de secours sont indiquées dans le notebook.
