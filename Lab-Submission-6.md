## Lab Submission 6
## 1.i Designing my own ontology with my own data:
I am using BBC sports data to create my own ontology
### Creation of classes:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/classes.JPG) 

### creation of dataProperties:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/dataprop.JPG)

### creation of Individuals:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/individuals.JPG)

### creation of object Properties:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/object_pro.JPG)


### creation of subClasses:

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/subclasses.JPG)

### ontology visualization 👍 
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/ontology_before_triplet.JPG)

## 1.ii Creation of Triplets:

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/Q2%20triplets.JPG)

### visualization after triplet extraction:
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/ontology.JPG)

## 1.iii Q&A on top of sports.owl file using protege:

Q1:Finding all the subclasses

SELECT ?subject ?object 
        WHERE { ?subject rdfs:subClassOf ?obect}

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/q1_all_sub_obj.JPG)

Q2:Finding all the triplets:
SELECT ?subject ?predicate ?object
WHERE {?subject ?predicate ?object} 
LIMIT 100

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/all_triplets.JPG)

Q3:Most used Predicates:

SELECT ?predicate (COUNT(*)AS ?frequency)
WHERE {?subject ?predicate ?obDEject}
GROUP BY ?predicate
ORDER BY DESC(?frequency)
LIMIT 10
![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/Q3_mostUsed_predicates.JPG)

Q4:All distict classes

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/q4_allClasses.JPG)SELECT DISTINCT ?type
WHERE {
  ?s a ?type.
}

Q5: Top most predicate on the graph:

SELECT ?predicate (COUNT(*)AS ?frequency)
WHERE {?subject ?predicate ?obDEject}
GROUP BY ?predicate
ORDER BY DESC(?frequency)
LIMIT 1

![](https://github.com/SaiTejaMakani/CS5560_SaiTeja_LabSubmission/blob/master/LabSubmission6/Documentation/q5_topused%20predicate.JPG)

