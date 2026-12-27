# Plant Leaf Disease Classification

A team Deep Learning project for classifying plant leaf images into 38 PlantVillage categories using three architectures: Custom CNN, ResNet-50, and Vision Transformer (ViT).

## Team responsibilities

| Member | Responsibility | Branch |
|---|---|---|
| Sally Hamdan | Dataset audit and class distribution | `feature/sally-dataset-audit` |
| Hala Banikhald | Preprocessing, stratified split, data loaders | `feature/hala-data-pipeline` |
| Zaineh Abuzaid | Custom CNN implementation and evaluation | `feature/zaineh-custom-cnn` |
| Hashem Kofahi | ResNet-50 transfer learning and evaluation | `feature/hashem-resnet50` |
| Ahmad Khaled | Vision Transformer implementation and evaluation | `feature/ahmad-vit` |

## Workflow
1. Each member develops on their assigned branch and notebook.
2. Store the large dataset and model checkpoints in the shared Google Drive folder, not Git.
3. All models must use one agreed class mapping and the same train/validation/test split.
4. Open a Pull Request from each feature branch into `main`; review before merging.
5. Use `integration/final-project` to assemble and validate the final notebook.

## Dataset
PlantVillage color images, 38 classes:
https://huggingface.co/datasets/mohanty/PlantVillage

The proposed 70% train / 15% validation / 15% test split is a plan, not proof that the files have been split. The data-pipeline owner must generate and document the real split and manifest.

## Environment
Python 3.10+ is recommended. Install dependencies with `pip install -r requirements.txt`. For Colab GPU training, use a compatible PyTorch/CUDA runtime.

## Reproducibility
Set and document random seeds, package versions, class mapping, split manifest, model configuration, and evaluation protocol. Keep the test set untouched during model selection.

## Deliverables
Individual notebooks, integrated `notebooks/FINAL_PROJECT.ipynb`, final report, presentation, and lightweight results/figures. Follow the instructor's separate submission instructions.
