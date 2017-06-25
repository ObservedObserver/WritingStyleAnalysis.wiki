Welcome to the WritingStyleAnalysis wiki!
Writing Style Analysis
Definition: Writing is a like a composite key of an article, a novel or even an author. It contains the writer’s habit of choosing words, organizing the sentence and structuring the paragraph. It also includes the way in which the author design the story, the relationship between characters or even the scene.
We will discuss two parts of writing style, the representative words and the relationship between characters. 
Part I Representative words:
Representative words of a novel can provide the information of what this article is about, who are the audience of the novel, and what category the novel belongs to.
Assumption 1: words with high frequency of appearance can be the representative words.
We make a simple statistic showing the appearance of every word.
War and Peace
Size of word set: 	25191
 


The old man and the sea
Size of word set:	2797
 

We find that the high frequency terms are those without specific meaning such as: the, he, she, but, and. Even though there is a little difference of the term frequency of those common words. We still find it difficult to explain what cause such difference. 
We think that if there is more novels and authors, research on such difference will be more meaningful, you can build a vector made by those frequency and compare the similarity of different novels’ vectors.
Assumption 2: words with high tf-idf can be the representative words.
The original purpose is to find out what the novel writes about and how to classify it correctly without reading it first.
It requires the representative words need to be special, special enough to be the identity of a novel. So we need to choose those high frequency word which is likely to be high frequency in specify novels instead of all novels.
To locate those words, we use the concept called: inverse document frequency (IDF).
idf(term)=log⁡〖|D|/|{d∈D,term ∈d}| 〗
Then we consider the term frequency and inverse document frequency together:
tf_idf=tf×idf
Then we get the result:

We can find that the representative words: fish, boat, skiff, shark, ocean, dolphin…
It allow us make it easy to image the story in the novel.




Also, in war and peace, the representative words: Prince, princess, French, Moscow, army, war, peace…
You can also know what may happen in this novel.
An interest thing is you can find the word “She”. As we talk in the last part, she is a high frequency common word, it usually appears anywhere and usually cannot represent a novel. It is a not decision to get the conclusion that the novel War and Peace is a book focus on female characters.
In fact, the data set we use only contains two novels. And if “she” ‘s tf-idf is not zero. It means this word has never appeared in the old man and the sea! And when Ernest Miller Hemingway wrote this book, he also did not use “she” to represent female dolphin or sharks…
Conclusion:
TF-IDF method behaves pretty good when finding those representative words. And it will provide more valuable information if the data set is larger.

Part II Relationship analysis between characters.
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

Program Code & Statistic Data:
https://github.com/ObservedObserver/WritingStyleAnalysis
Group Discussion:
http://ooerx.lofter.com/

