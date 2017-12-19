### 151220032 龚茹沁
# 程序设计说明
## step1:数据集和训练集预处理:文本向量化
TrainingData：
将每个情感偏好的文件夹里面的新闻进行分词，计算每个单词tf-idf值，并且降序输出。在排名前30的词中选取15个单词作为此文本属性的特征词。   
共45个词语与其tf-idf值构成特征向量。   
对训练集所有文件进行文本向量化：求出所有特征词在每个文件中的出现次数作为tf值，再与其idf相乘，得到新的tf-idf值，构成每个文本属性向量。   

## step2:进行模型训练：分别用到了knn算法和朴素贝叶斯算法。
knn算法思想：对于每个测试集的文本向量，求出k个离此向量最近的训练集向量。并判断此k个向量从属哪个分类，多数所属的类别即作为测试集文本所属类别。
朴素贝叶斯算法：

#  具体代码：
## 选取特征词：[TFDIF](https://github.com/GongRuqin/bigdata/blob/master/TFIDF1.java)  
### 代码说明：  
分为三个mapreduce过程。  
第一个map过程public static class Mapper_Part1 进行分词和词频写入，并且统计出现的所有单词数目。  
第一个reduce过程public static class Combiner_Part1进行词频统计，并算出每个单词的tf值（=某单词在某文本出现的次数/所有单词量） 
还执行了一次自己的partition过程，利用hash函数，将不同文件的输出结果放在不同的结果文件中，方便查看。此路径为输入的临时路径，之后执行过程会有说明。  
第二个map过程public static class Mapper_Part2统计单词在所有文章出现的次数。  
第二个reduce过程public static class Reduce_Part2算出单词idf值：某单词在所有文本中出现次数/所有文本。并将tf与idf相乘，得到每个单词的tf-idf值。
第三个mapreduce过程则为将所有单词与其tf-idf值降序输出。用到了之前写过的排序函数public static class DescComparator extends WritableComparator，大致思路与project1.wordcount类似。  

## 文本向量化：[TFIDF](https://github.com/GongRuqin/bigdata/blob/master/TFIDF.java)  
### 代码说明：  
进行了两次mapreduce过程，大致思路与之前选特征值求tf-idf的思路相同。只是在第一次map做分词写入的时候，只写入了特征词的词频。  
第一次mapreduce过程统计特征词在特定文本中出现的次数。  
第二次mapreduce过程则为求单词的idf值。并将其与tf值相乘。得到特征词在每个文本中的tf-idf值作为文本向量。由于之前每个情感下挑选了15个特征词，共45个特征词。文本向量化的结果为45维向量+所属类别。  
类别设置：positive：1，negative：2，neutral：3  未知：-1（此为训练集ouput类别结果） 


## knn算法：[KNN](https://github.com/GongRuqin/bigdata/blob/master/KNN0.java)  
### 代码说明：  

## 朴素贝叶斯算法：[Bayes](https://github.com/GongRuqin/bigdata/blob/master/bayes.java)
### 代码说明：

程序运行jar包：
[选取特征词](https://github.com/GongRuqin/bigdata/blob/master/project2.1.jar)  
[文本向量化](https://github.com/GongRuqin/bigdata/blob/master/project2.2.jar)