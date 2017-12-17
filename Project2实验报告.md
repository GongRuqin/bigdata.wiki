### 151220032 龚茹沁
# 程序设计说明
## step1:数据集和训练集预处理:文本向量化
TrainingData：
将每个情感偏好的文件夹里面的新闻进行分词，计算每个单词tf-idf值，并且降序输出。在排名前30的词中选取15个单词作为此文本属性的特征词。   
共45个词语与其tf-idf值构成特征向量。   
对训练集所有文件进行文本向量化：求出所有特征词在每个文件中的出现次数作为tf值，再与其idf相乘，得到新的tf-idf值，构成每个文本属性向量。   

## step2:进行模型训练：分别用到了knn算法和朴素贝叶斯算法。

#  具体代码：
选取特征词：[TFDIF](https://github.com/GongRuqin/bigdata/blob/master/TFIDF1.java)  
文本向量化：[TFIDF](https://github.com/GongRuqin/bigdata/blob/master/TFIDF.java)  

程序运行jar包：
[选取特征词](https://github.com/GongRuqin/bigdata/blob/master/project2.1.jar)  
[文本向量化](https://github.com/GongRuqin/bigdata/blob/master/project2.2.jar)
