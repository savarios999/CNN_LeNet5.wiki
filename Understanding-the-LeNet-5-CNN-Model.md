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

Let's use this as a common function to display sample images throughout the notebook.
```
from matplotlib import pyplot
from keras.datasets import cifar10 
from keras.models import model_from_json
from scipy.misc import toimage
from PIL import Image

def show_imgs(X):
    pyplot.figure(1)
    k = 0
    for i in range(0,4):
        for j in range(0,4):
            pyplot.subplot2grid((4,4),(i,j))
            pyplot.imshow(Image.fromarray(X[k]))
            pyplot.axis('off')
            k = k+1
    # show the plot
    pyplot.show()
 
(x_train, y_train), (x_test, y_test) = cifar10.load_data()
show_imgs(x_test[:16])
```
![](https://github.com/savarios999/CNN_LeNet5/blob/master/Image1.png)
