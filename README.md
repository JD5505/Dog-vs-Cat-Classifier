🐶🐱 Cat vs Dog Image Classifier (TensorFlow/Keras)
A simple binary image classifier built using TensorFlow and Keras to distinguish between cats and dogs. This project currently focuses on data preprocessing and model training using convolutional neural networks (CNNs). Deployment and interface integration will be added in future updates.

## Dataset

This project uses the [Cat vs Dog Image Classification dataset](https://www.kaggle.com/datasets/vishallazrus/cat-vs-dog-image-classification-making-prediction) from Kaggle.  
It contains labeled images organized into `training_set`, `test_set`, and `single_prediction` folders, suitable for building and evaluating binary image classifiers.
> ⚠️ You must be logged into Kaggle to download the dataset.  
> Make sure to accept the terms of use before accessing the files.

📁 Project Structure (Current Phase)
- CNN.ipynb – Contains the full training pipeline
- README.md – You're reading it!

🧠 Model Architecture
- Input shape: Resized images (e.g., 150x150 or 224x224)
- Layers:
- Conv2D × 2 with ReLU activation
- MaxPool2D × 2 for downsampling
- Dropout × 3 to reduce overfitting
- Dense layer with sigmoid activation for binary classification

🧼 Preprocessing
- Used ImageDataGenerator for:
- Rescaling pixel values
- Augmentation (optional: rotation, zoom, flip)
- Training and validation data split handled via directory structure

🚀 How to Run
# Clone the repo
git clone https://github.com/J_D_5505/cat-vs-dog-classifier.git
cd cat-vs-dog-classifier

# Install dependencies
pip install tensorflow

# Run training
python train.py



📊 Evaluation
- Binary accuracy and loss tracked during training
- Confusion matrix and classification report to be added in future versions

🛠️ To-Do (Next Phase)
- [ ] Build a simple interface using Gradio or Tkinter
- [ ] Add .gitignore and requirements.txt
- [ ] Save trained model (.h5 or SavedModel format)
- [ ] Add evaluation metrics and visualizations
- [ ] Enable GPU acceleration (DirectML or cloud)

📌 Notes
- Activation functions used: ReLU for hidden layers, Sigmoid for output
- Dropout layers help prevent overfitting on small datasets
- Designed for reproducibility and beginner-friendly deployment