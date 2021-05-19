# Why cycleGAN?
In [CycleGAN(2) : What is "pix2pix"], we introduce about the pix2pix limitation.

[pix2pix limitation](https://github.com/hjw705/GraduationWork/wiki/CycleGAN(2)--:-What-is-%22pix2pix%22%3F#pix2pix-limitation)

So, using "cycleGAN", solve the limitation of pix2pix.

Core idea of "cycleGAN" is changing the style of the picture, but only enough to restore it to the original image. 

In other words, it is not just mapping from the x domain to the y domain, but constraining the return to the input image considering the return.

<img width="724" alt="CycleGAN idea" src="https://user-images.githubusercontent.com/64125735/118803198-08833880-b8de-11eb-9770-df7cf612a4ba.png">