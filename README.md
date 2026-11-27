# Vehicle Performance Analyzer

**A machine-learning web app that predicts a car's fuel efficiency (MPG) from its specs.**

Enter cylinders, displacement, horsepower, weight, model year and origin — the app predicts the car's mileage and rates its performance.

Team project built for the IBM *Nalaiya Thiran* program (2022).

## How it works

```mermaid
flowchart LR
    A[Car specs<br/>web form] --> B[Flask app]
    B --> C[Decision Tree<br/>regressor]
    C --> D[Predicted MPG<br/>+ performance rating]
```

- **Data:** car performance dataset (`final deliverables/car performance-dataset.csv`) — cleaned and preprocessed in Sprint 1
- **Models compared:** Linear Regression, Random Forest and Decision Tree — the **Decision Tree** predicted MPG best and was shipped
- **App:** Flask web app with an HTML form (`final deliverables/website/`), plus a scoring-endpoint script for IBM Watson Machine Learning deployment

## Project layout

The repo follows the full project lifecycle:

| Folder | What it is |
|---|---|
| `Pre-development/` | Ideation, empathy map, problem–solution fit, architecture, data-flow diagrams, planning |
| `Project development phase/` | Sprint 1 data preprocessing → Sprint 2 model building → Sprint 3 web app → Sprint 4 demo |
| `final deliverables/` | Dataset, final Flask website, test cases, performance and user-acceptance testing |
| `Assessments/` | Individual assignments of each team member |

## Run it

```bash
cd "vehicle-performance-analyzer/final deliverables/website"
pip install flask numpy scikit-learn
python app.py      # open http://127.0.0.1:5000
```

> The model was saved with an older scikit-learn. If it doesn't load, retrain it with `Project development phase/Sprint 2/Model building.ipynb`.

## Team

Dhanush M · Beniel Richard · Anabathula Rohith · Evans Elias Desikan

---
[Dhanush Manoharan](https://github.com/1303d) · [Portfolio](https://portfolio-1303ds-projects.vercel.app/)
