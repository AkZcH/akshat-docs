


**Source:** Sargur Srihari, *Deep Learning: Autoencoders*\
**Study coverage:** Pages 1-36
------------------------------------------------------------------------

## 1. What is an Autoencoder?

An **autoencoder (AE)** is a neural network trained with unsupervised
learning to reconstruct its input.

The basic structure is:

``` text
x → Encoder → h → Decoder → r
```

Where:
-   `x` = input
-   `h` = internal representation / code / embedding
-   `r` = reconstruction

The encoder and decoder are:
\[ h=f(x) \]
\[ r=g(h) \]

The objective is approximately:

\[ g(f(x)) `\approx `{=tex}x \]

### Embedding

An embedding is a point in a lower-dimensional representation space.

The encoder maps an input from the high-dimensional **ambient space**
into a lower-dimensional space:

$$
 x \rightarrow = h
$$

Related inputs tend to form a **manifold** in the embedding space.

### Why not simply learn the identity function?

If the network could perfectly learn:

\[ g(f(x))=x \]

for every possible input, it would not necessarily learn anything
useful.

Therefore, autoencoders are designed or regularized so that perfect
copying is restricted. The model is forced to learn what aspects of the
input are important enough to preserve.

### Important properties

Autoencoders are:

-   **Data-specific:** they compress data similar to their training
    data.
-   **Lossy:** reconstruction may not be identical to the original.
-   **Learned:** unlike general-purpose compression algorithms such as
    JPEG or MP3, the representation is learned from data.

A cat-trained autoencoder, for example, will not necessarily reconstruct
trees well.

------------------------------------------------------------------------

# 2. Architecture and Training

An autoencoder has:

``` text
Input x
   ↓
Encoder f
   ↓
Code h
   ↓
Decoder g
   ↓
Reconstruction r
```

The network's weights are learned from training samples using a
reconstruction loss.

## Training methods

### Backpropagation

A feed-forward, non-recurrent neural network can be trained using:

-   Backpropagation
-   Minibatch gradient descent

The model minimizes reconstruction error.

### Recirculation

Another approach is **recirculation**, where activations produced from
the input are compared with activations produced from the reconstructed
input.

This approach has a biological motivation but is rarely used in
practice.

------------------------------------------------------------------------

# 3. Undercomplete Autoencoders

An **undercomplete autoencoder** has a code smaller than the input:

\[ `\dim`{=tex}(h)\<`\dim`{=tex}(x) \]

This creates a bottleneck.

The model cannot simply preserve every input dimension, so it must learn
the **salient features** of the data.

``` text
Large input
    ↓
Small bottleneck
    ↓
Reconstruction
```

## Connection to PCA

An undercomplete autoencoder with:

-   a linear decoder
-   Mean Squared Error reconstruction loss

learns the same subspace as **Principal Component Analysis (PCA)**.

Thus, autoencoders can be viewed as a nonlinear generalization of PCA
when nonlinear encoder/decoder functions are used.

However, simply increasing nonlinear capacity is not always desirable
because excessive capacity can allow the model to learn an unhelpful
identity mapping.

------------------------------------------------------------------------

# 4. Autoencoder Training Objective

A typical one-hidden-layer autoencoder can be represented as:

\[ h=`\sigma`{=tex}\_1(Wx+b) \]

