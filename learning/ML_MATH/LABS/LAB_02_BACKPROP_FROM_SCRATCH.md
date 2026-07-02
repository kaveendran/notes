# LAB 02 — Backpropagation From Scratch: Neural Net with Only NumPy

Parent: [[../00_CURRICULUM]] | Theory: [[../02_CALCULUS_AND_AUTODIFF]], [[../07_NEURAL_NETWORKS_FROM_SCRATCH]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the one idea this lab implements — **backpropagation** — from zero, using a tiny cell-classifier example. Every symbol is defined before it is used. Read top-to-bottom; at the **"Advanced track begins here"** divider you'll be ready for the full NumPy network below.

### 1. Why you should care

**What you'll build:** a neural network with only NumPy — forward pass, backprop, and a training loop — then train it to recognize handwritten digits at 97%+ accuracy. The same code, pointed at cell features instead of pixels, is how you'd train a net to call a cell "healthy" vs "tumor" from its measurements. Backprop is the engine that makes *any* net learn.

### 2. The biology picture

Picture a tiny classifier: you feed in a few features of a cell (its size, a stain intensity, a marker-gene level) and want the network to output "cell type A" or "cell type B." At first the weights are random, so the guesses are wrong. Training means: show it a labeled cell, measure how wrong the guess is, then **push the blame backward** through the network to every weight — "you contributed this much to the error, so change by this much." Do that over thousands of cells and the weights settle into a configuration that classifies well. That backward blame-assignment is backprop. The lab uses digit images, but keep the cell classifier in mind: features in, label out, error pushed back.

### 3. The key idea from zero

A single **neuron** takes an input vector $x$, multiplies by weights $W$, adds a bias $b$, and passes the result through a nonlinearity $f$:
$$z = xW + b, \qquad a = f(z)$$
A **network** stacks these: the output $a$ of one layer is the input of the next. The final output is the prediction $\hat y$. A **loss** $L$ scores how wrong $\hat y$ is versus the true label $y$ (for classification, cross-entropy).

Learning = change each weight to lower $L$. The tool is the **gradient** $\partial L/\partial W$: which way, and how hard, to nudge each weight. The catch: a weight in an early layer affects $L$ only *through* all the layers after it. The **chain rule** untangles this. If $L$ depends on $a$, which depends on $z$, which depends on $w$, then
$$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial a}\cdot\frac{\partial a}{\partial z}\cdot\frac{\partial z}{\partial w}$$
**Backprop = the chain rule applied layer by layer, from the output backward to the input**, reusing the gradient already computed at each step. Each layer only needs a *local* rule; the global gradient is these local rules composed (master pattern 6). And minimizing cross-entropy is the same as maximizing the probability the model assigns to the correct labels — optimization and probability are two views of one thing (master pattern 3).

### 4. See it — the lab pipeline

```mermaid
flowchart TD
    X["cell features x"] --> F1["forward: layer 1 then ReLU"]
    F1 --> F2["forward: layer 2 then softmax"]
    F2 --> P["prediction y_hat"]
    P --> L["loss L compares y_hat to true label"]
    L --> B2["backward: output gradient equals y_hat minus y_true"]
    B2 --> B1["backward: chain rule sends error to each layer"]
    B1 --> U["update: nudge every weight downhill"]
    U --> X
```

### 5. Warm-up by hand

The whole lab is this one calculation, scaled up. Take a single linear neuron with one weight $w$, input $x = 2$, true label $y = 1$, and squared-error loss $L = \tfrac12(\hat y - y)^2$. Start at $w = 0$.

**Forward:** $\hat y = w x = 0\cdot 2 = 0$, so $L = \tfrac12(0-1)^2 = 0.5$.

**Backward (chain rule):**
$$\frac{\partial L}{\partial \hat y} = \hat y - y = -1, \qquad \frac{\partial \hat y}{\partial w} = x = 2$$
$$\frac{\partial L}{\partial w} = (-1)(2) = -2$$

**Update** with learning rate $0.1$: $\;w \leftarrow 0 - 0.1(-2) = 0.2$.

**Check:** new $\hat y = 0.2\cdot 2 = 0.4$ — closer to the target $1$, and the loss dropped. You just did one step of training by hand. The lab does exactly this, but with matrices and many layers.

### 6. Setup in Python

