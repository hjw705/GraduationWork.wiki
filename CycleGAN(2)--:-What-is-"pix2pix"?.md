To understand "CycleGAN", we need to understand "pix2pix" firstly.
Because the lab which researches cycleGAN makes "pix2pix".

# pix2pix
### pix2pix : pixel to pixel
This means literally that it changes one pixel to other pixel.
It is used to replace black-and-white photographs with color photographs, generate real images for labelled inputs, or create complete outputs from inputs with edges only.


### pix2pix loss function
![pixpix loss](https://user-images.githubusercontent.com/64125735/118709899-8997ec80-b858-11eb-85ac-ca2263599874.png)
pix2pix define the loss function by combining pixel level loss and GAN loss.
Using both two loss function, the performance is improved.

* pixel loss function : minimize the difference between pixel level.
![pix2pix-level loss](https://user-images.githubusercontent.com/64125735/118708304-856acf80-b856-11eb-98e6-dca8a7682cfa.png)

As seen as above picture, the difference between two image, output and ground truth, is obvious. It means that person can distinguish. At this point, they think that if person can distinguish, deep learning may also be able to distinguish. So, pix2pix use the GAN as neural network that distinguish the difference of two image.

* GAN loss function
They explain that the loss function of G is not always a fixed formula, but rather a loss function that must overcome the moving target of D. 
![GAN loss function](https://user-images.githubusercontent.com/64125735/118709098-86e8c780-b857-11eb-8bbb-1330e324c9b0.png)


### pix2pix limitation
### : training data must exist as a pair.
: While it is easy to configure a training dataset to replace black-and-white photographs with color photographs, it is practically impossible to configure a dataset to replace artists' paintings with real images. **In order to overcome these limitations, cycle GAN came out.**

Reference : https://velog.io/@chy0428/CycleGAN