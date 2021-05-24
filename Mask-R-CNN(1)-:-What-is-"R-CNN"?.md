We use **"Mask R-CNN"** to implement dogji.
So, on this page, we explain **R-CNN** first.

# What is R-CNN?
## R-CNN : ‘Regions with Convolutional Neural Network’
![RCNN](https://user-images.githubusercontent.com/63892688/119270621-917cd580-bc38-11eb-82a3-f12e3b0003fa.png)

R-CNN can be divided into three processes.
1. **Extract region proposals (Selective search)** : **Region Proposal** is to locate an object in a given image. The output of the generated region is utilized as the input for the next step. **Selective search** randomly generates bounding boxes, judging similarities, and recognizing objects little by little. It uses bottom-up segmentation and produces approximately 2,000 regions.
1. **Compute CNN features** : In order to fit the input layer of the FC layer, the **warp** process results in a fixed size of 227x227. CNN takes pre-trained models into the image net and uses them after fine turning. CNN is passed on each of the approximately 2000 regions.
1. **Classify regions** : The feature vector created in the preceding process passes the SVM linear classifier as input. It also uses bounding box regression to adjust the object to be centered on the bounding box. (Find out the exact bounding box)

## R-CNN Architecture
![RCNN2](https://user-images.githubusercontent.com/63892688/119289671-fc083280-bc85-11eb-9a8f-b83ec43482e6.png)

## R-CNN Weakness
Since CNN operations are required by the number of region proposals per image, the inference rate is very slow, and the learning process must go through multiple stages in a complex manner.   
   
> Reference : R. Girshick, J. Donahue, T. Darrell, and J. Malik. Rich feature hierarchies for accurate object detection and semantic segmentation. In CVPR, 2014.