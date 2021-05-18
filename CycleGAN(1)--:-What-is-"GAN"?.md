We use **"cycleGAN"** to implement dogji.
So, in this page, we explain about GAN first.

# What is GAN?
## GAN : ‘Generative Adversarial Network’

1. **'Generative'** means the generation model of the GAN. A generative model is a model that produces a **plausible fake.**
1. **'Adversarial'** means that GAN advances **two models competing against each other in adversarial.**
: The purpose of the "generator" is to deceive the discriminator by creating plausible fake data, and the purpose of the discriminator is to distinguish between fake and real data created by the generator. By learning the two together, you can get a generator that creates a fake that is indistinguishable from the real thing. **This is the core idea of GAN: Adversarial Training.**
1. **'Network'** means that this model is made of either **Artificial Neural Network or Deep Learning.**

### GAN architecture by our team
<img width="867" alt="GAN architecture own image" src="https://user-images.githubusercontent.com/64125735/118682244-3bc0bb80-b83b-11eb-82d5-ecfc8e730947.png">

### GAN result 
<img src="https://user-images.githubusercontent.com/64125735/118679989-55610380-b839-11eb-91a1-9e6fde734f33.png" width = "40%">
<img src="https://user-images.githubusercontent.com/64125735/118679916-44b08d80-b839-11eb-8035-105734deb471.png" width = "40%">


# GAN examples
### 1. DCGAN : Deep Convolutional GAN
![DCGAN](https://user-images.githubusercontent.com/64125735/118680100-69a50080-b839-11eb-86e6-1d86af1d03de.png)
_Characteristics of DCGAN_

**1. Use "Convolution" and "Transposed Convolution(Fractional-Strided Convolution)" for generating Network**
: This means that DCGAN excludes pooling layer for remaining location information of image to generate new image.

**2. Use "Batch normalization"**
: It serves to adjust the mean and variance when the input data distribution of layers is skewed. This plays an important role in helping learning to be stable by making back-propagation easily transmitted to each layer.

**3. Through experiments, use efficient optimization technology and layer for each section**
: ReLU was used for all layers of the generator, and LeakyReLU for all layers of the discriminator.

### DCGAN result
![DCGAN result](https://user-images.githubusercontent.com/64125735/118680117-6b6ec400-b839-11eb-8d9d-d811f21141e8.png)

### 2. cGAN : Conditional GAN
![cGAN](https://user-images.githubusercontent.com/64125735/118680127-6d388780-b839-11eb-8f2b-74b2e6d298a9.png)

This model is used when we want to transform existing images into images in other areas. 
For example, color a sketch, make a black-and-white photo into a color, or change a day photo into a night photo, etc.

**Input value**
: While the constructor of a conventional GAN receives a random vector as input, the constructor of cGAN receives the image to be transformed**** as input. The constructor then outputs a modified image that fits the input image.

### cGAN result
![cGAN result](https://user-images.githubusercontent.com/64125735/118680143-6f9ae180-b839-11eb-9f3c-47d9905f8255.png)


# GAN's limitations
### 1. Mode Collapse
: For GAN learning to work well, similar levels of generator and discriminator must evolve little by little together. But if one side becomes too powerful, this relationship breaks down and GAN's learning doesn't take place.
### 2. Difficult to generate "text"
: Although there are many success stories of GAN in the field of image and audio, it is difficult to find success stories of GAN in the problem of generating natural languages such as English and Korean. This is because "text" data is not continuous like image data.

Reference : https://dreamgonfly.github.io/blog/gan-explained/