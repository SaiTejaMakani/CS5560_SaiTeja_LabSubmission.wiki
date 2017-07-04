Lab Submission 4

Sai Teja Makani edited this page 7 days ago · 7 revisions
 Pages 9
Home
Lab Submission 1A
Lab Submission 1B
Lab Submission 2
Lab Submission 3
Lab Submission 4
Lab Submission 5
Lab Submission 6
Lab Submission 7
 Add a custom sidebar
Clone this wiki locally


https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission.wiki.git
 Clone in Desktop
Lab Submission 3:

1.

 

2.

Comparing results with out lemmatization, with lemmatization and using ngram approach for the tfidf words.

I have used a sample data then i have taken top 4 tfidf words and trying to find out 10 W2v words for them.

I got different set of words each time with lemmatization and without lemmatization. there are certainlly different results for each kind.

when i try to use ngram approad for the tfidf words.I didnt not find any of the w2V words on the data set as combination of made its too difficultto find synonyms on the sample dataset it was happened.

for all the three cases results are shown below:

//////////////with out lemmatization//////////////////////////////////////////////////////////////////////////

"C:\Program Files\Java\jdk1.8.0_121\bin\java" "-javaagent:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\lib\idea_rt.jar=50277:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\bin" -Dfile.encoding=UTF-8 -classpath (have,3.295836866004329) (at,3.295836866004329) (so,2.1972245773362196) (even,2.1972245773362196) have at so even 17/06/27 16:39:19 INFO Executor: Finished task 0.0 in stage 7.0 (TID 12). 1393 bytes result sent to driver have--> W2V values are below printed: 17/06/27 16:39:20 INFO MemoryStore: Block broadcast_11 stored as values in memory (estimated size 127.2 KB, free 8.8 MB) specific 0.8159474217414325 intellectual 0.8159267391098277 common 0.8158746312669679 used 0.8157985204101937 has 0.8157335271235624 appear 0.8155431940201481 syndrome 0.8154513473354924 particular 0.815270328194765 org 0.8152441972812972 they 0.8147218169963073 at--> W2V values are below printed: 17/06/27 16:39:27 INFO MemoryStore: Block broadcast_16 stored as values in memory (estimated size 127.2 KB, free 8.8 MB) open 0.24382908143706455 bc 0.2437300081134124 rights 0.24108729686999703 western 0.24022916711786166 u 0.23985075762668312 century 0.2393571215985258 important 0.2392393380372753 island 0.23830689430418803 from 0.23773500069199036 reference 0.23687835035607227 so--> W2V values are below printed: 17/06/27 16:39:28 INFO MemoryStore: Block broadcast_21 stored as values in memory (estimated size 127.2 KB, free 8.9 MB) usually 0.4285413184088769 environmental 0.4273119088060512 will 0.42708109643898184 way 0.42686362936640515 most 0.42670113110923547 institute 0.42661172062634684 by 0.4265757224447712 little 0.4265065165896853 human 0.42581849184771287 daily 0.4256249501469548 even--> W2V values are below printed: 17/06/27 16:39:29 INFO MemoryStore: Block broadcast_26 stored as values in memory (estimated size 127.2 KB, free 8.9 MB) all 0.34119535009362995 pervasive 0.34101704818716644 17/06/27 16:39:30 INFO BlockManagerInfo: Removed broadcast_24_piece0 on localhost:50333 in memory (size: 13.8 KB, free: 1106.6 MB) she 0.3400000977343775 assert 0.3397984918091679 17/06/27 16:39:30 INFO SparkContext: Invoking stop() from shutdown hook play 0.33976231083991876 usually 0.3390511123228365 most 0.3390152669789892 her 0.3389111960958339 so 0.3388161386953457 natural 0.3387092039821637 17/06/27 16:39:30 INFO SparkUI: Stopped Spark web UI at http://192.168.0.7:4040 17/06/27 16:39:30 INFO ShutdownHookManager: Shutdown hook called 17/06/27 16:39:30 INFO ShutdownHookManager: Deleting directory C:\Users\SaiTeja\AppData\Local\Temp\spark-9c15d6c3-2443-4aa3-8766-efd25b17102f

Process finished with exit code 0

///////////////////////////////out put with lemmatization/////////////////////////////////////////////////

"C:\Program Files\Java\jdk1.8.0_121\bin\java" "-javaagent:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\lib\idea_rt.jar=50041:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\bin" -Dfile.encoding=UTF-8 -classpath (have,3.295836866004329) (at,3.295836866004329) (will,2.772588722239781) (those,2.1972245773362196) have at will those

17/06/27 16:33:58 INFO SparkContext: Created broadcast 10 from textFile at TF_IDF.scala:91 have--> W2V values are below printed: 17/06/27 16:33:58 INFO MemoryStore: Block broadcast_11 stored as values in memory (estimated size 127.2 KB, free 8.8 MB)

