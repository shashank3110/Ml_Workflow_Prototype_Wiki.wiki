# Welcome to the ML Workflow Prototype Documentation

## Features: 

* [Upload files to AWS S3](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/wiki/Upload-Files-to-AWS-S3.)

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im1.png)
* View, Download, Delete the uploaded files.
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im3.png)
* View Dataset Insights.( Basic Statistics of the data along with feature correlations with target column)
* View Plotly visualization of data to visulatize multiple features in 2D or 3D to identify any relations. [[https://dash.plotly.com/]]
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im12.png)
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im13.png)
* View Facets based visualization of Data using Facets Overview (high level visualization) and Facets Dive (granular data point level visualization). [[https://pair-code.github.io/facets/]]
* Select a files previously uploaded to S3 and start a Training job (currently only for .csv data) in following two ways:
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im2.png)
* Start a SK Learn based Preprocess,Training, Evaluation job on AWS Sagemaker for:
  * Classification
  * Regression
  * Clustering
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im5.png)
* Start a Sagemaker AutoPilot AutoML job for:
  * Classification
  * Regression
* View basic model performance metrics (e.g. barplot of mse of two models).
![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im7.png)

* View and download training job artifacts file for eg: predictions file for test set, evaluation metrics file. 

* Deploy AutoPilot models as end points on Sagemaker and use it to make predictions (bit expensive to keep the endpoint running)
* Delete the above endpoints.

