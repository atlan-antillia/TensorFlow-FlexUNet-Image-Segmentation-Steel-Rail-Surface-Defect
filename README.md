<h2>TensorFlow-FlexUNet-Image-Segmentation-Steel-Rail-Surface-Defect  (2026/01/12)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Steel-Rail-Surface-Defect</b> Singleclass based on our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass) , 
and an Upscaled 512x512 pixels 
<a href="https://drive.google.com/file/d/1leouc4JgbwiZOTOJqY4t7h_xWwkBP9a8/view?usp=sharing">
<b>Augmented-Steel-Rail-Defect-ImageMask-Dataset.zip</b></a> which was derived by us from <br><br>
<b>steel rail dataset</b> in
<a href="https://figshare.com/articles/thesis/Codes_images_and_labels_of_the_paper_in_FDTransUnet_An_Aluminum_Surface_Defect_Segmentation_Model_Based_on_Feature_Differentiation_/27778473">
<b>Codes, images and labels of the paper in "FDTransUnet： An Aluminum Surface Defect Segmentation Model Based on Feature Differentiation"
</b></a> on figshare.com
<br><br>
<b>Data Augmentation Strategy</b><br>
To address the limited size of images and masks of the original <b>steel rail dataset</b>, which contains 692  images of 256x256 pixels  and their corresponding labels  respectively,
we generated  the 512x512 pixels Augmented dataset by using an augmentation tool <a href="./generator/ImageMaskDatasetGenerator.py"> ImageMaskDatasetGenerator.py</a>.
<br><br> 
<hr>
<b>Actual Image Segmentation for Steel-Rail-Surface-Defect Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br><br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10013.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10013.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10013.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10409.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10409.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10409.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10559.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10559.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10559.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<b>steel rail dataset</b> in
<a href="https://figshare.com/articles/thesis/Codes_images_and_labels_of_the_paper_in_FDTransUnet_An_Aluminum_Surface_Defect_Segmentation_Model_Based_on_Feature_Differentiation_/27778473">
<b>Codes, images and labels of the paper in "FDTransUnet： An Aluminum Surface Defect Segmentation Model Based on Feature Differentiation"
</b> </a> on figshare.com
<br><br>
<b>Citation</b><br>
tang, mingzhu (2024). Codes, images and labels of the paper in <br>
"FDTransUnet： An Aluminum Surface Defect Segmentation Model Based on Feature Differentiation". figshare. <br>
Thesis. https://doi.org/10.6084/m9.figshare.27778473.v1
<br>
<br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
<br>
<br>
<h3>
2 Steel-Rail-Defect ImageMask Dataset
</h3>
 If you would like to train this Steel-Rail-Defect Segmentation model by yourself,
please down load our dataset <a href="https://drive.google.com/file/d/1leouc4JgbwiZOTOJqY4t7h_xWwkBP9a8/view?usp=sharing">
<b>Augmented-Steel-Rail-Defect-ImageMask-Dataset.zip</b>
</a> on the google drive,
expand the downloaded , and put it under <b>./dataset/</b> to be.
<pre>
./dataset
└─Steel-Rail-Defect
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Steel-Rail-Defect Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/Steel-Rail-Defect_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained Steel-Rail-Defect TensorflowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Steel-Rail-Defect and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False

num_classes    = 2

base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8

dropout_rate   = 0.04
dilation       = (1,1)
</pre>

<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b></b><br>
<b>RGB color map</b><br>
rgb color map dict for Steel-Rail-Defect 1+1 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;Steel-Rail-Defect 1+1
rgb_map = {(0,0,0):0,  (255, 255, 255):1, }       
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
epoch_changeinfer        = False
epoch_changeinfer_dir    = "./epoch_changeinfer"
num_infer_images         = 6
</pre>
By using this epoch_change_infer callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (38,39,40)</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (78,79,80)</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 80 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/train_console_output_at_epoch80.png" width="880" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Steel-Rail-Defect</b> folder,<br>
and run the following bat file to evaluate TensorflowFlexUNet model for Steel-Rail-Defect.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/evaluate_console_output_at_epoch80.png" width="880" height="auto">
<br><br>Image-Segmentation-Steel-Rail-Defect

<a href="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Steel-Rail-Defect/test was very low, and dice_coef_multiclass very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0122
dice_coef_multiclass,0.9941
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Steel-Rail-Defect</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for Steel-Rail-Defect.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for  Steel-Rail-Surface-Defect Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10040.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10040.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10055.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10055.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10055.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10255.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10255.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10255.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10498.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10498.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10498.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/10559.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/10559.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/10559.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/images/distorted_0.01_rsigma0.5_sigma40_10015.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test/masks/distorted_0.01_rsigma0.5_sigma40_10015.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Steel-Rail-Defect/mini_test_output/distorted_0.01_rsigma0.5_sigma40_10015.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. Steel surface defect segmentation with SME-DeeplabV3+</b><br>
Haiyan Zhang, Zining Zhao, Yilin Liu, Jiange Liu, Tingmei Ma, Kexiao Wu, Zhiwen Zhuang, Jiajun Wang<br>
<a href="https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0329628">
https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0329628</a>
<br>
<br>
<b>2. Research on steel rail surface defects detection based on improved YOLOv4 network</b><br>
Zengzhen Mi, Ren Chen, Ren Chen, Shanshan Zhao<br>
<a href="https://www.frontiersin.org/journals/neurorobotics/articles/10.3389/fnbot.2023.1119896/full">
https://www.frontiersin.org/journals/neurorobotics/articles/10.3389/fnbot.2023.1119896/full</a>
<br>
<br>
<b>3. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
