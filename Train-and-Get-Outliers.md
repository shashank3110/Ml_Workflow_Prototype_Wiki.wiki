- Under **Run Outlier Detection and visualize outliers** you can either train an outlier detector and view outliers or use a previously trained outlier detector job and detect outiers on unseen test data.
- Select appropriate file name and options and hit Get Outliers button. 
- In case you choose to train and  detect outlier  .
  Here there are two options : train **with  noise** or **without noise**.
  Use train with noise if the existing training data is pure free from outliers then the system will add some noisy data to it so that the model can learn to identify good and abnormal data. Here we have to enter two parameters: 
  * Fraction : here if size of data is 5000 rows , fraction =0.4 indicates it will add 0.4 x 5000=2000 rows of noisy data to the existing data i.e. total size=7000 rows.
  * Scale : factor of standard deviation away from data mean for each feature. i.e. if scale=2 then all noisy data will be chosen from  data outside **mean +/- 2*standardDev**.

  After training it will plot two plots one for train split and another for test split.
- If you choose to detect outliers using a pre-trained job then it considers the file as a whole as test data.

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im21.png)

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im22.png)

![](https://github.com/shashank3110/Ml_Workflow_Prototype_Wiki/blob/master/images/im23.png)