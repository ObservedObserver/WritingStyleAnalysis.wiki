The method we use is to create a vector describe its appearance distribution in the novel:
 
 
Then compare the two distribution’s similarity to calculate the relationship between two characters.
 
We give grades to each specific relationship by the cosine of the two vector:
grades=cos⁡(θ)=(P_1 〖∙P〗_2)/|P_1 ||P_2 | 
We uses a simple Regex to match all the “names” in the novel: [A-Z][a-z]+ [A-Z][a-z]+
 
This method will get a lot of “names” like “Oh God”, “On Friday”. (1455 “names” in total) If we try to get the relationship grading matrix, the efficiency of the algorithm is :
O(PN^2 M)
Where P is the length of the regex, N is the number of people(size of the matrix), and M is the length of the article.
The theoretical time cost of each calculation of grades:
O(PM)=(1,455×3,250,000)⁄〖10〗^8 ≈0.42s
In out actually test, it cost about 0.48s each time.
If we get the total matrix:
O(PN^2 M)=〖10〗^6 s=278 h
It requires 278 hours, which means we need to improve the algorithm or clean the data.
We analysis the pattern of those names, trying to find ways to recognize them without using an extra name list or a dictionary. (for example, the number of [aeiou] in a word.)
Then we find the most cheap and effective method is deleting those with low appearance frequency. Although it may delete many real names, but the names we actually concern in the novel also have high appearance frequency.
If we delete the names appears only once. We will get 371 left. And it will only cost
O(PN^2 M)=18 h
And the grading matrix is a symmetric Matrix, so it will only cost 9 hours to get all information.
As we said before, the purpose of the grading matrix is to find the key relationship and main characters. It means we only care about the small sub-matrix of the grading matrix.
Then we reduce the names appears less than 10. And there will be only 41 people left with a time cost of 6-7 minutes.
Then we get the sub grading matrix:
 
We can locate the key relationship or the main character in the novel. 

But when we look at this image, we find that there are three outlier areas. Those areas are made of the names which have common parts, Prince, Anna for example.
 
 
 

Finding out which character the common words refers to is similarity to finding out which character the words “it”, “he” or “she” refers to. 
We tried several solutions, but the result is terrible. We believe it is impossible to find the referring characters without analysis the meaning of the sentence and words.

