# Agent Intelligent de Vision Assistee

Prototype d'assistance visuelle pour personnes malvoyantes. L'application analyse une video ou une camera, detecte les vehicules, suit leurs mouvements, estime les situations de danger et produit des messages vocaux courts.

## Fonctionnalites

- Detection de vehicules : voiture, bus, camion, moto, velo.
- Suivi simple des vehicules entre les images pour eviter les repetitions.
- Estimation de position : gauche, centre, droite.
- Detection d'approche par augmentation de taille de la boite de detection.
- Alertes vocales avec `pyttsx3`, ou affichage texte si la voix n'est pas disponible.
- Export ONNX prevu pour integration mobile.

## Structure

```text
vision-assist-agent/
  app.py
  requirements.txt
  src/
    alerts.py
    config.py
    detector.py
    models.py
    speaker.py
    tracker.py
    utils.py
  docs/
    datasets.md
    mobile_onnx_integration.md
```

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Utilisation

Avec la camera :

```bash
python app.py --source 0
```

Avec une video :

```bash
python app.py --source chemin\vers\video.mp4
```

Mode sans voix, utile pour tester :

```bash
python app.py --source 0 --mute
```

Demo synthetique sans camera :

```bash
python demo_synthetic.py
```

Tests de la logique :

```bash
pip install pytest
pytest
```

## Modele IA

Par defaut, le prototype utilise `yolov8n.pt` via Ultralytics. C'est un modele leger et pratique pour un prototype. Il detecte deja les classes de COCO :

- car
- bus
- truck
- motorcycle
- bicycle

Pour mobile, exporter le modele en ONNX :

```bash
yolo export model=yolov8n.pt format=onnx imgsz=640
```

## Datasets recommandes

Voir [docs/datasets.md](docs/datasets.md).
