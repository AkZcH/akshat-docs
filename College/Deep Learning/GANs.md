## 1. What is a GAN?

A Generative Adversarial Network (GAN) is a method for training deep
generative models.

It consists of two neural networks:

-   **Generator (G)**: generates samples from random noise.
-   **Discriminator (D)**: tries to distinguish real samples from
    generated samples.

The two networks are trained against each other:

-   G tries to generate samples that look real.
-   D tries to correctly classify real and generated samples.

The overall goal is for the generator distribution to approximate the
real data distribution:

$$
p_G(x) \sim p_{data}(x)
$$

The PDF uses the analogy of **counterfeiters vs police**: - Generator =
counterfeiter - Discriminator = police

Both are differentiable networks and are trained using backpropagation.

------------------------------------------------------------------------

## 2. What does "generative" mean?

The generator is not simply memorizing individual training examples.

The goal is for the generator to learn a distribution that resembles the
real data distribution.

For example, for a face dataset:

-   Real distribution: many different human faces.
-   Learned generator distribution: should produce many realistic faces
    resembling the real distribution.

------------------------------------------------------------------------

## 3. How does the Generator learn?

The generator receives a random noise vector:

$$
z \sim p_z(z)
$$

and produces:

$$
G(z)
$$

The generated sample is passed to the discriminator.

The discriminator produces feedback indicating how likely the sample is
to be considered real.

This feedback is differentiable, so gradients can be propagated backward
through D and into G.

Important point:

**D's parameters can be frozen while its computational graph still
passes gradients back to G.**

------------------------------------------------------------------------

## 4. GAN Objective

The original GAN objective is:

$$
\min_G \max_D V(D,G)
$$

where:

$$
V(D,G)
=
\mathbb{E}_{x\sim p_{data}}
[\log D(x)]
+
\mathbb{E}_{z\sim p_z}
[\log(1-D(G(z)))]
$$

### Discriminator

D wants:

-   Real sample → `D(x) = 1`
-   Generated sample → `D(G(z)) = 0`

For the real term:

$$
\log D(x)
$$

is maximized when:

$$
D(x)=1
$$

For the generated term:

$$
\log(1-D(G(z)))
$$

is maximized when:

$$
D(G(z))=0
$$

The maximum value of these logarithmic terms is **0**.

### Generator

In the original formulation presented in the PDF, G minimizes:

$$
\mathbb{E}_{z\sim p_z}
[\log(1-D(G(z)))]
$$

G therefore tries to make:

$$
D(G(z)) \rightarrow 1
$$

because that makes the expression smaller.

------------------------------------------------------------------------

## 5. Alternating Training

GAN training alternates between D and G.

### Step 1: Train D

1.  Sample real data.
2.  Sample random noise `z`.
3.  Generate fake samples using G.
4.  Give real and fake samples to D.
5.  Update D using backpropagation.
6.  Keep G fixed during this update.

D learns:

$$
real \rightarrow 1
$$

$$
fake \rightarrow 0
$$

### Step 2: Train G

1.  Sample random noise.
2.  Generate fake samples.
3.  Pass them through D.
4.  Keep D's parameters fixed.
5.  Backpropagate the discriminator feedback through D into G.
6.  Update G.

The purpose of freezing D here is to optimize G against the **current
discriminator** rather than changing both players simultaneously.

------------------------------------------------------------------------

## 6. Why GANs Are Adversarial

G and D continuously adapt to each other.

If G improves:

> D must improve to detect the better fakes.

If D improves:

> G must improve to generate samples that can fool D.

G does not directly observe the real data distribution. It receives
information about it indirectly through D's feedback.

------------------------------------------------------------------------

## 7. DCGAN

**DCGAN = Deep Convolutional Generative Adversarial Network.**

The main architectural change is:

-   Original GAN → MLP-based networks
-   DCGAN → CNN-based networks

The underlying GAN framework remains the same.

CNNs are useful for images because they learn spatial features and
feature maps.

The PDF also presents DCGAN as including training tricks intended to
improve stability.

------------------------------------------------------------------------

## 8. Latent Space and Latent Interpolation

The generator maps a latent noise vector into data space:

$$
z \rightarrow G(z)
$$

The PDF demonstrates **latent interpolation**.

If we have two latent vectors:

$$
z_1,\ z_2
$$

and gradually move from `z₁` to `z₂`, the generated samples should
gradually transition from the characteristics of the first generated
sample toward those of the second.

Conceptually:

$$
z_1 \rightarrow intermediate\ z \rightarrow z_2
$$

This shows that the latent space can contain meaningful structure.

------------------------------------------------------------------------

## 9. Understanding CNN Feature Maps

The PDF investigates which CNN activations or feature maps correspond to
semantic concepts such as a **window**.

