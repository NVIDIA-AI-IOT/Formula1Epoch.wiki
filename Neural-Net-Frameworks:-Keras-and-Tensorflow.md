# Keras

[Keras](https://keras.io/) is a user-friendly API and framework we found that's built on top of Google's [Tensorflow](https://www.tensorflow.org/), or alternatively the [Theano](http://deeplearning.net/software/theano/) library. We found that it's really easy to create networks, debug them, and deploy them at quite a high level. Transfer learning is also made easy by the ability to save and load pre-trained 'h5' models. We found that at a lower level, however, and especially for advanced programmers, Tensorflow might be better for fine-tuning.

## Installation + Dependencies

Finally, a library that's easy to install on the Jetson! No, but seriously, a simple 'pip install keras' does the trick! Keras will natively install the Theano library along with it along with Scipy, and that makes it easy to code in Keras right off the bat. To run the Jetson GPU with Tensorflow, it's as easy as just running the code! However, with Theano, you have to pass in some simple [flags](http://deeplearning.net/software/theano/tutorial/using_gpu.html) to properly run the GPU. 

### Issues with Keras
Sometimes, Scipy will give you a compile error for version 0.19.0. If so, delete the installation cache for Scipy and install an old version of Scipy beforehand like 0.17.0 or 0.14.0. 

Theano shouldn't have any errors unless you call the flags wrong. There will be a warning saying something along the lines of 'this version of cuda is deprecated' but don't pay attention to it.

### Installation of Tensorflow

We recommend you follow this tutorial: https://syed-ahmed.gitbooks.io/nvidia-jetson-tx2-recipes/content/first-question.html for the TX2 and this: https://github.com/jetsonhacks/installTensorFlowTX1 for the TX1. There are a lot of random bugs that happen sometimes depending on how you configured the Jetson beforehand. Usually, these are related to missing symbolic links or the absence of files from the proper root directory within the Jetson. If this doesn't work, Theano is always a great option! In fact, **Epoch** uses a Theano backend due to bugs within the Tensorflow installation.

## Our Network in Keras

Our network is inspired by this steering [autopilot](https://wroscoe.github.io/keras-lane-following-autopilot.html) tutorial from the DonkeyCar DIY racecar model. They built a simple convolutional neural network, which we took inspiration from for our own work. We heavily changed the concept behind it for our own work, adding different layers with different outputs to create our final network. In <one of the> branches, you will find all the different networks we created and tested. 

### The Image Network
We ended up using the <> layer CNN with a fully-connected dense layer and a tangent-inverse output neuron that corresponded to a turn value between -1 and 1 for our 