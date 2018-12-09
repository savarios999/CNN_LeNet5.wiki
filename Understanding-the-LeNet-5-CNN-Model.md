The purpose of this notebook will be to leverage on the CIFAR-10 dataset, and test how effective LeNet-5 can acccurately classify the images. The 1st section of the notebook will be about describing the CIFAR-10 dataset, and also creating a base LeNet5 model and understanding how each layer is processing the images. The 2nd section of the notebook will be about enhancing the base LeNet-5 model, as well as including additional steps for data pre-processing, data augmentation and regularization to get better classification results.

CIFAR-10 is an established image dataset collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton that is used for object recognition. The CIFAR-10 data consists of 60,000 (32×32) color images in 10 classes, with 6000 images per class. There are 50,000 training images and 10,000 test images in the official data. The 10 label classes in the dataset are:
* airplane
* automobile
* bird
* cat
* deer
* dog
* frog
* horse
* ship
* truck

The below code shows 16 sample images from the CIFAR-10 dataset:
Reference: https://appliedmachinelearning.blog/2018/03/24/achieving-90-accuracy-in-object-recognition-task-on-cifar-10-dataset-with-keras-convolutional-neural-networks/

![](https://github.com/savarios999/CNN_LeNet5/blob/master/Image1.png)

We will load the CIFAR0 dataset and also do some simple data pre-processing such as changing the x_train and x_test data type to float32, and also normalizing the data using Z-Score Normalization (Standardization).
We want to ensure that each input pixel has a similar data distribution. This makes convergence faster while training the network. Data normalization is done by subtracting the mean from each pixel, and then dividing the result by the standard deviation.
The below sample images shows how the images look like after normalization.

