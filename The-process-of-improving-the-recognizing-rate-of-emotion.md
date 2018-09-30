
#  1 Overview 
The wiki introduces the solution of improving the algorithm of recognizing emotion. Instead of training the image by the neural network, The neural network is hard to perceive the difference between emotional expressions. So I want to Calibrate face images and transfer the image data to label data and try to train the label data to sort different expressions.

# 2 Many problems to solve
## 2.1 Get the Facial landmark localization
The first things that we need to do are finding people's facial organ. Such as the nose, mouth, eyes and etc. I choose to apply an algorithm based on c++ library.