17/06/27 16:34:05 WARN BLAS: Failed to load implementation from: com.github.fommil.netlib.NativeRefBLAS specific 0.8159474217414325 intellectual 0.8159267391098277 common 0.8158746312669679 used 0.8157985204101937 has 0.8157335271235624 appear 0.8155431940201481 syndrome 0.8154513473354924 particular 0.815270328194765 org 0.8152441972812972 they 0.8147218169963073 at--> W2V values are below printed: 17/06/27 16:34:06 INFO MemoryStore: Block broadcast_16 stored as values in memory (estimated size 127.2 KB, free 8.8 MB)

17/06/27 16:34:07 INFO DAGScheduler: Job 10 finished: collect at Word2Vec.scala:604, took 0.344234 s open 0.24382908143706455 bc 0.2437300081134124 rights 0.24108729686999703 western 0.24022916711786166 u 0.23985075762668312 century 0.2393571215985258 important 0.2392393380372753 island 0.23830689430418803 from 0.23773500069199036 reference 0.23687835035607227 will--> W2V values are below printed:

daily 0.3915694632172791 not 0.3915488441238842 resources 0.39147068616182046 way 0.39106584452097226 little 0.3908595764725019 so 0.39065542802139847 more 0.3905734580608228 pdd 0.39050842136627373 usually 0.39028066989842947 between 0.39022039451660706 those--> W2V values are below printed: 17/06/27 16:34:10 INFO MemoryStore: Block broadcast_26 stored as values in memory (estimated size 127.2 KB, free 8.9 MB)

can 0.6417074764049666 learning 0.640707446946013 kanner 0.6406827733736484 person 0.6404412396568565 become 0.6394253766969408 treatment 0.6392605648945633 early 0.638959752789929 every 0.6385411153211736 childhood 0.6381895564777896 asperger 0.6380929462617451

17/06/27 16:34:11 INFO ShutdownHookManager: Deleting directory C:\Users\SaiTeja\AppData\Local\Temp\spark-2210fddc-3b9e-45e2-bdcd-9011abba1e2b

Process finished with exit code 0

///////////////////////////////////usinf N-gram/////////////////////////////////////////////////////////////////////

"C:\Program Files\Java\jdk1.8.0_121\bin\java" "-javaagent:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\lib\idea_rt.jar=51885:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\bin" -Dfile.encoding=UTF-8 -classpath (have,3.295836866004329) (at,3.295836866004329) (will,2.772588722239781) (those,2.1972245773362196) ===ngram_var========have at will those ============ have at at will will those 17/06/27 17:14:56 INFO MemoryStore: Block broadcast_10 stored as values in memory (estimated size 59.6 KB, free 8.6 MB) Exception in thread "main" java.lang.IllegalStateException: [Ljava.lang.String;@580fd26b not in vocabulary at org.apache.spark.mllib.feature.Word2VecModel.transform(Word2Vec.scala:504) at org.apache.spark.mllib.feature.Word2VecModel.findSynonyms(Word2Vec.scala:516) at TF_IDF$$anonfun$main$5.apply(TF_IDF.scala:105) at TF_IDF$$anonfun$main$5.apply(TF_IDF.scala:101) at scala.collection.IndexedSeqOptimized$class.foreach(IndexedSeqOptimized.scala:33) at scala.collection.mutable.ArrayOps$ofRef.foreach(ArrayOps.scala:186) at TF_IDF$.main(TF_IDF.scala:101) at TF_IDF.main(TF_IDF.scala) 17/06/27 17:15:04 INFO SparkContext: Invoking stop() from shutdown hook

Process finished with exit code 1

3. Reduced duplicate values in stored data sets using ngram approach

////////////////output question 3//////////////////

"C:\Program Files\Java\jdk1.8.0_121\bin\java" "-javaagent:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\lib\idea_rt.jar=64277:E:\KDM\IntelliJ IDEA Community Edition 2017.1.4\bin" -Dfile.encoding=UTF-8 -classpath

===ngram_var========have at will those ============have at at will will those 17/06/27 22:40:41 INFO MemoryStore: Block broadcast_10 stored as values in memory (estimated size 59.6 KB, free 8.7 MB)

have--> W2V values are below printed:

specific 0.8159474217414325 intellectual 0.8159267391098277 at--> W2V values are below printed:

open 0.24382908143706455 bc 0.2437300081134124 will--> W2V values are below printed:

daily 0.3915694632172791 not 0.3915488441238842 those--> W2V values are below printed:

can 0.6417074764049666 learning 0.640707446946013

17/06/27 22:41:12 INFO StanfordCoreNLP: Adding annotator dcoref Please ask relevent Question. Ex: (how many persons?)(what are organizations?) what are organizations? 17/06/27 22:47:15 INFO StanfordCoreNLP: Adding annotator tokenize

what-1:->WP are-2:->VBP organizations-3:->NNS ?-4:->. There are 0 Organizations listed

Process finished with exit code 0

SOURCE CDOE: https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/tree/master/LabSubmission3/SourceCode