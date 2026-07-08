# 🤖 Machine Learning Projects

مجموعة مشاريع متنوعة في تعلم الآلة (Machine Learning) باستخدام Python و scikit-learn، مقسّمة حسب الفئة والخوارزمية.

## 🗂️ هيكلية الريبو

### 1️⃣ Regression (الانحدار)
| المشروع | الخوارزمية |
|---|---|
| [machine-failure-prediction](MLP/01-Regression/machine-failure-prediction) | Linear Regression |
| [income-prediction](MLP/01-Regression/income-prediction) | Linear Regression |
| [car-price-prediction](MLP/01-Regression/car-price-prediction) | Linear Regression (Multiple Features) |

### 2️⃣ Classification (التصنيف)
| المشروع | الخوارزمية |
|---|---|
| [logistic-regression-vip](MLP/02-Classification/logistic-regression-vip) | Logistic Regression |
| [customer-churn](MLP/02-Classification/customer-churn) | Logistic Regression |
| [tennis-decision-tree](MLP/02-Classification/tennis-decision-tree) | Decision Tree |
| [loan-approval-decision-tree](MLP/02-Classification/loan-approval-decision-tree) | Decision Tree + Resampling |
| [bank-marketing-naive-bayes](MLP/02-Classification/bank-marketing-naive-bayes) | Naive Bayes + Resampling |
| [svm-fruit-classification](MLP/02-Classification/svm-fruit-classification) | SVM (Linear Kernel) |
| [svm-nonlinear-circles](MLP/02-Classification/svm-nonlinear-circles) | SVM (RBF Kernel) |
| [knn-ads-purchase](MLP/02-Classification/knn-ads-purchase) | K-Nearest Neighbors |

### 3️⃣ Clustering (التجميع)
| المشروع | الخوارزمية |
|---|---|
| [kmeans-basic](MLP/03-Clustering/kmeans-basic) | K-Means |
| [customer-segmentation](MLP/03-Clustering/customer-segmentation) | K-Means + Silhouette Score |
| [dendrogram-basic](MLP/03-Clustering/dendrogram-basic) | Hierarchical Clustering |
| [dendrogram-grades](MLP/03-Clustering/dendrogram-grades) | Hierarchical Clustering (Ward) |

### 4️⃣ Recommendation Systems (أنظمة التوصية)
| المشروع | الخوارزمية |
|---|---|
| [movie-recommender-knn](MLP/04-Recommendation-Systems/movie-recommender-knn) | Nearest Neighbors |

### 5️⃣ Model Evaluation (تقييم النماذج)
| المشروع | المحتوى |
|---|---|
| [evaluation-metrics-demo](MLP/05-Model-Evaluation/evaluation-metrics-demo) | Confusion Matrix, Accuracy, Precision, Recall, F1 |
| [cross-validation-iris](MLP/05-Model-Evaluation/cross-validation-iris) | Cross Validation + Naive Bayes |

### 6️⃣ Reinforcement Learning (التعلم المعزز)
| المشروع | الخوارزمية |
|---|---|
| [taxi-qlearning](MLP/06-Reinforcement-Learning/taxi-qlearning) | Q-Learning (Taxi-v3 / OpenAI Gym) |

## ⚙️ طريقة التشغيل

```bash
git clone https://github.com/<username>/Machine-Learning-Projects.git
cd Machine-Learning-Projects
pip install -r requirements.txt
```

بعدها ادخل لأي مجلد مشروع وشغّل النوتبوك:
```bash
cd MLP/01-Regression/machine-failure-prediction
jupyter notebook
```

## 🛠️ المكتبات المستخدمة

- Python 3
- scikit-learn
- pandas, numpy
- matplotlib, seaborn
- scipy
- gym (للتعلم المعزز)

## 📄 الرخصة

هذا الريبو لأغراض تعليمية — يمكن استخدام وتعديل المحتوى بحرية.