\[ x'=`\sigma`{=tex}\_2(W'h+b') \]

where:

-   `W`, `W'` = learned weights
-   `b`, `b'` = biases
-   `σ` = activation function
-   `h` = encoded representation
-   `x'` = reconstruction

The network minimizes a reconstruction loss such as **Sum of Squared
Errors (SSE)** or MSE.

The important objective is:

\[ `\min `{=tex}L(x,g(f(x))) \]

------------------------------------------------------------------------

# 5. Encoder and Decoder Capacity

The encoder and decoder must not have excessive capacity.

If they are too powerful, they can simply memorize the training data.

## Example: memorization

Suppose the hidden representation is only one-dimensional.

A sufficiently powerful nonlinear encoder could assign:

``` text
Training example 1 → code 1
Training example 2 → code 2
Training example 3 → code 3
...
```

The decoder could then memorize:

``` text
code 1 → training example 1
code 2 → training example 2
code 3 → training example 3
...
```

The network reconstructs the training set but has learned little useful
information about the underlying data distribution.

## Three failure cases

Autoencoder learning can fail when:

1.  The encoder/decoder capacity is too high.
2.  The hidden code has the same dimensionality as the input.
3.  The hidden code is **overcomplete**, meaning:

\[ `\dim`{=tex}(h)\>`\dim`{=tex}(x) \]

Even linear encoder/decoder networks can copy the input in an
overcomplete setting without learning useful distributional structure.

------------------------------------------------------------------------

# 6. Regularized Autoencoders

A better design is to use **regularization**.

Instead of only minimizing reconstruction error:

\[ L(x,g(f(x))) \]

we use:

\[ L(x,g(f(x)))+`\Omega`{=tex}(h) \]

where:

\[ `\Omega`{=tex}(h) \]

encourages desirable properties in the representation.

Regularized autoencoders can remain useful even when they are nonlinear
or overcomplete.

## Properties that can be encouraged

The PDF mentions regularization that encourages:

-   Sparsity
-   Small derivatives of the representation
-   Robustness to noise
-   Robustness to missing inputs

The important idea is:

> The model should learn useful structure, not merely learn to copy.

------------------------------------------------------------------------

# 7. Autoencoders and Generative Models

Generative models with latent variables and procedures for inferring
latent representations can be viewed as particular types of
autoencoders.

This connects autoencoders to modern generative models, including
**Variational Autoencoders (VAEs)**.

------------------------------------------------------------------------

# 8. Variational Autoencoders

A VAE treats the latent representation as a **distribution**, rather
than as one fixed vector.

Instead of:

\[ h=f(x) \]

the encoder produces parameters describing a latent distribution.

Typically:

\[ z`\sim `{=tex}N(`\mu`{=tex},`\Sigma`{=tex}) \]

where `μ` and `Σ` are produced by the encoder.

For diagonal covariance, sampling can be written using the
reparameterization idea:

\[ z=`\mu`{=tex}+`\Sigma`{=tex}`\epsilon`{=tex} \]

where:

\[ `\epsilon`{=tex}`\sim `{=tex}N(0,I) \]

The reparameterization trick allows the sampling process to remain
differentiable with respect to the encoder parameters.

## Why this matters

A VAE is a **generative model**.

It can generate samples resembling the training data, such as synthetic
MNIST digits.

The overall idea is:

``` text
Input
  ↓
Encoder
  ↓
Latent distribution
  ↓
Sample z
  ↓
Decoder
  ↓
Generated / reconstructed sample
```

------------------------------------------------------------------------

# 9. Sparse Autoencoders

A sparse autoencoder encourages only a small number of hidden units to
activate for an individual input.

The objective becomes:

\[ L(x,g(f(x)))+`\Omega`{=tex}(h) \]

where `Ω(h)` is a sparsity penalty.

The goal is not merely to compress. Sparsity encourages the network to
respond to **specific statistical features** of the data.

This can produce useful representations for another task, such as
classification.

## Intuition

Instead of:

``` text
Many hidden units active
→ redundant representation
```

we want:

``` text
Few hidden units active
→ specific features represented
```

------------------------------------------------------------------------

# 10. Sparse Autoencoders and Bayesian Interpretation

A sparse autoencoder's sparsity penalty does **not automatically have a
Bayesian interpretation**.

In a Bayesian model, a regularizer can sometimes correspond to a prior
over model parameters:

\[ `\log `{=tex}p(x\|`\theta`{=tex})+`\log `{=tex}p(`\theta`{=tex}) \]

But in a sparse autoencoder, the sparsity penalty depends on the data
and representation.

Therefore, it is better understood as expressing a **preference over
functions/representations**, rather than directly being a prior over
model parameters.

------------------------------------------------------------------------

# 11. Generative View of Sparse Autoencoders

A latent-variable generative model can be written as:

\[ p\_{`\text{model}`{=tex}}(x,h) = p\_{`\text{model}`{=tex}}(h)
p\_{`\text{model}`{=tex}}(x\|h) \]

Here:

-   `h` = latent variable
-   `p_model(h)` = prior over latent variables
-   `p_model(x|h)` = distribution of observations given the latent
    variable

The prior over latent variables is different from a parameter prior such
as:

\[ p(`\theta`{=tex}) \]

The autoencoder can approximate this process by selecting a highly
likely representation `h` for each input.

For a chosen `h`:

\[ `\log `{=tex}p\_{`\text{model}`{=tex}}(x,h) =
`\log `{=tex}p\_{`\text{model}`{=tex}}(h) +
`\log `{=tex}p\_{`\text{model}`{=tex}}(x\|h) \]

------------------------------------------------------------------------

# 12. Sparsity-Inducing Priors

A Laplace prior can encourage sparse latent representations:

\[ p\_{`\text{model}`{=tex}}(h_i) =
`\frac{\lambda}{2}`{=tex}e\^{-`\lambda`{=tex}\|h_i\|} \]

Taking the negative log gives:

\[ -`\log `{=tex}p\_{`\text{model}`{=tex}}(h) = `\sum`{=tex}\_i
`\left`{=tex}( `\lambda`{=tex}\|h_i\| -
`\log`{=tex}`\frac{\lambda}{2}`{=tex} `\right`{=tex}) \]

Ignoring the constant term:

\[ `\Omega`{=tex}(h) = `\lambda`{=tex}`\sum`{=tex}\_i \|h_i\| \]

This is an **L1 sparsity penalty**.

`λ` controls the strength of the sparsity preference.

------------------------------------------------------------------------

# 13. Denoising Autoencoders

A standard autoencoder reconstructs the input:

\[ L(x,g(f(x))) \]

A **Denoising Autoencoder (DAE)** first corrupts the input.

Let:

-   `x` = clean input
-   `x̃` = corrupted version of `x`

The objective becomes:

\[ L(x,g(f(`\tilde{x}`{=tex}))) \]

The target remains the original clean input `x`.

``` text
Clean x
   ↓
Corrupt
   ↓
x̃
   ↓
Encoder
   ↓
Decoder
   ↓
Clean reconstruction x
```

## Why this works

The network cannot simply copy the corrupted input.

It must learn enough structure about the data to reconstruct the
original clean input.

Therefore, useful properties can emerge as a byproduct of the
reconstruction objective.

The PDF describes this as a way of forcing the model to implicitly learn
the structure of the data distribution.

------------------------------------------------------------------------

# 14. Contractive Autoencoders

A **Contractive Autoencoder (CAE)** penalizes how sensitive the
representation `h` is to changes in the input `x`.

The objective is:

\[ L(x,g(f(x)))+`\Omega`{=tex}(h,x) \]

with a regularizer based on derivatives of the representation with
respect to the input:

\[ `\Omega`{=tex}(h,x) = `\lambda`{=tex}`\sum`{=tex}\_i `\left`{=tex}\|
`\frac{\partial h}{\partial x_i}`{=tex} `\right`{=tex}\|\^2 \]

## Intuition

The derivative measures how strongly `h` changes when `x` changes.

Therefore:

-   Large derivative → representation changes strongly → large penalty
-   Small derivative → representation changes little → small penalty

The model is encouraged to satisfy:

\[ f(x+`\Delta `{=tex}x)`\approx `{=tex}f(x) \]

for small changes in `x`.

This makes the representation locally insensitive to small variations.

## Difference from DAE

**Denoising AE:**

> Recover clean `x` from corrupted `x̃`.

**Contractive AE:**

> Make `h` insensitive to small changes in `x`.

The PDF also notes theoretical connections between contractive
autoencoders, denoising autoencoders, manifold learning, and
probabilistic modeling.

------------------------------------------------------------------------

# 15. Representational Power, Layer Size and Depth

The Universal Approximation Theorem says that a sufficiently large
single hidden layer can approximate many functions.

However, a single layer may:

-   Require too many units.
-   Generalize poorly.

Therefore, deeper architectures can represent complex functions more
efficiently.

## Greedy pretraining

A historical strategy is to train a stack of shallow autoencoders one at
a time:

``` text
AE 1: x  → h₁
AE 2: h₁ → h₂
AE 3: h₂ → h₃
```

These learned layers can then form a deeper network.

The key idea:

> Depth is not necessarily required for theoretical representational
> power, but it can make learning complex representations more
> efficient.

------------------------------------------------------------------------

# 16. Stochastic Encoders and Decoders

A deterministic decoder is:

\[ x'=g(h) \]

A stochastic decoder instead defines:

\[ p\_{`\text{decoder}`{=tex}}(x\|h) \]

So the decoder describes a probability distribution over possible
outputs.

## Training objective

The general objective is negative log-likelihood:

\[ -`\log `{=tex}p(y\|x) \]

For an autoencoder, `x` is both the input and the target.

Thus:

\[ -`\log `{=tex}p\_{`\text{decoder}`{=tex}}(x\|h) \]

is minimized.

## Distribution depends on data type

  Data          Distribution / output
  ------------- -----------------------
  Real-valued   Gaussian
  Binary        Bernoulli
  Discrete      Softmax

For real-valued outputs, a Gaussian decoder with linear output units
leads to an MSE-type reconstruction loss.

------------------------------------------------------------------------

# 17. Stochastic Encoder

The deterministic encoder:

\[ h=f(x) \]

is generalized to:

\[ p\_{`\text{encoder}`{=tex}}(h\|x) \]

So the encoder provides a **distribution of possible representations**
rather than one fixed representation.

## Deterministic vs stochastic

``` text
Deterministic:
x → h

Stochastic:
x → distribution p(h|x) → sample h
```

Similarly, the decoder becomes:

\[ p\_{`\text{decoder}`{=tex}}(x\|h) \]

Thus:

``` text
x
↓
p_encoder(h|x)
↓
sample h
↓
p_decoder(x|h)
↓
sample x
```

------------------------------------------------------------------------

# 18. Relationship to Joint Distributions

A latent-variable model defines a joint distribution:

\[ p\_{`\text{model}`{=tex}}(x,h) \]

From a joint distribution we can obtain conditional distributions such
as:

\[ p\_{`\text{model}`{=tex}}(h\|x) \]

and:

\[ p\_{`\text{model}`{=tex}}(x\|h) \]

These naturally resemble the stochastic encoder and decoder.

However, having:

\[ p\_{`\text{encoder}`{=tex}}(h\|x) \]

and:

\[ p\_{`\text{decoder}`{=tex}}(x\|h) \]

does **not automatically guarantee** that they are conditionals of one
consistent joint distribution.

The PDF states that training as a denoising autoencoder tends to make
them compatible asymptotically when there is sufficient capacity and
enough training examples.

------------------------------------------------------------------------

# 19. Deepstyle Example

The final page gives **Deepstyle** as an example of learned
representations.

The network learns efficient representations related to **style** from a
collection of images.

The encoded space can represent properties such as:

-   Patterning
-   Color
-   Texture

Once the representation is learned, numerical points in the encoded
space can be selected to generate images corresponding to styles that
were not explicitly present in the training examples.

You can also take an existing image, modify values along dimensions of
the feature space, and observe changes in:

-   Patterning
-   Color
-   Texture

This demonstrates the usefulness of the learned representation space.

------------------------------------------------------------------------

# 20. Overall Concept Map

``` text
AUTOENCODER
│
├── Basic AE
│   ├── Encoder: x → h
│   └── Decoder: h → x'
│
├── Undercomplete AE
│   └── dim(h) < dim(x)
│       └── learns salient features
│
├── Capacity Problems
│   ├── Too much encoder/decoder capacity
│   ├── dim(h) = dim(x)
│   └── dim(h) > dim(x)
│
├── Regularized AE
│   ├── Sparsity
│   ├── Contractiveness
│   ├── Noise robustness
│   └── Missing-input robustness
│
├── Sparse AE
│   └── L1-like sparsity penalty
│
├── Denoising AE
│   └── corrupted input → clean reconstruction
│
├── Contractive AE
│   └── penalizes sensitivity of h to x
│
├── VAE
│   └── latent representation as a distribution
│
├── Stochastic AE
│   ├── p(h|x)
│   └── p(x|h)
│
└── Applications
    └── learned representations / style manipulation
```

------------------------------------------------------------------------

# Questions and Answers

## Q1. Why does an autoencoder need to be restricted from perfectly copying its input?

**Answer:** If it simply learns the identity function, it may learn no
useful structure about the data. Restrictions or regularization force it
to prioritize useful properties of the input.

------------------------------------------------------------------------

## Q2. What is the difference between an autoencoder and a general compression algorithm such as JPEG?

**Answer:** An autoencoder is data-specific and learned from training
data. It is also lossy. A general compression algorithm is designed to
work broadly rather than being specialized to one learned data
distribution.

------------------------------------------------------------------------

## Q3. Why does an undercomplete autoencoder learn useful features?

**Answer:** Because the code has fewer dimensions than the input:

\[ `\dim`{=tex}(h)\<`\dim`{=tex}(x) \]

The bottleneck prevents the network from simply preserving everything,
forcing it to capture salient information.

------------------------------------------------------------------------

## Q4. Under what conditions does an undercomplete autoencoder learn the same subspace as PCA?

**Answer:** With a **linear decoder** and **MSE reconstruction loss**.

------------------------------------------------------------------------

## Q5. Why can excessive encoder/decoder capacity be harmful?

**Answer:** The network can memorize the training examples instead of
learning useful structure about the data distribution.

------------------------------------------------------------------------

## Q6. Why can a one-dimensional code still memorize a large training set?

**Answer:** A sufficiently powerful nonlinear encoder can assign
different numerical codes to different training examples, while the
decoder memorizes what each code represents.

------------------------------------------------------------------------

## Q7. What are three situations where autoencoder learning can fail?

**Answer:**

1.  Encoder/decoder capacity is too high.
2.  Hidden code dimensionality equals input dimensionality.
3.  Hidden code is overcomplete.

------------------------------------------------------------------------

## Q8. Why is regularization useful?

**Answer:** It encourages properties other than simple copying, such as
sparsity, smoothness/low sensitivity, and robustness to noise or missing
inputs.

------------------------------------------------------------------------

## Q9. What is the key difference between a normal latent vector and the VAE latent representation?

**Answer:** A normal encoder can produce a fixed representation. A VAE
represents the latent variable as a **probability distribution** and
samples from it.

------------------------------------------------------------------------

## Q10. Why does a VAE need the reparameterization trick?

**Answer:** Direct random sampling makes ordinary backpropagation
difficult. Reparameterization expresses the random variable using
differentiable parameters plus independent noise.

------------------------------------------------------------------------

## Q11. Why does a sparse autoencoder encourage useful features?

**Answer:** Only a small number of hidden units are encouraged to
activate for each example. This pushes the model toward features that
capture specific statistical properties rather than redundant copying.

------------------------------------------------------------------------

## Q12. Does the sparsity penalty in a sparse autoencoder automatically represent a Bayesian prior over model parameters?

**Answer:** No. The sparse autoencoder's penalty depends on the data and
representation. It is better understood as expressing a preference over
functions/representations.

------------------------------------------------------------------------

## Q13. What does the Laplace prior have to do with L1 regularization?

**Answer:** The negative log of a Laplace prior produces an
absolute-value penalty:

\[ `\Omega`{=tex}(h)=`\lambda`{=tex}`\sum`{=tex}\_i\|h_i\| \]

which is the L1 sparsity penalty.

------------------------------------------------------------------------

## Q14. What is the key difference between a standard autoencoder and a denoising autoencoder?

**Answer:**

Standard AE:

\[ x`\rightarrow `{=tex}x' \]

DAE:

\[ `\tilde{x}`{=tex}`\rightarrow `{=tex}x \]

The DAE receives a corrupted input but must reconstruct the original
clean input.

------------------------------------------------------------------------

## Q15. Why does a denoising autoencoder learn more than simply copying?

**Answer:** Because the input is corrupted. The model cannot simply copy
what it sees and must learn structure that allows it to recover the
original data.

------------------------------------------------------------------------

## Q16. Why does penalizing the derivative in a Contractive Autoencoder reduce sensitivity?

**Answer:** The derivative measures how strongly the representation
changes with the input. Penalizing a large derivative encourages:

\[ `\frac{\partial h}{\partial x}`{=tex} \]

to be small, making the representation insensitive to small input
changes.

------------------------------------------------------------------------

## Q17. What is the difference between DAE and CAE?

**Answer:**

**DAE:** learns to reconstruct clean data from corrupted data.

**CAE:** explicitly penalizes the sensitivity of the representation to
changes in the input.

------------------------------------------------------------------------

## Q18. Why can a single huge hidden layer be inferior to multiple layers?

**Answer:** Although one sufficiently large layer can theoretically
approximate complex functions, it may require too many units and can
generalize poorly. Multiple layers can represent complex functions more
efficiently.

------------------------------------------------------------------------

## Q19. What is the difference between (h=f(x)) and (p(h\|x))?

**Answer:**

\[ h=f(x) \]

produces a specific representation.

\[ p(h\|x) \]

defines a distribution of possible representations.

------------------------------------------------------------------------

## Q20. What is the fundamental difference between deterministic and stochastic autoencoders?

**Answer:**

Deterministic:

\[ x`\rightarrow `{=tex}h`\rightarrow `{=tex}x' \]

Stochastic:

\[ x`\rightarrow `{=tex}p(h\|x)`\rightarrow `{=tex}p(x\|h) \]

The stochastic version models distributions instead of fixed
transformations.

------------------------------------------------------------------------

## Q21. Does having an encoder distribution and decoder distribution automatically mean there is one consistent joint distribution?

**Answer:** No. The encoder and decoder distributions are not
automatically guaranteed to be compatible conditionals of one joint
distribution.

------------------------------------------------------------------------

# Final Mental Model

The entire PDF can be reduced to one progression:

``` text
Basic Autoencoder
       ↓
Learn a compressed representation
       ↓
Undercomplete AE
       ↓
Prevent trivial copying with a bottleneck
       ↓
Capacity problems appear
       ↓
Regularization
       ↓
Sparsity / robustness / contractiveness
       ↓
Denoising AE
       ↓
Contractive AE
       ↓
Stochastic representations
       ↓
VAE / latent-variable generative models
       ↓
Structured representation spaces
       ↓
Generate and manipulate new data
```

**Central idea:**

> An autoencoder is not fundamentally about reconstructing the input.
> The reconstruction objective is the mechanism used to force the
> network to learn a useful representation of the underlying data.
