# Welcome to the ML Workflow Prototype Documentation

## Features:
* Upload Files to AWS S3.
* View, Download, Delete the uploaded files.
* View Dataset Insights.( Basic Statistics of the data along with feature correlations with target column)
* View Plotly visualization of data to visulatize multiple features in 2D or 3D to identify any relations. [[https://dash.plotly.com/]]
* View Facets based visualization of Data using Facets Overview (high level visualization) and Facets Dive (granular data point level visualization). [[https://pair-code.github.io/facets/]]
* Select a files previously uploaded to S3 and start a Training job (currently only for .csv data) in following two ways:
* Start a SK Learn based Preprocess,Training, Evaluation job on AWS Sagemaker for:
  * Classification
  * Regression
  * Clustering
* Start a Sagemaker AutoPilot AutoML job for:
  * Classification
  * Regression
* View and download training job artifacts file for eg: predictions file for test set, evaluation metrics file. 
* Deploy AutoPilot models as end points on Sagemaker and use it to make predictions (bit expensive to keep the endpoint running)
* Delete the above endpoints.

