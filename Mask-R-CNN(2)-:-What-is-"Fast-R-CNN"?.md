Among the Weakness of R-CNN described earlier, **Fast R-CNN** has come out to **improve 'speed'**.

# What is Fast R-CNN?
## R-CNN vs Fast R-CNN
![RCNNvsFastRCNN](https://user-images.githubusercontent.com/63892688/119293738-fd3d5d80-bc8d-11eb-8a74-a49ce01cc800.png)  
Fast R-CNN is,

- Three models (CNN + SVM + regression) are combined into one.
- Obtain Regions of Interest (RoI) after the CNN process. (using **RoI Pooling**.)

In other words, the biggest difference with R-CNN is that in R-CNN, each selected region goes through CNN, but in Fast R-CNN, **one image goes directly through CNN**.

## Fast R-CNN Architecture
![FastRCNN](https://user-images.githubusercontent.com/63892688/119291819-16dca600-bc8a-11eb-9476-a3077f7cf4cd.png)

1. **Selective search** is performed on the original image to obtain the coordinates of the RoI area.
2. Extract feature maps by passing images to CNN.
3. Project the RoI (obtained from 1) onto the feature map of 2. (RoI configured as a feature map.)
4. Size it with **RoI pooling** and pass through FC layer.
5. Divide into two branches (one **softmax**, the other **Bounding box regression**).

## RoI (Region of Interest) Pooling
A subset of the concept of an SPP layer, which uses **max pooling** to equalize the output size of the result, no matter what RP enters.

![RoI](https://user-images.githubusercontent.com/63892688/119295255-55299380-bc91-11eb-8e3d-fa85f09d0051.png)  
1. To make it a preset H * W size, a grid of (h/H) * (w/H) size is made on the RoI.
2. After splitting RoI to the grid size, max pooling is applied to **extract one value for each grid**.

The h * w size RoI projected onto the feature map is converted to a fixed feature vector of H * W size through the above operation.

## Multi Task Loss
Fast R-CNN devises a **Multi-task Loss Function that optimizes all tasks at once, enabling learning with end-to-end**.   
   
The Multi-task Loss Function consists of:   
![multitastloss](https://user-images.githubusercontent.com/63892688/119296674-5f00c600-bc94-11eb-8a5e-e264cca548dc.png)   
>Lcls is a Softmax function for classification without learning the SVM separately.   
>Lloc is an L1 Loss function for localization.
   
   
End-to-end learning process of Fast R-CNN:   
![FastRCNN_endtoend](https://user-images.githubusercontent.com/63892688/119295993-18f73280-bc93-11eb-9f12-8aec7ec5e89d.png)   

## Problem
![runningtime](https://user-images.githubusercontent.com/63892688/119297544-23ff9200-bc96-11eb-913a-f7e572fdad3f.png)   
Looking at the graph above, we can see that the speed difference between R-CNN and Fast R-CNN is significant. It has been relatively faster by about 10x for learning and 20x for testing. **However, it is important to note that the region proposal extraction time (Selective search time) accounts for most of the test time.** Because Selective search takes a lot of time to calculate using CPU.   
   
> Referance : https://blog.lunit.io/2017/06/01/r-cnns-tutorial/   
> R. Girshick. Fast R-CNN. arXiv:1504.08083, 2015.