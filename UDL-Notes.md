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
- Things like "grammar" can be taught by large corpus of text data which leads to *unsupervised learning*

### 1.2 Unsupervised learning
- Goal is for the model to learn the structure of the data. No output labels of "supervision"

#### 1.2.1 Generative models
- *generative unsupervised models* learn to synthesize new data examples that are statistically indistinguishable from the training data
- *conditional generation* is a constraint where some outputs are predetermined such as text completion
- Variations of human face can be describe with just an input vector of length 42 as there are 42 muscles in the human face

#### 1.2.2 Latent variables
- Some models exploit the fact that data can be lower dimensional than the raw numbers of observed variables suggests. Meaning we can describe the data using a smaller number of underlying *latent variables*
  - Real examples: Not all mixing of RGB gives a real world image. Not all strings make words or sentences.

### 1.3 Reinforcement learning
- Reward may occur some time after the action is taken which makes the reward not straight forward and leads to the *temporal credit assignment problem*
- Agent must trade off *exploration* for *exploitation*. Should it exploit paths that they know give a modest reward or try different actions to see if it can improve?

#### 1.3.1 Two examples
- A *policy network* is one technique of using deep networks to build a mapping from the observed world state to an action. The mapping is the *policy*. Ex: chess board state mapping to the choice of move

### 1.4 Ethics


*Left off on page 28*