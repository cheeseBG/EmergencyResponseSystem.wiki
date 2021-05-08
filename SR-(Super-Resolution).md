Reference: [https://dydeeplearning.tistory.com/4](https://dydeeplearning.tistory.com/4)

## EDSR (Enhanced Deep Residual Networks SR)

This architecture improved performance by removing unnecessary parts from the previously announced convolution residual network (SRResNet).

**_Limitations of recent research_**:
1. Restoration performance is sensitive to even minor structural changes.  
2. In SR, the correlation between different scales is not considered and is considered independent.

**_EDSR Suggestion_**:

1. Delete the parts we don't need. If the network is complex, it is difficult to train, and it is sensitive to loss function settings and model modifications. 
2. During model training, we train a model on a different scale from a pretrained model to utilize the information for each scale (X2, X3, X4).
> When training for x3 scale and x4 scale in the model, if you initialize and train with the parameters of the network pretrained for x2 scale, the following results will be obtained. You can see that the blue line (pretrained x2) converges faster than the green line (random initialization).
 
IMG

**_Proposed Methods_**:
 
IMG

`Removed Batch Normalization from SRResnet`, which used Residual Block.  
Batch normalization hurts fluidity because it normalizes features.  
And since it uses the same memory as the convolution layer, memory usage was reduced by 40% during training when Batch Normalization was not used.  
This means that by reducing the BN, you can build a larger model.  

**_How to increase model performance?_**  

Increasing a parameter by stacking more layers or increasing the number of filters.  
In General CNN Architecture, it is effective to `increase the number of channels` rather than the number of layers.  
But Increasing the number of channels makes training unstable.  
To prevent this, the `Residual scaling factor is set to 0.1` in the Residual Block of Architecture.  
In each residual block, the `constant scaling layers are placed after the last convolution layers`.
 
## Practical Use 

**Code**

    from cv2 import dnn_superres

    try:
        # Create an SR object
        sr = dnn_superres.DnnSuperResImpl_create()

        # Read image
        image = cv2.imread('../../image/input.png')

        # Read the desired model
        path = "EDSR_x3.pb"
        sr.readModel(path)

        # Set the desired model and scale to get correct pre- and post-processing
        sr.setModel("edsr", 3)

        # Upscale the image
        result = sr.upsample(image)

        # Save the image
        cv2.imwrite("../../image/upscaled.png", result)

    except:
        `print("error")

**Result**

IMG

[Input Image] 

IMG
 
[Upscaled Image]
