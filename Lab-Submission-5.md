### 1.In Class Question:
ran the three different classifications with only TF, only TFIDF and without using NLP operations.Below shown the results of the classification results.
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission5/Documentation/1_a_ANS.jpg)

Observations:
the classification results are pretty similar to all the classification processes. but there is a slight increase in the results when we use only TF function instead of TFIDF, but using only TF does give much meaning to the context of the document.

one more observation is we are getting same results when we use a decision tree, irrespective of the TF, TFIDF and NLP techniques used on the data set.
### 2.
### Training corpus using Kmeans
below is the screens hot showing how my data set is being trained using kmeans
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission5/Documentation/1_B_ANS_kmeans.jpg)
### classification
below is the statistics of the various classification algorithm upon k-means and LDA results on my dataset.they ran on all three kinds of classification methods like Random Forest, Naïve Bayes and Decision Tree. on various techniques like only TF, ONLY TFIDF and with out NLP processing.
when comparing them most of the values for TFIDF and less than only TF. but the truth is with TFIDF only we will get valid results.
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission5/Documentation/1_B_ANS.jpg)
### yahoo dataset using.
When ever a question is asked, the system will search for the relevant question from Yahoo questions and answers section. matches the section it belongs to and searches for the relevant answer from the section.
below is the output of finding the specific section of a question.
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission5/Documentation/1_B_ANS_yahoo.JPG)  
#  Q & A System:

invoked the java program from scala 
stored the output of letter with starting words into the file.
outputs are shown below:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission2/Documentation/lab2a_output1.jpg)

## .results will be printed releventlly if question is relevent.

who are processing different sets of question types here.
like "who is ?" ,"what is?", " who are?", "what are?", "how many?" on 3 major categories PERSONS, PLACES, and ORGANIZATIONs which are identified as major entities on the dataset chosen.

screen shots of the results shown below.
results1 : what are places?
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_What_Are_places.jpg)

result2: Who are persons?![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_Who_Are_Persons.jpg)

result3 :how many organizations?![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_how_many_org.jpg)

At the same time when there is some irrelevant question asked, the program will throw an error message as shown below.![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/error.jpg)

