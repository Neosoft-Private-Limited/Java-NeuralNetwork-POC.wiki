# 1.Downloading Images For Annotation:

1) The very first step will be to download bundle of images  for annotations and for downloading large number of images at once ,we need to add an extension to google chrome. 

![0](https://user-images.githubusercontent.com/103414951/163510503-a5d9eccd-6967-47ff-a361-41962cb36402.png)

as we can see in the above image, the extension we are adding is FATKUN.

so ,just search for the car dent images(or any particular object you want to detect) in the search bar and click on download current tab the images will be downloaded using FATKUN extension.
The following picture explains the process,

![s2](https://user-images.githubusercontent.com/103414951/163510812-85a1a7d2-406e-488e-af04-127c18bd9a05.png)

# 2.Rename the downloaded images sequentially:

1) We need to rename all images in sequence because Make-Sense (Annotation Software) requires 
images to be named sequentially, because naming in sequence helps makesense website arranging the data properly.
Ex – 1001.jpg, 1002.png, 1003.jpg etc.

REFER:[Renaming Techniques In Deep](https://www.youtube.com/playlist?list=PLYwTU_bsf-wSe8M6nPvqDGuuylpFmJj1E)

2) Renaming pictures using python code:
We can also rename our data pictures using below python code.

![s3](https://user-images.githubusercontent.com/103414951/163512582-a138fa88-ef47-4815-a014-fafb876b1fdb.png)

# 3.Annotate the Dataset using Make-Sense Software:

1) Search for [makesense](makesense.ai) in the search bar and click on get started.



![s4](https://user-images.githubusercontent.com/103414951/163513203-5299a661-894e-44f4-b94d-377da4f9af9b.png)

2)Now we have to import all the downloaded images from local directory to makesense.ai server.
 
A) For importing the images ,first make a folder and move all the renamed images into that folder.

B) Then click on "DRAG AND DROP OR CLICK TO SELECT FILES" as shown in the above picture.

After importing the pictures, 


C) Click on object detection tab as we are working on object detection.


D) After choosing object detection we need to add Class/Object names which we want to annotate in Image, for example ,we want to detect dents so we will simply add a class name "dent".


If we have any other thing to detect, we will have to add one more class just like the previous one.


![s5](https://user-images.githubusercontent.com/103414951/163514756-2015a6a3-29ab-4318-aa78-3df98602d23c.png)


Now, we have our downloaded images into the Makesense.ai and given a class name "dent'.

So now we can start Annotating the images.
For more about Annotation watch this Video Playlist - [ANNOTATING IMAGES ON MAKESENSE.AI](https://www.youtube.com/playlist?list=PLYwTU_bsf-wSe8M6nPvqDGuuylpFmJj1E)

1.While annotating ,we have to keep in mind that

(A) The annotation box should exactly enclose the object you wish to  detect

(B)After enclosing the object, we have to choose class name that we have added initially.

(C) If there more than number of same object in the image, annotate each of them in a different box.

# 4.Importing the annotated dataset to our PC:

After annotating all the images , Export the Images with their annotations to your PC in YOLO Format as shown in the below figure,

![s6](https://user-images.githubusercontent.com/103414951/163516134-894a3067-afe3-4326-9d85-be23a254aa8d.png)


After importing the annotated dataset to your PC ,

(A) Extract the .ZIP file of Annotations we got from Makesense.ai into a folder.

(B) Now we have to move all our renamed images to the folder where we have extracted our .ZIP file
 so that the annotated file and the corresponding image come next to each other.

(C) Create Labels.txt file into the same Folder where Extracted Annotation files are saved.

And write class names into that Labels.txt file as shown in the below figure ,



![1](https://user-images.githubusercontent.com/103414951/163517881-1ae71b63-381a-4cd6-8d70-79b723447986.png)

# Augmentation of the dataset according to YOLO 5 Requirement in RoboFlow:

1) Search for [Roboflow](https://roboflow.com)  in the search bar and sign in using your google account.

2) Create a new project by filling the essential details ,as shown in the below figure,

![s8](https://user-images.githubusercontent.com/103414951/163518303-1490a71a-e677-4d0b-a44f-5f8d4f7e89a8.png)


3)  Import the Annotated dataset files from makesense.ai into RoboFlow

Make sure the folder you are importing has “Labels.txt” into it.


![s9](https://user-images.githubusercontent.com/103414951/163518573-0e65b920-e283-4785-8002-31bb535e5738.png)

4) After Importing Annotated Dataset into RoboFlow Click on “Finish Uploading”.

![s10](https://user-images.githubusercontent.com/103414951/163518688-c97fe935-e280-4ee2-9183-0a33fb382308.png)


5) Then Split dataset into Train, Valid and Test.
 ,the percentage of these will be determined by your mentor.


![s11](https://user-images.githubusercontent.com/103414951/163518767-7525e4fd-ad20-4d4d-87ec-99d3b57ec8ad.png)


6) Then Click on “Generate New version”



![2](https://user-images.githubusercontent.com/103414951/163519203-e1ee99e5-0bdd-4b43-9151-387089ab6582.png)


7) Now, Augment the Dataset by using some operations like – Flip & Rotate ,so that the training will get more variations of images and the accuracy will 
be increased in  a significant manner.

![s12](https://user-images.githubusercontent.com/103414951/163519304-9d0e6efc-5bfa-43c5-bbf0-5f5bc36cd524.png)

8) Then, Click on Generate button inside Generate Tab to Generate the Dataset.


9) Now to export the dataset into Google Collab (that we will be using to train model) Click on “export” 
button.

Select Format as “YOLO v5 PyTorch” and click on continue.


![s13](https://user-images.githubusercontent.com/103414951/163519388-3b740efd-5f5e-4b67-b8e9-ae3142014871.png)


10) We will get Code Snippet (API key) Like below and we will be using that Key to import our Augmented 
dataset into google collab for Training.


![s14](https://user-images.githubusercontent.com/103414951/163519424-28a7b79a-a3d0-42fd-aa32-589dad6d42f1.png)











