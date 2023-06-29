DLAG (Deep Learning Airfoil Generator) is a deep learning based tool that is able to airfoil contours using a variational autoencoder architecture. 

# Architecture
An encoder is a particular a neural network architecture that aims to generate samples, among the deep generative models that are able to generate content (for example, GANNs). These are based on a bottleneck architecture in which there is a compression stage (encoder), in which the basic features of the input are extracted, and a reconstruction stage (decoder), in which the compressed features extracted before are used to reconstruct the input. These compressed information form what is called the latent space. It is a set of variables (that may or not have physical information) that gather the essential components/features of the input for it to be (re)generated.

The downside of such network is that the latent space is not regularized, which means that a sample taken from it to reconstruct the input may produce non-sense outputs. This is due to the fact that the latent space generated in classic autoencoders is not continuous: it is made of isolated features generated during the training process among which the autoencoder is not able to interpolate to produce a coherent input for the decoder.
Variational autoencoders (VAE) prevent this discontinuity (unregularized latent space) from occurring by generating a latent space based on a normal distribution; this forces the sample (from the latent space) to be structured and coherent with the features extracted during the compression (encoding) stage. 

# Airfoil treatment
An airfoil is a closed contour that must be treated in a specific manner, with the aim to obtain a smooth contour that satisfies the design requirements imposed. As opposed to the project CGAE, in which the aim was to generate random contours with the aid of a VAE, in this project the treatment of the contour of an airfoil has been different, since one of the key things of DLAG is that the architecture has to be able to produce contours at the same time that to satisfy certain design requirements. 
The upper and lower contours can be expressed as a function of the camber and thickness contours:

<img src="https://github.com/dumakey/DLAG-Deep-Learning-Airfoil-Generator-/assets/29286764/839e0c9b-c1ce-41c2-b33a-21f1618d3e6d"  width="140" height="70">

This way, the design process can be split in the design of the camber contour, and the design of the thickness contour. This is the strategy followed in this project in order to simplify the treatment of a closed contour and to avoid discontinuities in the contour that may have arisen had the contour not be split in these two contributions.

## Inputs & outputs
The input of the NN is composed of two parts:
1. Black & white image of the contour to be digested by the network, in an unfolded array structure.
2. One-hot array containing the design parameters to satisfy. The size of this array is the number of design parameters that are available for the moment: 
* Leading edge radius
* Trailing edge angle (the angle between the upper and lower side at the joint point)
* Maximum height of the curve, Zmax
* Chordwise position of the maximum height of the curve, Xzmax
* Minimum height of the curve, Zmin
* Chordwise position of the minimum height of the curve, Xzmin
* Height of the leading edge, Zle
* Height of the trailing edge, Zte
* Slope values (dz/dx) at different chordwise positions (x), in an attempt to control the curvature of the curve
The user can activate **any of these parameters, either only one or more than one**, for each training session.

Thus, a sample of the dataset that will be fed to the network is an array made of of "N" design parameters (as many as the user decide) and (Nh x Nw) pixel intensity value, corresponding to the size of the picture (being Nh the number of pixels in the height direction, and Nw the number of pixels in the width direction).
As for the output of the autoencoder, it will generate an unfolded array of the generated picture, with the same size as the input (Nh x Nw).

<img src="https://github.com/dumakey/DLAG-Deep-Learning-Airfoil-Generator-/assets/29286764/0d705ceb-023e-444d-b263-1bf51ec68444"  width="400" height="300">

Contour of the airfoil 2032c.

<img src="https://github.com/dumakey/DLAG-Deep-Learning-Airfoil-Generator-/assets/29286764/f52147ce-d808-4e07-bfa8-171b1352def4"  width="300" height="200">                        <img src="https://github.com/dumakey/DLAG-Deep-Learning-Airfoil-Generator-/assets/29286764/f97ee077-95cb-499d-bbb7-037dc97b5e8d"  width="300" height="200">

Camber contour of the airfoil 2032c.                  Thickness contour of the airfoil 2032c.

# Training
The most representative training parameters to set up the case are the following:
* Latent dimension
* Hidden layers dimension
* Learning rate
* Number of epochs
* Regularization parameters: L1, L2, dropout
* Batch size
* Activation functions (Relu, LeakyRelu, Elu, Swish, Tanh, Sigmoid)
* Training size (over the whole dataset provided)
* Possibility to add additional datasets, on top of the main one

# Dataset augmentation
Due to the lack of a huge dataset with which to comprehensively train the network, several techniques of data augmentation have been implemented, with the aid of OpenCV. The operations available are the following:
* Rotation
* Filtering
* Flipping
* Zoom
* Image resizing

# Example over a representative dataset
An original dataset made of 900 samples has been used to train the model. In order to cross-validate while training, the dataset was split in three subsets:
* Training dataset, used entirely to train the model. Size: 75% of the original's dataset size.
* Cross-validation dataset, to assess the performance (overfitting/underfitting) of the model while training. Size: 12.5% of the original's dataset size.
* Test dataset, to make predictions once the model is trained. Size: 12.5% of the original's dataset size.

## Results
Down below there are some predicted contours over the set of test samples (unseen contours for the model).
<img src="https://github.com/dumakey/CGAE/assets/29286764/4010c383-9a70-41c3-995a-4462ff3fd770"  width="1200" height="900">

As for the capability of the model to generate new samples (to sample from the latent space), some generated contours are shown hereafter. Even though the images exhibit quite a lot of noise in some cases, the mean contour can be easily identified. Furthermore, there is a good variety of shapes that demonstrate the ability of the encoder to sample in a well structured latent space.
<img src="https://github.com/dumakey/CGAE/assets/29286764/a49f7fe3-17ce-4914-9c58-d9cc38d353f0"  width="1200" height="900">
