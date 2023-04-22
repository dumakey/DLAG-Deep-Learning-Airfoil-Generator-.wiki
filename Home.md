CGVAE (Contour Generator Variational AutoEncoder) is a deep learning based tool that is able to generate contours using a variational autoencoder architecture. 

# Architecture
An encoder is a particular a neural network architecture that aims to generate samples, among the many architectures that are able to generate content (for example, GANNs). These are based on a bottleneck architecture in which there is a compression stage, in which the basic features of the input are extracted, and a reconstruction stage, in which the compressed features extracted before are used to reconstruct the input. These compressed information form what is called the latent space. It is a set of variables (that may or not have physical information) that gather the essential components/features of the input for it to be (re)generated.

The downside of such network is that the internal space that the networks uses to re