```python
import numpy as np

# One tiny "cell": 3 features, target label 1
x = np.array([[0.5, 0.2, 0.9]])   # shape (1, 3)
y = np.array([[1.0]])             # true label

# One linear neuron
W = np.random.randn(3, 1) * 0.1
b = np.zeros((1, 1))

# --- forward ---
y_hat = x @ W + b
loss  = 0.5 * (y_hat - y)**2

# --- backward (chain rule) ---
dL_dyhat = (y_hat - y)     # dL/d(y_hat)
dW = x.T @ dL_dyhat        # dL/dW  -> shape (3, 1)
db = dL_dyhat              # dL/db

# --- update ---
lr = 0.1
W -= lr * dW
b -= lr * db
```

The lab wraps this forward/backward pair into a reusable `Layer` class, stacks three of them (`784 → 256 → 128 → 10`), swaps squared error for softmax + cross-entropy, and loops over MNIST batches. The per-layer math is identical to what you just wrote.

### 7. 🔗 How this connects

- **← Applies the modules:** [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (the layer / forward / loss machinery) and [[02_CALCULUS_AND_AUTODIFF]] (the chain rule that makes backprop possible).
- **⭐ Master patterns:** **(6) Local operations compose** — each layer has a simple local gradient rule; backprop composes them into the whole-network gradient. **(3) Probability and optimization are duals** — minimizing cross-entropy = maximizing the likelihood of the true labels. See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Back to the map:** [[00_CURRICULUM]].

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> In $z = xW + b$, if a cell has 3 features and the layer has 4 neurons, what shape is $W$?
> > [!success]- Answer
> > $3 \times 4$ — rows = inputs, columns = neurons. Then $z$ is $1\times 4$.

> [!question] Q2
> Why is it called *back*-propagation — why compute gradients from the output backward, not from the input forward?
> > [!success]- Answer
> > The chain rule multiplies derivatives from the loss inward. Working from the output lets each layer reuse the gradient already handed down from the layer above, so nothing is recomputed. Front-to-back would redo that work for every weight.

> [!question] Q3
> In the warm-up the gradient was $-2$, and we subtracted $\text{lr}\times(-2)$, which *increased* $w$. Why subtract?
> > [!success]- Answer
> > Gradient descent steps *opposite* the gradient (downhill). A negative gradient means the loss falls as $w$ grows, so we move $w$ up — and subtracting a negative does exactly that.

> [!question] Q4
> For softmax + cross-entropy the output-layer gradient is simply $\hat y - y$. Why is that convenient?
> > [!success]- Answer
> > The messy softmax and log terms cancel, leaving prediction-minus-truth. It is cheap, numerically stable, and is the starting gradient that backprop then flows backward.

> [!question] Q5
> The lab includes a numerical gradient check. What is it for?
> > [!success]- Answer
> > To confirm your hand-derived backprop is correct: compare the analytical gradient to a finite-difference estimate $\frac{L(w+\epsilon)-L(w-\epsilon)}{2\epsilon}$. If they match, your chain-rule code is right.

### 9. 🌉 Bridge into the lab

You have the core loop — forward to a prediction, measure the loss, push gradients backward with the chain rule, nudge the weights — and you did one step by hand. The lab below scales it to a real multi-layer network on MNIST, verifies the gradients numerically, and plots the network learning. Start at **Objective** and build it.

---
### ⏭️ Advanced track begins here
---

> **What you build**: A fully functional neural network using only NumPy — forward pass, backpropagation, weight updates, and training loop. Then train it to classify MNIST digits. When you finish, backprop will never be mysterious again.

---

## Objective

1. Implement forward pass for a multi-layer neural network
2. Implement backpropagation (chain rule) manually
3. Train on MNIST, reach >97% accuracy
4. Verify gradients numerically
5. See exactly how gradient flow works

---

## Setup

```python
pip install numpy matplotlib scikit-learn
```

---

## Part 1: Building the Network

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_openml
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

class Layer:
    """Single fully-connected layer with He initialization"""
    def __init__(self, n_in, n_out, activation='relu'):
        self.W = np.random.randn(n_in, n_out) * np.sqrt(2.0 / n_in)  # He init
        self.b = np.zeros((1, n_out))
        self.activation = activation
        # Cache for backward pass
        self.X = None      # input to this layer
        self.Z = None      # pre-activation
        self.A = None      # post-activation
        # Gradients
        self.dW = None
        self.db = None
    
    def forward(self, X):
        self.X = X
        self.Z = X @ self.W + self.b    # (n_samples, n_out)
        if self.activation == 'relu':
            self.A = np.maximum(0, self.Z)
        elif self.activation == 'sigmoid':
            self.A = 1 / (1 + np.exp(-np.clip(self.Z, -500, 500)))
        elif self.activation == 'softmax':
            # Numerically stable softmax
            exp_z = np.exp(self.Z - self.Z.max(axis=1, keepdims=True))
            self.A = exp_z / exp_z.sum(axis=1, keepdims=True)
        elif self.activation == 'linear':
            self.A = self.Z
        return self.A
    
    def backward(self, dA):
        """
        dA: gradient of loss w.r.t. this layer's output A
        Returns: dA_prev = gradient w.r.t. this layer's input X
        """
        n = self.X.shape[0]
        
        # Gradient through activation
        if self.activation == 'relu':
            dZ = dA * (self.Z > 0)   # 1 where active, 0 where dead
        elif self.activation == 'sigmoid':
            dZ = dA * self.A * (1 - self.A)    # σ(z)(1-σ(z))
        elif self.activation == 'softmax':
            # When combined with cross-entropy: dZ = A - Y (passed in directly)
            dZ = dA
        elif self.activation == 'linear':
            dZ = dA
        
        # Gradients for parameters
        self.dW = (self.X.T @ dZ) / n              # (n_in, n_out)
        self.db = dZ.mean(axis=0, keepdims=True)   # (1, n_out)
        
        # Gradient to pass to previous layer
        dA_prev = dZ @ self.W.T                    # (n_samples, n_in)
        return dA_prev


class NeuralNetwork:
    def __init__(self, layer_configs):
        """
        layer_configs: list of (n_in, n_out, activation)
        """
        self.layers = [Layer(n_in, n_out, act) for n_in, n_out, act in layer_configs]
    
    def forward(self, X):
        A = X
        for layer in self.layers:
            A = layer.forward(A)
        return A
    
    def cross_entropy_loss(self, Y_pred, Y_true):
        """
        Y_pred: (n, n_classes) - softmax probabilities
        Y_true: (n, n_classes) - one-hot encoded labels
        """
        n = len(Y_true)
        eps = 1e-15
        loss = -np.sum(Y_true * np.log(Y_pred + eps)) / n
        return loss
    
    def backward(self, Y_pred, Y_true):
        """
        Backpropagation through all layers.
        For softmax + cross-entropy, gradient at output is (Y_pred - Y_true).
        """
        # Output gradient (combined cross-entropy + softmax gradient = Y_pred - Y_true)
        dA = Y_pred - Y_true    # (n, n_classes)
        
        # Backprop through layers in reverse order
        for layer in reversed(self.layers):
            dA = layer.backward(dA)
    
    def update_params(self, lr):
        for layer in self.layers:
            layer.W -= lr * layer.dW
            layer.b -= lr * layer.db
    
    def predict(self, X):
        return self.forward(X).argmax(axis=1)
    
    def accuracy(self, X, y):
        return (self.predict(X) == y).mean()


# Helper: convert integers to one-hot
def to_onehot(y, n_classes):
    n = len(y)
    Y = np.zeros((n, n_classes))
    Y[np.arange(n), y] = 1
    return Y
```

---

## Part 2: Load and Preprocess MNIST

```python
# Load MNIST (70,000 images, 28×28 = 784 features)
print("Loading MNIST...")
mnist = fetch_openml('mnist_784', version=1, as_frame=False, parser='auto')
X, y = mnist.data.astype(float), mnist.target.astype(int)

# Normalize to [0, 1]
X = X / 255.0

# Train/test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=10000, random_state=42)

print(f"Training set: {X_train.shape}")
print(f"Test set: {X_test.shape}")

# One-hot encode labels
Y_train = to_onehot(y_train, 10)
Y_test = to_onehot(y_test, 10)
```

---

## Part 3: Train the Network

```python
# Architecture: 784 → 256 → 128 → 10
nn = NeuralNetwork([
    (784, 256, 'relu'),
    (256, 128, 'relu'),
    (128, 10, 'softmax')
])

# Training hyperparameters
lr = 0.1
batch_size = 256
epochs = 20

n_train = len(X_train)
train_losses, test_accs = [], []

print("\nTraining neural network from scratch (no PyTorch, no autograd)...\n")

for epoch in range(epochs):
    # Shuffle data
    idx = np.random.permutation(n_train)
    X_shuffled, Y_shuffled = X_train[idx], Y_train[idx]
    
    epoch_loss = 0
    n_batches = 0
    
    # Mini-batch gradient descent
    for i in range(0, n_train, batch_size):
        X_batch = X_shuffled[i:i+batch_size]
        Y_batch = Y_shuffled[i:i+batch_size]
        
        # Forward pass
        Y_pred = nn.forward(X_batch)
        
        # Compute loss
        loss = nn.cross_entropy_loss(Y_pred, Y_batch)
        epoch_loss += loss
        n_batches += 1
        
        # Backward pass
        nn.backward(Y_pred, Y_batch)
        
        # Update parameters
        nn.update_params(lr)
    
    # Evaluate on test set
    test_acc = nn.accuracy(X_test, y_test)
    avg_loss = epoch_loss / n_batches
    
    train_losses.append(avg_loss)
    test_accs.append(test_acc)
    
    print(f"Epoch {epoch+1:2d}/{epochs}: loss={avg_loss:.4f}, test_acc={test_acc:.4f}")

print(f"\nFinal test accuracy: {test_accs[-1]:.4f}")
```

---

## Part 4: Gradient Verification

```python
def numerical_gradient_check(nn, X_sample, Y_sample, eps=1e-5):
    """Verify backprop is correct using finite differences"""
    
    # Forward + backward to get analytical gradients
    Y_pred = nn.forward(X_sample)
    nn.backward(Y_pred, Y_sample)
    
    # Check gradient of first layer's weights
    layer = nn.layers[0]
    dW_analytical = layer.dW.copy()
    
    # Numerical gradient for first 5 weights
    dW_numerical = np.zeros_like(dW_analytical)
    for i in range(3):  # just first 3 for speed
        for j in range(3):
            w_orig = layer.W[i, j]
            
            layer.W[i, j] = w_orig + eps
            loss_plus = nn.cross_entropy_loss(nn.forward(X_sample), Y_sample)
            
            layer.W[i, j] = w_orig - eps
            loss_minus = nn.cross_entropy_loss(nn.forward(X_sample), Y_sample)
            
            layer.W[i, j] = w_orig  # restore
            dW_numerical[i, j] = (loss_plus - loss_minus) / (2 * eps)
    
    # Compare
    max_error = np.max(np.abs(dW_analytical[:3, :3] - dW_numerical[:3, :3]))
    print(f"\nGradient check on W[0:3, 0:3]:")
    print(f"Analytical:\n{dW_analytical[:3, :3].round(6)}")
    print(f"Numerical:\n{dW_numerical[:3, :3].round(6)}")
    print(f"Max absolute error: {max_error:.2e}")
    print(f"Gradients match: {max_error < 1e-5}")

# Use a small batch for speed
gradient_check_result = numerical_gradient_check(
    nn, X_train[:32], Y_train[:32]
)
```

---

## Part 5: Visualize Learning

```python
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

# Loss curve
axes[0].plot(train_losses)
axes[0].set_xlabel('Epoch')
axes[0].set_ylabel('Cross-entropy loss')
axes[0].set_title('Training loss')

# Accuracy curve
axes[1].plot(test_accs)
axes[1].axhline(y=0.97, color='r', linestyle='--', label='97% target')
axes[1].set_xlabel('Epoch')
axes[1].set_ylabel('Accuracy')
axes[1].set_title('Test accuracy')
axes[1].legend()

# Confusion matrix
from sklearn.metrics import confusion_matrix
y_pred = nn.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
im = axes[2].imshow(cm, cmap='Blues')
axes[2].set_title('Confusion matrix')
axes[2].set_xlabel('Predicted')
axes[2].set_ylabel('True')
plt.colorbar(im, ax=axes[2])
for i in range(10):
    for j in range(10):
        axes[2].text(j, i, cm[i,j], ha='center', va='center', fontsize=6,
                    color='white' if cm[i,j] > cm.max()/2 else 'black')

plt.tight_layout()
plt.show()

# Visualize mistakes
mistakes = np.where(y_pred != y_test)[0][:16]
fig, axes = plt.subplots(4, 4, figsize=(8, 8))
for idx, mistake in enumerate(mistakes):
    axes[idx//4, idx%4].imshow(X_test[mistake].reshape(28, 28), cmap='gray')
    axes[idx//4, idx%4].set_title(f'True:{y_test[mistake]} Pred:{y_pred[mistake]}', fontsize=7)
    axes[idx//4, idx%4].axis('off')
plt.suptitle('Misclassified examples')
plt.tight_layout()
plt.show()
```

---

## What You Should Notice

1. **The backward pass is just matrix operations** — `X.T @ dZ` and `dZ @ W.T`. No magic.
2. **Gradient check confirms correctness** — the numerical and analytical gradients match to 1e-8.
3. **He initialization matters** — try replacing with `np.random.randn * 0.01` and watch training fail.
4. **Softmax + cross-entropy gradient** = `Y_pred - Y_true` — a beautifully simple expression.
5. **Network reaches 97%+ accuracy** with no fancy optimizers — just SGD on a 3-layer network.

→ Next: [[LAB_03_OPTIMIZATION_LANDSCAPES]] — see what's happening geometrically
