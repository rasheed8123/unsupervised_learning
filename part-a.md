Q1. What is a Support Vector Machine (SVM)? Explain its primary objective in classification tasks.
A Support Vector Machine (SVM) is a supervised machine learning algorithm used for classification and regression tasks. In classification, its primary objective is to find the optimal hyperplane that best separates data points of different classes with the maximum margin (i.e., distance between the hyperplane and the nearest data points from each class).

Q2. Define the following terms in the context of SVM:
Hyperplane: A decision boundary that separates classes in the feature space. In a 2D space, it's a line; in higher dimensions, it's a flat affine subspace.

Support Vectors: The data points that lie closest to the hyperplane. These are the critical elements of the dataset as they directly influence the position and orientation of the hyperplane.

Margin: The distance between the hyperplane and the nearest support vectors. A larger margin generally indicates better generalization.

Q3. Why does SVM aim to maximize the margin? How does it affect model generalization?
Maximizing the margin:

Reduces overfitting by creating a buffer zone around the decision boundary.

Leads to better generalization on unseen data because the model becomes less sensitive to small variations in the training data.

Increases the robustness of the classifier.

Q4. What is the difference between a hard margin and a soft margin in SVM?
Hard Margin SVM: No misclassifications are allowed. Assumes data is perfectly linearly separable. Can overfit or fail when data is noisy or overlaps.

Soft Margin SVM: Allows some misclassifications by introducing a penalty term. Balances the trade-off between maximizing the margin and minimizing classification error. Works well for real-world, non-perfect data.

Q5. Explain the concept of the kernel trick. Why is it useful in SVM?
The kernel trick allows SVM to operate in high-dimensional (or infinite-dimensional) feature spaces without explicitly computing the transformation. It does this by computing the dot product in the transformed space using a kernel function, enabling SVM to solve non-linearly separable problems efficiently.

Usefulness:

Enables SVM to model complex, non-linear decision boundaries.

Saves computation by avoiding explicit feature transformations.

Q6. Differentiate between the following kernel types:
Kernel	Description	Use Case
Linear	No transformation; suitable for linearly separable data.	High-dimensional, linearly separable data.
Polynomial	Transforms data using polynomial combinations of features.	When interactions of features are important.
RBF (Radial Basis Function)	Maps data to infinite-dimensional space using Gaussian function.	When data is non-linearly separable and complex.

Q7. What do the hyperparameters C and gamma control in an SVM model?
C (Regularization Parameter): Controls the trade-off between maximizing the margin and minimizing classification error.

Low C → larger margin, more tolerance to errors.

High C → less tolerance to errors, tighter fit to training data.

Gamma (in RBF and Polynomial kernels): Controls the influence of individual data points.

Low gamma → larger influence radius → smoother boundary.

High gamma → smaller radius → tighter fit (can overfit).

Q8. Give two real-world use cases of SVM and briefly explain how SVM is useful in those scenarios.
Email Spam Detection:

SVM separates spam and non-spam emails using features like word frequency.

Performs well in high-dimensional spaces with sparse data (like text).

Handwritten Digit Recognition (e.g., MNIST dataset):

SVM with RBF kernel classifies images of digits based on pixel intensity patterns.

Effective in multi-class classification with non-linear decision boundaries.

Q9. When would you prefer to use:
Linear kernel: When the data is linearly separable or the number of features >> number of data points (e.g., text classification).

RBF kernel: When the data is non-linearly separable or you suspect complex decision boundaries (e.g., image classification, pattern recognition).

Q10. List two advantages and two disadvantages of using SVM.
Advantages:

Effective in high-dimensional spaces.

Works well with clear margin of separation between classes.

Disadvantages:

Not suitable for very large datasets (slow training).

Poor performance when the classes are highly overlapping or not well separated.

