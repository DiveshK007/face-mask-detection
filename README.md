# Face Mask Detection (YOLOv8) – Colab & Local

A compact project that trains a YOLOv8 detector on the **Face Mask Detection** dataset (Kaggle) and launches a **Gradio** demo for images/videos. This repo contains a ready-to-run notebook and minimal metadata so reviewers can reproduce quickly.

> This repo intentionally excludes large datasets and training runs. The notebook downloads data via Kaggle when run.

## 🔧 Quickstart (Colab)
1. Open `Face_Mask_Detection_YOLOv8.ipynb` in Google Colab.
2. When prompted, upload your `kaggle.json` (Kaggle ▸ Account ▸ Create API Token).
3. Run cells in order: download → convert VOC→YOLO → train → launch demo.
4. Use the Gradio UI to test on images/videos.

## 💻 Quickstart (Local, VS Code / Jupyter)
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# then open the notebook in Jupyter / VS Code and run cells in order
```

## 🧠 What’s inside
- **Notebook**: end-to-end pipeline (dataset download, label conversion, training, demo).
- **Model**: YOLOv8n (Ultralytics) fine-tuned on 3 classes: `with_mask`, `without_mask`, `mask_weared_incorrect`.
- **Demo**: Gradio app for both images and short videos.

## 🗂️ Repo layout
```
.
├── Face_Mask_Detection_YOLOv8.ipynb   # main notebook
├── requirements.txt                   # pinned deps
├── .gitignore                         # keeps repo clean
└── README.md
```

## 📊 Results
Add your training metrics (mAP/precision/recall) and example screenshots here after a run.

## 📦 Notes
- Do **not** commit datasets or large training artifacts (`runs/`, images/labels). The notebook downloads them automatically.
- If you do save trained weights, keep them small (<100 MB) or use Git LFS.

## 🙌 Acknowledgements
- Dataset: *Face Mask Detection* (Kaggle, CC0-1.0).
- Ultralytics YOLOv8 for detection training/inference.
```
