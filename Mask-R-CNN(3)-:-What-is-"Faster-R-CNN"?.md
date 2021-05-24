Thus, **Faster R-CNN** improves the inefficiency of the algorithm by **performing Region proposition within the Neural Network (using GPU).**

# What is Faster R-CNN?
## Faster R-CNN Architecture
![FasterRCNN](https://user-images.githubusercontent.com/63892688/119299892-c15cc500-bc9a-11eb-8f04-7382bb8bb3d2.png)   
Faster R-CNN creates faster and more accurate region proposals by designing a **Region Proposal Network (RPN)** that can generate region proposals inside CNNs.

## RPN: Region Proposal Network
![RPN](https://user-images.githubusercontent.com/63892688/119300183-4b0c9280-bc9b-11eb-87ce-427e48857e40.png)   
Faster R-CNN proposed ​​learning a region proposal network (RPN), a network with an object's location as an output using feature map information. For this, a small classification network can be created that receives a small window area of ​​size N * N on the feature map as an input and performs binary classification (checking whether an object exists or does not exist in the area).
   
Bounding box regression is also used to correct the position. To check the existence of objects in all areas in one feature map, the previously designed small N * N area is searched in a **sliding window** method.
   
This operation method can be implemented simply by learning an N * N convolution filter and a 1 * 1 convolution filter for classification and regression.   
    
## RPN anchor   
However, when designing RPN in such a simple way, because the size and proportion of objects present in the image vary, the input of a fixed N * N size alone is not sufficient to accommodate the different sizes and proportions.   
   
![RPN_anchor](https://user-images.githubusercontent.com/63892688/119301264-21ed0180-bc9d-11eb-9842-d1de3f8c1345.png)   
To compensate for these shortcomings, reference boxes k of several predefined sizes and ratios were set, and k boxes were designed to be output at each sliding-window position. This method is called **'anchor'**. If the size of the feature map is W * H, there will be a total of W * H * k anchors in one feature map.

## The learning process of Faster R-CNN   
Faster R-CNN is trained using **Alternating Training**.   
![FasterRCNN_learningprocess](https://user-images.githubusercontent.com/63892688/119302341-e9e6be00-bc9e-11eb-825d-d7d439d0ce0f.png)   

1. Learn RPN using Pre-trained CNN (backbone)
2. Learn Fast R-CNN with proposals generated from RPN learned at 1. (The CNNs used here are independent of 1, and similarly using pre-trained CNN (backbone)).
3. Initialize RPN using Fast R-CNN learned in 2. (At this time, CNN is fixed and only RPN is fine-tuned. Conv layer is shared)
4. Fine-tune Fast R-CNN detector using newly learned RPN generated proposals in 3. (At this time, CNN is also fixed)

## R-CNN vs Fast R-CNN vs Faster R-CNN   
![performance](https://user-images.githubusercontent.com/63892688/119303185-48606c00-bca0-11eb-88d7-ff912d55c068.png)   
According to the table above, speed and performance can be improved at the same time.
   
> Reference : Kaiming He, Georgia Gkioxari, Piotr Dollár, Ross Girshick. Mask R-CNN. 2017
