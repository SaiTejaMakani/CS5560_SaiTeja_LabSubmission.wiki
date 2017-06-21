Lab Submission 2
==========================================================================================================================
Answer 2A:
==========================================================================================================================
written scala program to read text file and and split into words
writtena java program to lemmanatize the words suing NLP

invoked the java program from scala 
stored the output of letter with starting words into the file.
outputs are shown below:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2a_output1.jpg)

output has shown by the case sensitive and all the words started with special charecters also listed in output.
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2a_output2.jpg)
==========================================================================================================================
Answer 2B:
==========================================================================================================================
Flow chat of answer 2B is below:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab%202b%20flow%20chat.JPG)

result for the question answering system is shown below. it will answer all the questions on LOCATIONS, ORGANIZATION and PERSONS. like who are, what are, how many, who is etc all.

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2b_output1.jpg)

written few of the spark transformations and spark actions are shown are below. code is written below and outputs are shown below.
 
val input= sc.textFile("E:\\KDM\\bbc\\sport\\011.txt")//scala transform function
    //write rdd transformations here
    println("contains - in each sentence:");
    input.foreach( x => println(x.contains("-")));
    println("first line in input file are::"+input.first());//scala actions
    val inter_input = input.filter(_.contains("-"));//filters "-" charecters
    println("input text file contains:" +inter_input.count() + " lines")//scala action methodes
    //write rdd transformations above
    inter_input.saveAsTextFile("scala_Output")//scala transform function

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2b_output2.JPG)

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2b_output3.JPG)

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2b_output4.JPG)