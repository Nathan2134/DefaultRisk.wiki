
Welcome to the DefaultRisk wiki!

# Exploratory Data Analysis

## Python Class:
Not sure how familiar you guys are with Python Class.
The following is a demonstration of the Python Class attribute, and Python Class method.

    class Dog:
        def __init__(self, name):
            self.name = name    # Class attribute, can be retrieved by Dog.name
        def add_trick(self, trick):
            self.tricks.append(trick)  # Class method, can be used as Dog.add_trick(jump)

## H2O.ai
For the initial model, I use the Gradient Boosting Machine algorithm from H2O.ai. 

## Gradient Boosting Machine
A really useful, decision tree based machine learning algorithm. It builds multiple decision trees
and try to minimize the residual from existing trees when building new ones.