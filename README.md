# Day-101-CNN-mini-project

###  Overview

Day 101 focuses on building a **mini project using Convolutional Neural Networks (CNNs)**.

In this project, we apply CNN concepts to solve a **real-world image classification problem**.

---

##  Project Goal

Build a CNN model to **classify images into different categories**.

Example:

* Cats vs Dogs
* Handwritten digits
* Object classification

---

##  Project Workflow

```text id="p4n8k2"
Data Collection → Data Preprocessing → Model Building → Training → Evaluation → Prediction
```

---

##  Dataset

* Image dataset (e.g., cats vs dogs)
* Organized into folders:

  * train/
  * test/

---

##  Implementation (TensorFlow)

```python id="k7m3x1"
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense

model = Sequential([
    Conv2D(32, (3,3), activation='relu', input_shape=(64,64,3)),
    MaxPooling2D(2,2),
    Conv2D(64, (3,3), activation='relu'),
    MaxPooling2D(2,2),
    Flatten(),
    Dense(128, activation='relu'),
    Dense(1, activation='sigmoid')
])
```

---

##  Model Training

```python id="x9p2k6"
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])

model.fit(train_data, epochs=10, validation_data=test_data)
```

---

##  Evaluation

* Accuracy
* Loss
* Validation performance

---

##  Prediction

```python id="d2l8m5"
prediction = model.predict(new_image)
```

---

##  Key Learnings

- Applying CNN concepts in a real project
- Working with image datasets
- Training and evaluating deep learning models
- Understanding model performance

---

##  Outcome

* Built a working CNN model
* Performed image classification
* Gained hands-on deep learning experience

---

