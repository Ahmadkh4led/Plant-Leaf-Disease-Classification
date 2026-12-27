# Team workflow

## Branch ownership
- Sally: `feature/sally-dataset-audit`
- Hala: `feature/hala-data-pipeline`
- Zaineh: `feature/zaineh-custom-cnn`
- Hashem: `feature/hashem-resnet50`
- Ahmad: `feature/ahmad-vit`
- Integration: `integration/final-project`

## Routine
```bash
git clone https://github.com/Ahmadkh4led/Plant-Leaf-Disease-Classification.git
git fetch origin
git switch feature/<your-branch>
# edit, test, then:
git add .
git commit -m "Add <your-task> implementation"
git push -u origin feature/<your-branch>
```
Open a Pull Request from your feature branch into `main`. Avoid direct commits to main and force-pushes to shared branches.

## Shared data contract
Agree on exact 38 class names, one class-to-index mapping, a reproducible stratified split manifest, transforms, and metrics. Do not use the test set for model selection.

## Handoff checklist
Each member supplies a fresh-runtime runnable Colab notebook, method explanation, seed/configuration, metrics and plots, result summary, required Drive paths, and dependencies. Do not commit credentials, raw data, or large checkpoints.
