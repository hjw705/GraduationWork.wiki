# Why cycleGAN?
In [CycleGAN(2) : What is "pix2pix"], we introduce about the pix2pix limitation.

[pix2pix limitation](https://github.com/hjw705/GraduationWork/wiki/CycleGAN(2)--:-What-is-%22pix2pix%22%3F#pix2pix-limitation)

So, using "cycleGAN", solve the limitation of pix2pix.

Core idea of "cycleGAN" is changing the style of the picture, but only enough to restore it to the original image. 

In other words, it is not just mapping from the x domain to the y domain, but constraining the return to the input image considering the return.

<img width="724" alt="CycleGAN idea" src="https://user-images.githubusercontent.com/64125735/118803198-08833880-b8de-11eb-9770-df7cf612a4ba.png">

# What is cycleGAN?
To improve the mode-collapse problem, cycleGAN applies two loss functions.

### 1) adversarial loss
<img width="604" alt="adversarial loss" src="https://user-images.githubusercontent.com/64125735/118807718-9f062880-b8e3-11eb-9072-f33e56f0eddc.png">

### 2) cycle consistency loss
<img width="604" alt="cycle consistency loss" src="https://user-images.githubusercontent.com/64125735/118807707-9ca3ce80-b8e3-11eb-821c-ae6a3490dd1b.png">
This loss function is added to reduce the space of possible mapping functions.
Thanks to this loss function, compared to pix2pix, cycleGAN improved the performance.

## Final objective function
<img width="604" alt="final objective function" src="https://user-images.githubusercontent.com/64125735/118808130-19cf4380-b8e4-11eb-91b9-c327b198d38f.png">

## Network architecture
They use neural style transfer and the architecture that is used for super-resolution(SR) as generative model.

1. Two stride-2 convolutions
2. Several residual blocks ( shortcut, skip connection )
3. Two factionally strided convolutions
4. instance normalization
5. 128*128 image = 6 blocks / 256*256(includes over resolution) = 9 blocks

# Result of own author of cycleGAN
<img width="300" height = "40%" alt="result1" src="https://user-images.githubusercontent.com/64125735/118809173-3b7cfa80-b8e5-11eb-9e76-7b02e0fec873.png">
<img width="300" alt="result2" src="https://user-images.githubusercontent.com/64125735/118809168-39b33700-b8e5-11eb-8c21-41145897e9a1.png" width = "50%">
<img width="583" alt="result3" src="https://user-images.githubusercontent.com/64125735/118809150-34ee8300-b8e5-11eb-9999-2bb611ea4041.png">
<img width="583" alt="result4" src="https://user-images.githubusercontent.com/64125735/118809122-2a33ee00-b8e5-11eb-8b18-0ab306e3b340.png" width = " 40%">

# CycleGAN architecture using our own result
<img width="1521" alt="our result architecture" src="https://user-images.githubusercontent.com/64125735/118865506-f7f1b300-b91b-11eb-9a5b-739bced6e459.png">

Reference : https://comlini8-8.tistory.com/9
