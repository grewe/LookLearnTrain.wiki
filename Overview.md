![image](https://user-images.githubusercontent.com/11790686/145138172-93e98854-f1d9-4096-86d9-f2463e27cab3.png)

This work examines how a forced-attention technique can be applied to the task of Video Activity Recognition.   This work describes a system, Look&Learn, that performs early fusion of critical detected areas of attention with the original raw image data for training of a system to detect classes of video activity related to quality.   In particular, this work is applied to the area of exercise analysis which has gained interest in both the sport and home athletic arenas.  This work can be applied to any form of Video Activity Recognition but is compared to previous work, USquat that simply uses raw image data as input for Squat “Quality” Detection.  Squatting was chosen as it is a complicated form of exercise and is often mis performed.  

Look&Learn employs a recurrent neural network design using Convolutional Neural Networks and Long Term Short Term networks. As part of this work a specialized BodyPartCNN was developed as a means to bring attention to important body parts, as a form of “Forced Attention”.  The Look&Learn system employs early Fusion to create  “Look&Learn Forced Attention” images and a sizable video library dataset was developed to train the Look&Learn system. When evaluated on test data, Look&Learn achieved a 98.96% accuracy on average compared to the USquat system which achieved 93.75% accuracy... The Look&Learn model is deployed into our lab’s USquat Android Application for proof of concept.  Results including live application outcomes are demonstrated as well as challenging video results, problems, and areas of future work.




