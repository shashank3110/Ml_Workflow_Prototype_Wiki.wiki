- Select the uploaded data file from the dropdown.
- Enter the column name for the target column (for supervised learning).
- Select a train-test split between 0 and 1.
- Start a SK Learn based Pre-processing,Training, Evaluation job on AWS Sagemaker for:
  * Classification
  * Regression
  * Clustering
- Start a Sagemaker AutoPilot AutoML job for:
  * Classification
  * Regression
- Select one option from : Use selected  config or Use SageMaker AutoPilot
- Click Preprocess and Train.

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im2.png)

- This process may take some time (10-20 min.)  (please do not hit back or refresh)
- Once completed you can download the artifacts i.e. pickled model, evaluation json,train and test data, etc.

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im5.png)