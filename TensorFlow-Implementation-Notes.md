# Notes on PixelRNN implementation in TensorFlow

## Network Architecture 
https://github.com/carpedm20/pixel-rnn-tensorflow/blob/master/network.py

An instance of **Network** class accepts the following inputs:
- conf : a dictionary for configuration to specify the number of hidden units, model architecture, time steps to unroll in recurrent neural nets, etc.   
- height : height of the images that you want to generate 
- width : width of the images
- channel : 

- data_format is for GPU usage. 

- self.l is a dictionary variable to store input data.
-- self.l["inputs"], self.l["normalized_inputs"]

- "scope" variable is for visualization purpose later when one wants to check the network architecture in TensorBoard, which is a native tensorflow visualization tool.

## The First Layer : Convolutional Neural Net 

- Input: self.l["normalized_inputs"] 
- Filter size: [7, 7] 
- 

# Member Functions in Network class

## def predict(self, images)

If you feed an image to this function, it will return "output", which is ----/

## def test(self, images, with_update=False)

will output loss of the network with respect to the input images. 
If with_update=True, then the parameters of the network will be updated. 
If False, it won't. So in the training phase, you want to use "True" and in the testing phase, you want to use "False".

## def generate(self)

This function consists of two for loops. Say we want to generate 100 x 200 pixel images. 
It will loop over row by row to "generate" each pixel, conditioned on the previous pixels of this image. 
 
# Reference 

https://github.com/carpedm20/pixel-rnn-tensorflow
