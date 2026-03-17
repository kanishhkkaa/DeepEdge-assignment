# DeepEdge ML Assignment
This project focuses on predicting the coordinates of a bright pixel in a grayscale image using a machine learning model.
## Dataset
- Total samples: 2500
- Image size: 50 × 50
- Each image contains one pixel with value 255, rest are 0
- Dataset is balanced (50% x-coordinate variation, 50% y-coordinate variation)
## Approach
- Generated synthetic dataset
- Flattened images into feature vectors
- Used MLP Regressor for prediction
- Evaluated using Mean Absolute Error (MAE)
## Results
- Model successfully predicts pixel coordinates
- Achieved low error indicating good performance
## Tools Used
- Python
- NumPy
- Scikit-learn
- Matplotlib
## How to Run
1. Install dependencies from requirements.txt
2. Open the notebook in Jupyter or Google Colab
3. Run all cells
