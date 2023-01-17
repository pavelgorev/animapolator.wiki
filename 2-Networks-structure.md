To be described later, the circuit will be later too.
In short, the networks are based on Unet encoders-decoders.

The images are encoded using a Unet-encoder. In the meantime, the text is encoded using an RNN text encoder. 
Then, the encoded image and the encoded text are mixed using a fully-connected layer. This state is then decoded using a Unet-decoder.

For the interpolator, there are two input images (and two Unet-encoders), and one output images.
For the edges generator, there are one input image and two output images (two Unet-decoders).