The process described is roughly:

1.  Identify activations associated with a concept.
2.  Use logistic regression to identify a feature map representative of
    that concept.
3.  Remove that feature map.
4.  Observe the effect on generated images.

If removing a feature map causes windows to disappear or become
distorted, that provides evidence that the feature map encodes
window-related information.

------------------------------------------------------------------------

## 10. Vector Arithmetic in Latent Space

The PDF also shows vector arithmetic with generated faces.

The key idea is:

**latent vector arithmetic can correspond to changes in generated
features.**

The PDF presents this as an empirical observation rather than giving a
detailed mathematical derivation.

------------------------------------------------------------------------

# GAN Training Problems

## 11. Non-Convergence

GAN training differs from ordinary single-player optimization.

In ordinary optimization:

> One objective is optimized toward a minimum.

In GANs:

> Two players continuously influence each other's objectives.

D maximizes its objective while G minimizes it.

Therefore:

$$
G \rightarrow D \rightarrow G \rightarrow D \rightarrow \cdots
$$

The players can keep adapting to each other instead of reaching a stable
point.

### Toy example

The PDF uses:

$$
\min_x \max_y V(x,y)=xy
$$

The updates can cycle instead of converging to a fixed point.

Even a small learning rate does not necessarily remove this behavior.

The deeper issue is that GAN training is a **two-player game**, and
standard SGD is not specifically designed to find a Nash equilibrium.

------------------------------------------------------------------------

## 12. Mode Collapse

Mode collapse occurs when G produces realistic samples but with **very
little diversity**.

Example:

Real data: - thousands of different faces.

Generator: - repeatedly produces only a few similar faces.

The individual samples may look realistic, but the generator fails to
cover the diversity of the real distribution.

Important distinction:

-   **Non-convergence** = training may keep cycling instead of settling.
-   **Mode collapse** = generated samples lack diversity.

Mode collapse is not simply "overfitting."

------------------------------------------------------------------------

## 13. Mini-Batch GANs

Mini-batch GANs are proposed as a way to reduce mode collapse.

Instead of judging each generated sample completely independently, D
receives information about a whole batch.

This allows D to detect diversity.

For example:

**Real batch:** - samples are diverse.

**Collapsed fake batch:** - samples are too similar.

If D can detect this lack of diversity, G receives pressure to produce
more diverse samples.

The PDF describes extracting features that capture diversity, such as
the **L2 norm of pairwise differences**, and providing these features to
D along with the image.

------------------------------------------------------------------------

# Advantages of GANs

The PDF lists these advantages:

1.  **Sampling is straightforward.**
2.  **No maximum likelihood estimation is required.**
3.  The generator never directly sees the training data, making it
    robust to overfitting.
4.  GANs empirically do well at capturing modes of the data
    distribution.

### Straightforward sampling

After training:

$$
z \sim p_z
$$

then:

$$
G(z) \rightarrow sample
$$

So generating a new sample is simply a forward pass through G.

### No explicit likelihood calculation

GANs do not need to explicitly calculate and maximize:

$$
P(X)
$$

Instead, they learn through the adversarial game between G and D.

This also creates a limitation:

**GANs are good at sampling, but explicit probability estimation for a
specific sample is not straightforward.**

------------------------------------------------------------------------

# Important Distinctions

## Sampling vs Probability

### Sampling

Draw a noise vector from the noise distribution and generate a sample:

$$
z \sim p_z
$$

$$
G(z) \rightarrow x
$$

### Probability estimation

Ask how likely a particular sample is under the learned distribution:

$$
P(X=x)
$$

These are different tasks.

Also, `D(x)` should not be confused with `P(X=x)`.

`D(x)` represents the discriminator's probability that `x` came from the
real data rather than the generator.

------------------------------------------------------------------------

# Proposed Solutions Mentioned in the PDF

The PDF lists:

1.  **Mini-batch GANs**
2.  **Supervision with labels**
3.  **Unrolled GANs**
4.  **W-GANs**

The PDF does not explain the mechanics of the last three in detail, so
they should not be treated as fully covered concepts from this
particular study session.

------------------------------------------------------------------------

# Complete Conceptual Flow

A compact view of the GAN:

``` text
Random noise z
      |
      v
 Generator G
      |
      v
 Generated sample
      |
      v
 Discriminator D <----- Real sample
      |
      v
 Feedback
      |
      v
 Update Generator
```

Meanwhile, D itself is trained to distinguish:

``` text
Real    -> 1
Fake    -> 0
```

The adversarial loop is:

``` text
G improves
   ↓
D adapts
   ↓
G adapts
   ↓
D adapts
   ↓
...
```

