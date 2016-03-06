### Motivation
Language detection is one of the most important steps in Natural Language Processing (NLP). There are many implementations of language detectors available which perform well. The problem is, they work well on corpora with long texts. But what if we use short texts? For instance, the social media platform Twitter only allows so called _Tweets_ which are limited to 140 characters. Regular texts and Tweets have some significant differencies.

![](http://i.imgur.com/vcWHYRV.png)

Language detectors can vary in their way of working. Some are based on N-gram profiles, others on word lists (_dictionaries_).


### Experimental Setting

We evaluated in total **five** different Language Detector implementations. The identifiers and their working method are listed below.

![](http://i.imgur.com/Zs17ROu.png)

The two corpora we evaluated on are the **TwitterLID** and **LIGA** corpus which both only contain Twitter data. Each corpus has their own different set of languages and thus we cannot use a corpora pool. We also limit the range of languages for each Language Identifier, so if a corpus consists of _German_ and _English_ tweets a Language Detector cannot classify one of them as _Italian_. To do so, some implementations need a separate configuration file. We also measure the runtime of each identifier before the execution starts and directly after it ends. Finally, after evaluating the classification choices we store all results in a file for further inspections. The workflow can be seen below.

![](http://i.imgur.com/60nszKU.png)

### Results

![](http://i.imgur.com/cxmexlV.png)

The _TwitterLID_ corpus is split into _training_ and _test set_.

![](http://i.imgur.com/AWHbLSS.png)

![](http://i.imgur.com/aUoiCkY.png)

Surprisingly, the _Language Detector Web1T_ reaches the best accuracy, even though N-gram based Language Identifiers are considered as state of the art. On the other hand, we can cleary see that N-Gram tokenization provides a better speed and thus _Optimaize_ is suitable if you wish a good combination of speed and accuracy.

