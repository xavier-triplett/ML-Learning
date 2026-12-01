# Understanding Deep Learning By Simon J.D. Prince

##  Chapter 1 - Intro
### 1.1 Supervised learning
#### 1.1.1 Regression and classification problems
- *Regression* problems are when the model predicts a continuous number
- *Multivariate regression* problems are when the model predicts more than one number
- *binary classification* problems are when the model attempts to assign the input to one of two categories
  - Model returns the probabilities that the input belows to each category 
- *multiclass classification* problems are when the model attempts to assign the input to N > 2 categories
  - Model returns a vector of size N that contains the probabilities of the N categories  
#### 1.1.2 Inputs
- *Tablular data* has no internal structure. i.e order doesn't matter such as characteristics of a house
- Encoding of the input can be very complex and parts of the encoding may relate to one another. Order of text matters, pixels relate although not next to each other, etc.
#### 1.1.3 Machine learning models
- *Training data* is a set of examples of input/output pairs. *Training* or *fitting* a model means we are finding an equation that describes the training data most accurately.
  - The training data takes the role of the teacher or supervisor for the training process which is why it's called *supervised learning*
#### 1.1.5 Structured outputs
- Tasks like translating text or generating images are very structured and challenging. Not all strings of words make valid sentences and not all collections of RGB values make plausible images
- Things like "grammar" can be taught by large corups of text data which leads to *unsupervised learning*
### 1.2 Unsupervised learning

