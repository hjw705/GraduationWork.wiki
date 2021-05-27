If the main task of R-CNN, Fast R-CNN, and Faster R-CNN introduced so far was object detection, the main task of Mask R-CNN is **instance segmentation**.   
# What is "Mask R-CNN"?
## Mask R-CNN   
![MaskRCNN](https://user-images.githubusercontent.com/63892688/119306212-d0e10b80-bca4-11eb-90ee-40238485bf42.png)   
Mask R-CNN has a structure that added a **classification branch** that predicts the class of an object for RoI (Region of Interest) obtained from the RPN of Faster R-CNN, and a **mask branch** that predicts the segmentation mask parallel to the bbox regression branch that performs the bounding box regression. A mask branch is a form in which a small sized **FCN (Fully Convolutional Network)** is added to each RoI. In order to perform segmentation tasks more effectively, we also added a **RoIAlign layer** that preserves the spatial location of objects.

## FCN : Fully convolutional network (mask branch)   
Semantic Segmentation extracts a part of an image and classifies which class the pixel of this part belongs to (sliding window). However, if the image is divided into small areas like this, the computational amount increases, and efficiency decreases. A technique for solving such a problem is FCN(Fully Convolutional Network).   
   
In general, it consists of four steps:   
![FCN](https://user-images.githubusercontent.com/63892688/119308075-8f059480-bca7-11eb-9965-0a4850264ae7.png)   
   
1. **Convolutionalization**   
    The existing CNN model has two drawbacks.
    1. Loses the spatial/location information of the image.    
    2. the size of the input image is fixed.

    As a method to solve this problem, **the FC layer is converted into a convolutional layer.** Through this, the location information of the input image can be maintained until the end. Also, since all networks are composed of convolutional networks, the size of the input image is not limited.

2. **Upsampling**   
    Convolutionalization has a problem in that the size of the feature map decreases and the thickness becomes thicker as it is downsampled through the convolutional layer. So you have to go through the upsampling process.   
There are various methods of upsampling such as **Bilinear Interpolation**, **Unpooling**, and **Transposed Convolution**.

3. **Skip architecture (Skip layer)**   
    After the above two processes, the feature map is fundamentally too small to still have rough information. Therefore, Skip architecture is used to **combine semantic information from deep layers with apparent information from shallow layers.**

## RoI align   
RoI pooling:   
![roipooling](https://user-images.githubusercontent.com/63892688/119392990-64e5be00-bd0b-11eb-8b06-bc151e3e1889.PNG)   

RoI align:   
![roialign](https://user-images.githubusercontent.com/63892688/119393109-7cbd4200-bd0b-11eb-8804-4afa50b2b545.PNG)   

Before entering the FCN, RoI pooling is performed. In the RoI pooling, all values ​​are not reflected, resulting in an error in pixel values. Therefore, RoI align is used to improve performance.

## Mask R-CNN Loss Function   
![maskRCNN_loss](https://user-images.githubusercontent.com/63892688/119393779-5a77f400-bd0c-11eb-8c32-509d703c052e.png)

> Lcls : Softmax Cross Entropy (loss of classification)   
> Lbox : bbox regression   
> Lmask : Binary Cross Entropy   

## Result of Mask R-CNN   
![maskRCNN_result](https://user-images.githubusercontent.com/63892688/119393855-767b9580-bd0c-11eb-8a22-6374aaa4e1c5.png)

## Network Structures Comparison   
![network_comp](https://user-images.githubusercontent.com/63892688/119394007-aa56bb00-bd0c-11eb-96c2-de255722ed1f.png)

## Mask R-CNN architecture using our own result   
![KakaoTalk_20210525_040153475](https://user-images.githubusercontent.com/63892688/119396069-58fbfb00-bd0f-11eb-8fe7-ee2de0334952.png)
![KakaoTalk_20210525_040128387](https://user-images.githubusercontent.com/63892688/119396071-5a2d2800-bd0f-11eb-9122-fa266fcf91f7.png)

> Reference : J. Long, E. Shelhamer, and T. Darrell. Fully convolutional networks for semantic segmentation. In CVPR, 2015   
> https://mylifemystudy.tistory.com/82