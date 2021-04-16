**In task 1**


We are taking data using cifar10.load_data() , then normalized data using .astype("float32") , and did one hot encoding , later created a network ,then added conventional2D layer, which creates conventional kernel which takes layers input and helps to produce a tensor of outputs ->we should compile the model and train it. then after check accuracy as shown below before adding layers and dropout

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/1a.JPG)

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/1b.JPG)

In below code , we have added different conventional layers , and drop out in order to make sure it wont get over fitted , and flatten it , so that it converts all dimension to 1D , and continuously adding 64 and 128 feature maps

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/2a.JPG)

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/2b.JPG)

-> now after fitting data, the accuracy changes as shown below

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/2d.JPG)

Task 2
Here, we are checking the actual image label with predicted label by taking first 4 images from the saved model , as shown below

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/task2-1.JPG)

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/task2-2.JPG)


Task 3
Here , we are taking history object and then plotting accuracy and loss using keys present in that object as shown below


![](https://github.com/Sree261eee/ML4/blob/main/screenshot/1c.JPG)


![](https://github.com/Sree261eee/ML4/blob/main/screenshot/2c.JPG)

At last we are saving this model as shown above code

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/Bonus.JPG)

![](https://github.com/Sree261eee/ML4/blob/main/screenshot/Bonus1.JPG)

Here I Have attached video link: https://youtu.be/XkXTAA5Gmt4

Thank You