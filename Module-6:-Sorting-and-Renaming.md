# Sorting
- Assume you are a teacher and you have scores of your students in the dataset ‘exam_scores’ (say). You want to get the information about all the students whose performance is very bad in ‘math’.

- What about going through all the records in the dataset and finding out manually the students whose score in math is very bad?

- You can think of doing this manual task if you have 10 or 20 records. But here you have 1000 records. You need to figure out some easy way to do this. Here comes the importance of sorting technique.

- The data present in the dataframe ‘exam_scores’ is in the default index order not in a value order. 

- Pandas provides a method called sort_values() which returns the sorted result in value order. 

- Let's say we want to get the student's information which are in increasing order of math scores.

![image](https://user-images.githubusercontent.com/65155038/156904942-c61badaf-815c-4589-af1b-308f0e42c5bb.png)

- By default the sorting happens in an ascending order. 

![image](https://user-images.githubusercontent.com/65155038/156904957-c603b6f0-a9b8-499c-a26e-024995587db9.png)

- We can get the sorted result in descending (decreasing) order by passing the parameter ‘ascending’ as False in the sort_values() method. 

![image](https://user-images.githubusercontent.com/65155038/156904978-ea86265b-65d6-4f9e-a932-267ee3a86750.png)

- We can also sort a series using the sort_values() method.

![image](https://user-images.githubusercontent.com/65155038/156905015-1aaf665b-9822-44f5-8aa2-67fbe4a02013.png)
