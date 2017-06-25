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
