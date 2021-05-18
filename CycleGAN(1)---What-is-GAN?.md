We use **"cycleGAN"** to implement dogji.
So, in this page, we explain about cycleGAN.

# What is GAN?
## GAN : ‘Generative Adversarial Network’

1. 'Generative' means the generation model of the GAN. A generative model is a model that produces a **plausible fake.**
1. 'Adversarial' means that GAN advances **two models competing against each other in adversarial.**
: The purpose of the "generator" is to deceive the discriminator by creating plausible fake data, and the purpose of the discriminator is to distinguish between fake and real data created by the generator. By learning the two together, you can get a generator that creates a fake that is indistinguishable from the real thing. **This is the core idea of GAN: Adversarial Training.**
1. 'Network' means that this model is made of either **Artificial Neural Network or Deep Learning.**

# GAN examples
### DCGAN : Deep Convolutional GAN

### cGAN : Conditional GAN
 

# GAN's limitations
### 1. Mode Collapse
: For GAN learning to work well, similar levels of generator and discriminator must evolve little by little together. But if one side becomes too powerful, this relationship breaks down and GAN's learning doesn't take place.
### 2. Difficult to generate "text"
: Although there are many success stories of GAN in the field of image and audio, it is difficult to find success stories of GAN in the problem of generating natural languages such as English and Korean. This is because "text" data is not continuous like image data.

Reference : https://dreamgonfly.github.io/blog/gan-explained/