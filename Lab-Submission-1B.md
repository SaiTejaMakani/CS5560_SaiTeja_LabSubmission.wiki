# Lab Submission 1B Q2 and Q3 
### Q2. a.)POS
  ###   b.)NER
  ###   c.)Co-Reference
  ###   d.)Sentiment Analyssis

Read the data set to the system using Java buffered reader instead of entering manually.
Below are the screen shots for POS, NER, and CO-reference on a particular dataset was taken from datasets given.![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q2_POS_NER_CO-REF.jpg)


For Sentiment Analysis also read the file from the given datasets programmatically and shown the sentiment on the console.
below screen shot shows the code and output.![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q2_sentiment.jpg)




# Q3 . Simple question and answer system.
Flow chart of the question and answering system is shown below.
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Flow%20chart.jpg)

## 1.Raw test will be processed into nlp processing.
## 2.NLP processing results will be stored into inbuilt data sets.
## 3.Prompt will wait for user question
## 4.Question will be processed on NLP processing again.
## 5.Retrives the relevent data from the stored data sets.
## 6.results will be printed releventlly if question is relevent.

who are processing different sets of question types here.
like "who is ?" ,"what is?", " who are?", "what are?", "how many?" on 3 major categories PERSONS, PLACES, and ORGANIZATIONs which are identified as major entities on the dataset chosen.

screen shots of the results shown below.
results1 : what are places?
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_What_Are_places.jpg)

result2: Who are persons?![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_Who_Are_Persons.jpg)

result3 :how many organizations?![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/Lab1B_Q3_how_many_org.jpg)

At the same time when there is some irrelevant question asked, the program will throw an error message as shown below.![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission1B/Documentation/error.jpg)

