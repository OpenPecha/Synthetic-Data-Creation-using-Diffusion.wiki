Welcome to the Synthetic-Data-Creation-using-Diffusion wiki!

card - [OCR0042](https://github.com/orgs/OpenPecha/projects/56/views/7?pane=issue&itemId=71395401)

## Prerequisite knowledge:

* python - tensorflow torch
* CNN
* GANs basic
* Diffusion basic
* UNETs

## Background:
Since our Transformer Based OCR model is _data hungry_ it requires millions of image data to be effective unlike other models like LSTMs which may generalise even on smaller data size.
We have data of scriptures that have certain style to it throughout. Some scriptures have only few lakhs of images in it.
while few lakhs of data might not be enough for our Transformer based OCR, it may be enough to create a generative ai model. This way we may train a generative model on our data and then create millions of synthetic data from it.
this way we can drastically improve our TrOCR.


## Experiments and its Outcomes:

- [x] Simple Diffusion model on glyphs

 Works great! Can be used to create diverse fresh high quality glyphs each time.

- [x] Simple UNET model for img2img translation

Difficult to produce good quality realistic images that resemble LK dataset. Content of input image is kept, but style is not transferred. 

- [x] Conditional DDPM model with Img condition

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

- [x] Conditional DDPM model with vector condition

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

- [x] Diffusion with discriminator model

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

- [x] Diffusion with OCR loss model

Code has been written but not run with google vision OCR. Not enough testing done on this.


LK dataset refers to the (1.5 lakh) Lhasa Kanjur dataset present in the monlam ai AWS.

When running these codes, you will need to download the LK dataset separately from AWS. You will need to ask for permission.



## Detailed Summary of each experiment:
### - Simple Diffusion model on glyphs

 Diffusions are known best for its ability to produce realistic, diverse, high quailty images.
 So we do just that and create the good quality glyph images with all the properties above.

 Using 6k images of derge and pacing glyphs(You will need to ask for this dataset), we train this simple ddpm. 
 The code written is on simple ddpm, so it produces random glyphs each time. This was done to just test out the quality of images produced. 

 If we want to follow this method of creating sentence image by appending glyph images, then first step will be to use conditional ddpm model, this will give us control of which glyph is printed. And since simple ddpm is producing good images, its sure cddpm will do the same.


### - Simple UNET model for img2img translation

We try out a simpler model of UNETs. Aim was to do image translation from monlam font generated transcription image to LK style image.

Problem we face is the loss function:
If we just use MSE, it does pixel wise comparison. But since the character of input image doesn't align with its corresponding character in the LK images due to image distortion, spacing, human errors, etc, pixel wise comparison does poorly as machine can't learn properly to relate which character of input corresponds to which in LK image. 
Model produces entirely black images on training with just MSE loss

Thus we use pretrained VGG model for perceptual loss. This compares high level features of 2 images. 
Using just perceptual loss doesn't work well. As VGG is trained mainly to compare images of objects, art work, etc, and not texts.

Best result is produced when using combined loss with MSE to Perceptual ratio as 1:10 or 1:100.
Image produced has the content of input image and some wavy noisy feature to it. 
It is far from the style of LK dataset.

But one possible solution may be to modify the dataset. If we use annotators to align the computer font image characters with the one in LK image, then we can make use of MSE loss properly as pixel wise comparison will be valid then.

### - Conditional DDPM model with Img condition

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

Model learns to generate realistic images after seeing so many LK images. It produces random words.
It doesn't make use of the condition at all. This might be because the problem of producing sentences may be too complex.
Maybe we can try it on words first.

### - Conditional DDPM model with vector condition

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

Model learns to generate realistic images after seeing so many LK images. It produces random words.
It doesn't reflect the contents of condition at all. This might be because the problem of producing sentences may be too complex.
Maybe we can try it on words first.

### - Diffusion with discriminator model

Can produce realistic images that closely resembles LK dataset, but fails to reflect the content of condition.

### - Diffusion with OCR loss model

Code has been written but not run with google vision OCR. Not enough testing done on this.

On trying cddpm we saw above most were producing good images but without the content of input.
This might be because the loss function is not incentivised to produce content of input condition. We were using MSE loss function above which incentivises to produce realistic images and doesn't focus on input condition to be reflected. We were just hoping the model will learn on its own to reflect the input content, but after testing them we now know model is not doing it.

So we come up with a better loss function which has more incentive to reflect condition content.
We use OCR to detect the characters printed by the model along with MSE. and then back propagate to reduce the distance of the input condition text and the generated text.

This is yet to be tested with google vision OCR. We need to try it.
