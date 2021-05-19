# Why cycleGAN?
In [CycleGAN(2) : What is "pix2pix"], we introduce about the pix2pix limitation.

[pix2pix limitation](https://github.com/hjw705/GraduationWork/wiki/CycleGAN(2)--:-What-is-%22pix2pix%22%3F#pix2pix-limitation)

So, using "cycleGAN", solve the limitation of pix2pix.

Core idea of "cycleGAN" is changing the style of the picture, but only enough to restore it to the original image. 

In other words, it is not just mapping from the x domain to the y domain, but constraining the return to the input image considering the return.

<img width="724" alt="CycleGAN idea" src="https://user-images.githubusercontent.com/64125735/118803198-08833880-b8de-11eb-9770-df7cf612a4ba.png">

# What is cycleGAN?
To improve the mode-collapse problem, cycleGAN applies two loss functions.

### "adversarial loss"
<img width="604" alt="adversarial loss" src="https://user-images.githubusercontent.com/64125735/118807718-9f062880-b8e3-11eb-9072-f33e56f0eddc.png">

### "cycle consistency loss"
<img width="604" alt="cycle consistency loss" src="https://user-images.githubusercontent.com/64125735/118807707-9ca3ce80-b8e3-11eb-821c-ae6a3490dd1b.png">
This loss function is added to reduce the space of possible mapping functions.
Thanks to this loss function, compared to pix2pix, cycleGAN improved the performance.

## Final objective function
<img width="604" alt="final objective function" src="https://user-images.githubusercontent.com/64125735/118808130-19cf4380-b8e4-11eb-91b9-c327b198d38f.png">

## Network architecture