This interaction is what makes GANs powerful, but it is also what makes
their training difficult.

------------------------------------------------------------------------

# Questions and Answers

## Q1. What is a GAN?

**Answer:** A system with two networks, a generator that produces
samples and a discriminator that distinguishes real samples from
generated samples.

## Q2. Why is it called adversarial?

**Answer:** G and D have opposing objectives. G tries to fool D, while D
tries to detect G's samples.

## Q3. What does the generator learn?

**Answer:** A distribution that approximates the real data distribution:

$$
p_G(x) \approx p_{data}(x)
$$

## Q4. What does the generator take as input?

**Answer:** A sample from a noise distribution, usually represented as
`z`.

## Q5. What feedback does D give G?

**Answer:** A differentiable signal representing how likely the
generated sample is to be considered real.

## Q6. What does D want for real and fake samples?

**Answer:**

``` text
Real -> 1
Fake -> 0
```

## Q7. Why is `log D(x)` useful?

**Answer:** It is maximized when `D(x)=1`.

## Q8. Why is `log(1-D(G(z)))` useful for D?

**Answer:** It is maximized when `D(G(z))=0`.

## Q9. What does G try to achieve?

**Answer:** G tries to make D believe generated samples are real:

$$
D(G(z)) \rightarrow 1
$$

## Q10. Why is D frozen while training G?

**Answer:** To optimize G against the current discriminator while
keeping D's parameters unchanged. Gradients still pass through D into G.

## Q11. What happens if G improves?

**Answer:** D has to improve its ability to detect the better generated
samples.

## Q12. What happens if D improves?

**Answer:** G receives stronger feedback and must generate better
samples.

## Q13. What is the main difference between GAN and DCGAN?

**Answer:** DCGAN replaces the MLP-style architecture with CNN-based
networks.

## Q14. Why are CNNs useful for images?

**Answer:** CNNs learn spatial features and feature maps from images.

## Q15. What happens during latent interpolation?

**Answer:** Moving from `z₁` toward `z₂` causes generated images to
gradually transition from the characteristics of the first sample toward
those of the second.

## Q16. Why remove a feature map associated with a window?

**Answer:** To observe whether removing that feature map causes the
window-related structure to disappear or change, providing evidence
about what the feature map represents.

## Q17. What is non-convergence?

**Answer:** G and D keep adapting to each other without settling at a
stable equilibrium.

## Q18. What is mode collapse?

**Answer:** G produces realistic samples but with insufficient
diversity, repeatedly generating only a small subset of possible
outputs.

## Q19. Why is mode collapse bad?

**Answer:** The generator fails to represent the diversity of the real
data distribution.

## Q20. How do mini-batch GANs help?

**Answer:** They let D examine diversity across a batch. If generated
samples are too similar, D can detect the lack of diversity and pressure
G to diversify.

## Q21. What can D compare within a batch?

**Answer:** Features capturing differences between samples, including
the L2 norm of pairwise differences.

## Q22. Why can GAN training fail to converge even with a small learning rate?

**Answer:** The problem comes from the dynamics of the two-player game.
The updates can cycle instead of settling.

## Q23. Why can't GAN training simply be treated like ordinary optimization?

**Answer:** Because two entities continuously influence each other's
objectives.

## Q24. What is straightforward about GAN sampling?

**Answer:** Sample random noise and pass it through G:

$$
z \rightarrow G(z)
$$

## Q25. What is the limitation regarding `P(X)`?

**Answer:** GANs do not provide a straightforward way to calculate the
probability of a specific sample under the learned distribution.

## Q26. Is `D(x)` the same as `P(X=x)`?

**Answer:** No. `D(x)` represents the discriminator's probability that
`x` came from the real data rather than the generator. It is not the
explicit probability of `x` under the data distribution.

## Q27. What four solutions does the PDF mention?

**Answer:**

1.  Mini-batch GANs
2.  Supervision with labels
3.  Unrolled GANs
4.  W-GANs

------------------------------------------------------------------------

# Core Takeaways

If only the essentials are remembered:

1.  **G generates.**
2.  **D discriminates.**
3.  **G learns through D's differentiable feedback.**
4.  **G and D have opposing objectives.**
5.  **GANs learn a data distribution rather than simply copying
    samples.**
6.  **DCGAN uses CNN-based architectures.**
7.  **Latent interpolation produces gradual changes in generated
    outputs.**
8.  **Feature-map removal can reveal what features the network has
    learned.**
9.  **Non-convergence comes from the dynamics of the two-player game.**
10. **Mode collapse means realistic but insufficiently diverse
    outputs.**
11. **Mini-batch GANs use batch-level diversity to fight mode
    collapse.**
12. **GANs make sampling easy but explicit probability estimation
    difficult.**
