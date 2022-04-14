# Training Yolo v5 on Google Collab
## YOLOv5 can be Trained in any of the following up-to-date verified environment
1. Google Collab Notebook
2. Kaggle Notebook
3. Google Cloud Deep Learning VM
4. Amazon deep learning AMI
5. Docker Image
#### We will be using Google Collab Notebook to Train our Model. It provides us access to the Advance Cloud GPUs for Training. 
### Now, Let's see the step by step process to train Yolo v5 custom object detection Model.

***

1. #### Open Google Collab -> Sign in using your Google Drive Account.
2. #### Click the Files Tab on Right side bar to get access to the Google GPU.
#### ![1](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/1.png)
3. #### Run the Following Command in google collab to Mount Your Drive into the Collab Notebook. So that our final results will get stores into the mounted Drive.
#### ![2](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/2.png)
4. #### After running this command collab will ask for your drive permission. Allow it. Right Tick will Appear once your Code is executed successfully.Now you can see in the files tab that your drive is now attached to the google collab.
#### ![3](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/3.png)
5. #### Now its time to install our required dependencies. i.e Clone Yolo v5, Install Pytorch & RoboFlow. Run the Follow code and wait for Right Tick to appear.
#### ![4](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/4.png)
6. #### Import RoboFlow. Our Dataset is on RoboFlow server & to import that dataset into collab first we have to import Roboflow dependencies and create a separate folder for the dataset that we will importing from Roboflow.
#### ![5](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/5.png)
7. #### Get the API key from RoboFlow. You will get API Key Like this – We have discussed about it earlier on "creating Dataset Wiki"
#### ![6](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/6.png)
#### Paste the last 4 lines in google collab Notebook and run.
#### ![7](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/7.png)
8. #### Now we will start Training of our Model using following Command
#### ![8](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/8.png)
#### Here, {dataset.location} is the location where we have stored  our imported data from RoboFlow. You can find that location in: files Tab -> dataset older.
#### ![9](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/9.png)
9. #### Copy data.yaml Path and Paste it after –data. Then Your code will look Something like this.
#### ![10](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/10.png)
10. #### Here,
* Train.py :  is a predefined Command to start Training
* --img 416: is an input image size in pixels for Training (Yolo v5 performs better on Square image)
* --batch 16 : is a batch size 
* --epochs 150 : is the number of epochs we want to set
* --data : is Location for input Dataset
* --weights : here we can give predefined weights to our model before training so that our training process can start training by assuming that weights. It is commonly used to save training time. (yolov5s.pt is default weights provided by yolo)
* --cache : is use to speed up training by caching input images
* --project : Specify the folder path where you want to save your Trained Model results
* --name : Give name of your Folder where you want to store results.
11. #### Then click on Run button to start Training. It will take some time to get trained according to the size of dataset and Epochs specified to it.Once the Training completes you will see Training Results and the Path where Model us saved.
#### ![11](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/11.png)
12. #### Now we have trained pytorch model file best.pt weights file in our google drive. Convert that best.pt pytorch files into '.torchscript' format which.you will be requiring while importing model into java. Run the Following code to get '.torchscript' file
#### ![12](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/12.png)
13. #### Run this code by giving proper path to best.pt file.You will see best.torchscript files inside the same directory where best.pt is saved. Download it.
#### ![13](https://github.com/Swapnil099/JavaNNPoc_screenshots/blob/master/13.png)
### In this way by following the above steps we can train our model on custom dataset










