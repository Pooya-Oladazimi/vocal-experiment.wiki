This is a web application for voice-to-text user experiments. First, users answer some questions, and then, they speak out the input which is provided by the experimenter.

### Usage
Clone the project in the web folder. Then, you access it with: http://localhost/vocalExperiment/load.php

### Questions and content
There are two text files in the **content** directory which you can use to run the project with your custom inputs. The text files are **_Inputs_** and **_questions_**. There are some samples in these two files. You can replace them with your custom inputs.  

* **questions** file contains background questions for your participants. Each line will be one question in the application. The structure for each line is: Question|Answer1|Answer2|Answer3|.... 

* **Inputs** file contains the vocal input which participants supposed to speak out. Each line will be one vocal input in the application. 

### Result
the result will be stored in a CSV file in **result** directory. Sample of the result:

![last](https://user-images.githubusercontent.com/16546640/93142384-30ceed80-f6e6-11ea-956f-82f892e474ae.png)
 
Qx are the answers to your custom questions. recordx are the transcripted vocal inputs by the participants. The order is the exact order of your inputs in the text files from top to bottom. 

### How to use
First, the participant answers to the background questions:

![welcome](https://user-images.githubusercontent.com/16546640/93142991-53153b00-f6e7-11ea-9134-0895760add90.png)

Second, the participant speak out the inputs by clicking the record button. 

1)

![step1](https://user-images.githubusercontent.com/16546640/93142797-06316480-f6e7-11ea-9570-1d61ed9e4bbb.png)

2)

![step2](https://user-images.githubusercontent.com/16546640/93142854-18ab9e00-f6e7-11ea-8556-c510d5e5e9ee.png)

3)

![step3](https://user-images.githubusercontent.com/16546640/93142906-29f4aa80-f6e7-11ea-970a-f8d33e215d86.png)


At last, the participants write some feedback regarding the experiment.

![step5](https://user-images.githubusercontent.com/16546640/93142954-41cc2e80-f6e7-11ea-973c-dcf92bca8850.png)



 



