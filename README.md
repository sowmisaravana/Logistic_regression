Logistic Regression is a supervised machine learning algorithm used for binary classification problems—situations where the output can have only two possible outcomes, such as Yes/No, Approved/Not Approved, or 0/1.

Unlike linear regression, which predicts continuous values, logistic regression predicts the probability that a given input belongs to a certain class.

It uses the logistic (sigmoid) function to convert a numerical output into a probability between 0 and 1.

If the probability ≥ 0.5 → class is 1

If the probability < 0.5 → class is 0

## 🔍 How It Works

Takes the input features

Computes a linear combination (like linear regression):
z = w₁x₁ + w₂x₂ + ... + b

Applies the sigmoid function:
σ(z) = 1 / (1 + e⁻ᶻ)

Produces a probability

Converts probability → final class (0 or 1)

## ⭐ Why It Is Used

Simple and fast to train

Works well for binary classification

Interpretable (you can understand the effect of each feature)

Outputs probabilities, not just classes

Performs well when data is linearly separable

# 📌 Examples of Problems Solved Using Logistic Regression

Loan approval prediction

Spam vs. not spam email detection

Disease prediction (e.g., diabetes yes/no)

Customer churn prediction

Credit risk classification

# 🎯 Key Takeaway

Logistic Regression is one of the most widely used classification algorithms because it is simple, mathematically strong, and effective in predicting two-class outcomes using probability.
#  screenshort
