# Summary Report – Deep Learning Practical Exam Set C

This report template is provided for completion after running the notebook. Replace the bracketed prompts with your actual measured results and observations. Do not report target accuracy values as achieved results.

The practical exam covered five areas of deep learning and computer vision. The ANN task used the Wine Recognition dataset, containing 178 samples, 13 chemical features and three classes. The model used two hidden Dense layers with 16 and 8 neurons and a three-neuron Softmax output. The achieved test accuracy was [insert actual accuracy]. The training and validation accuracy/loss curves and confusion matrix are saved in the outputs folder.

The OpenCV task used five images. Each image was resized and processed through HSV conversion, blue colour masking, erosion followed by dilation, and Sobel edge detection. Haar-cascade face detection was run on all five images. The number of faces detected in each image was [insert actual counts]. This task demonstrated how classical image-processing operations can extract visual information without training a neural network.

The CNN task used 20,000 MNIST training images and 4,000 test images. A CNN was trained and compared with a fully connected ANN baseline. The CNN test accuracy was [insert result], while the ANN test accuracy was [insert result]. The comparison included parameter counts, a confusion matrix, incorrect predictions and feature maps from the first convolution layer.

The GRU task used Melbourne daily minimum temperature data. The first 80% of the time series was used for training and the last 20% for testing, without shuffling. Thirty previous days were used to predict the next day. The GRU RMSE was [insert °C] and MAE was [insert °C], compared with a naive baseline RMSE of [insert °C].

The Transformer task used three pre-trained Hugging Face pipelines for fill-mask, extractive question answering and text generation. Ten QA questions were checked against five short contexts. [Insert number] answers were marked correct. The generation experiment compared temperature 0.5 and 1.5.

The most challenging concept was [insert reflection]. The main learning was [insert learning]. With more time and compute, I would [describe a realistic next project or improvement].
