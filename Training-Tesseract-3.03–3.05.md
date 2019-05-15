------------------------------------
## For training Neural net based LSTM Tesseract 4.00 see [Training Tesseract 4.00](https://github.com/tesseract-ocr/tesseract/wiki/TrainingTesseract-4.00)
-------------------------------------

## *如何使用提供的工具培训Tesseract 3.03-3.05以获得新语言.*


**重要说明**:在您投入时间和精力培训Tesseract之前,强烈建议您阅读[ImproveQuality](https://github.com/tesseract-ocr/tesseract/wiki/ImproveQuality)页面.


Tesseract 3.04和3.05提供[脚本](https://github.com/tesseract-ocr/tesseract/blob/3.05/training/tesstrain.sh),以便轻松执行Tesseract培训的各个阶段.
有关使用它的更多信息,请参见[tesstrain.sh](Training-Tesseract --- tesstrain.sh)页面.


[关于培训过程的问题](#问题 - 关于培训过程)


* [简介](#介绍)

* [背景和局限](#background-and-limitation)

* [需要额外的库](#additional-libraries-required)

* [构建培训工具](#building-the-training-tools)

* [需要数据文件](#data-files-required)
  
* [文本输入文件的要求](#requirements-for-text-input-files)
  
* [你能逃脱多少?](#how-little-can-you-get-away-with)
 

[**培训程序**](#training-procedure)

* [生成训练图像和文件夹](#generate-training-images-and-box-files)
  
* [准备文本文件](#prepare-a-text-file)
  
* [自动方法](#autootal-method)
  
* [旧手动方法](#old-manual-method)
    
* [制作盒子文件](#make-box-files)

* [运行Tesseract for Training](#run-tesseract-for-training)

* [生成unicharset文件](#generate-the-unicharset-file)
  
* [unicharset_extractor](#unicharset_extractor)
  
* [set_unicharset_properties](#set_unicharset_properties)

* [font_properties文件](#the-font_properties-file)

* [聚类](#clustering)
  
* [shapeclustering](#shapeclustering)
  
* [mtraraining](#mtraraining)
  
* [cntraining](#cnraining)

* [字典数据(可选)](#dictionary-data-optional)

* [unicharambigs文件](#the-unicharambigs-file)

* [全部放在一起](#put-it-all-together)


** **附录

* [* .tr文件格式](#the-tr-file-format)

* [unicharset文件格式](#the-unicharset-file-format)


#有关培训过程的问题


如果您在培训过程中遇到一些问题而需要帮助,请使用[tesseract-ocr](https://groups.google.com/forum/#!forum/tesseract-ocr)邮件列表来询问您的问题(s 
).


**请不要**报告您的问题并提出有关培训的问题[问题](https://github.com/tesseract-ocr/tesseract/issues)!


# 介绍


Tesseract 3.0x完全可以训练.
此页面描述了培训过程,提供了有关各种语言适用性的一些指导原则,以及对结果的期望.


在开始培训之前,请检查自3.04版开始已经提供[训练数据](https://github.com/tesseract-ocr/tesseract/wiki/Data-Files)的语言列表.


[第三方培训工具](AddOns)也可用于培训.


#背景和局限


Tesseract最初设计用于识别英文文本.
已经努力修改引擎及其培训系统,使其能够处理其他语言和UTF-8字符. 
Tesseract 3.0可以处理任何Unicode字符(使用UTF-8编码),但是它将成功使用的语言范围有限制,因此请在考虑此部分之前考虑此部分,然后再希望它能够很好地工作
你的特殊语言!


Tesseract 3.01添加了自上而下的语言,Tesseract 3.02添加了希伯来语(从右到左).


Tesseract目前使用名为cube的辅助引擎(包含在Tesseract 3.01及更高版本中)处理阿拉伯语和印地语等脚本. 
**不要尝试为4.0之前的阿拉伯语训练Tesseract版本(波斯语,乌尔都语等).
这是没有希望的.**对于仅使用[LSTM方法]的4.0列车(https://github.com/tesseract-ocr/tesseract/wiki/4.0-with-LSTM#training-tesseract-lstm-engine).


Google为3.04版本提供了[Traineddata](https://github.com/tesseract-ocr/tesseract/wiki/Data-Files)其他语言版本.


使用大字符集语言(如中文),Tesseract速度较慢,但​​似乎工作正常.


Tesseract需要通过明确分隔不同的字体来了解相同字符的不同形状.
字体数限制为64种字体.
请注意,运行时在很大程度上取决于提供的字体数量,超过32的训练将导致显着减慢.


# Additional Libraries required
Beginning with 3.03, additional libraries are required to build the training tools.
```
sudo apt-get install libicu-dev
sudo apt-get install libpango1.0-dev
sudo apt-get install libcairo2-dev
```

#构建培训工具


Beginning with 3.03, if you're compiling Tesseract from source you need to make and install the training tools with separate make commands. Once the above additional libraries have been installed, run the following from the tesseract source directory:
```
make training
sudo make training-install
```

#需要数据文件


要训​​练另一种语言,你必须在`tessdata`子目录中创建一些数据文件,然后使用`combine_tessdata`将它们拼凑成一个文件.
命名约定是`languagecode.file_name`已发布文件的语言代码遵循ISO 639-3标准,但可以使用任何字符串.
用于英语(3.0x)的文件是:
  
*`tessdata/eng.config`
  
*`tessdata/eng.unicharset`
  
*`tessdata/eng.unicharambigs`
  
*`tessdata/eng.inttemp`
  
*`tessdata/eng.pffmtable`
  
*`tessdata/eng.normproto`
  
*`tessdata/eng.punc-dawg`
  
*`tessdata/eng.word-dawg`
  
*`tessdata/eng.number-dawg`
  
*`tessdata/eng.freq-dawg`


......最后的嘎吱嘎吱的文件是:
  
*`tessdata/eng.traineddata`


和
  
*`tessdata/eng.user-words`

可能仍然是单独提供的.


训练的数据文件只是输入文件的串联,其中的目录包含已知文件类型的偏移量.
请参阅源代码中的ccutil/tessdatamanager.h以获取当前接受的文件名列表.


##文本输入文件的要求


文本输入文件(lang.config,lang.unicharambigs,font \ _properties,box文件,字典的单词列表......)需要满足以下条件:
  
*没有[BOM]的ASCII或UTF-8编码(http://en.wikipedia.org/wiki/Byte_order_mark)
  
* Unix [行尾标记](http://en.wikipedia.org/wiki/Newline)('\ n')
  
*最后一个字符必须是行结束标记('\ n').
某些文本编辑器会在文件末尾将其显示为空行.
如果省略这个,你将得到一条包含`last_char =='\ n'的错误信息:错误:断言失败......`.


##你有多少可以逃脱?


你必须**使用下面描述的程序创建`unicharset`,`inttemp`,`normproto`,`pffmtable`.
如果您只想识别有限范围的字体(例如单个字体),那么单个培训页面就足够了.
其他文件不需要提供,但很可能会提高准确性,具体取决于您的应用程序.


#培训程序


一些程序不可避免地是手动的.
提供尽可能多的自动化帮助.
下面引用的工具都内置在training子目录中.


您需要在输入文件所在的同一文件夹中运行所有命令.


##生成培训图像和文件夹


##准备一个文本文件


第一步是确定要使用的完整字符集,并准备包含一组示例的文本或文字处理器文件.
创建培训文件时要记住的最重要的几点是:


确保每个字符的样本数量最少. 
10很好,但5对于稀有字符是可以的.


应该有更多频繁字符的样本 - 至少20个.


Don't make the mistake of grouping all the non-letters together. Make the text more realistic.  
For example:
```
The quick brown fox jumps over the lazy dog. 0123456789 !@#$%^&(),.{}&lt;&gt;/?
```
is terrible! Much better is:
```
The (quick) brown {fox} jumps! over the $3,456.78 &lt;lazy&gt; #90 dog & duck/goose, as 12.5% of E-mail from aspammer@website.com is spam?
```
This gives the text-line finding code a much better chance of getting sensible baseline metrics for the special characters.

###自动化方法


*新增3.03 *


根据上述规范准备包含训练文本的UTF-8文本文件(`training_text.txt`).

获取您要识别的字体的truetype/opentype字体文件.

依次为每个字体运行以下命令以创建匹配的tif/box文件对.


```
training/text2image --text=training_text.txt --outputbase=[lang].[fontname].exp0 --font='Font Name' --fonts_dir=/path/to/your/fonts
```

请注意, -  font的参数可能包含空格,因此必须引用.
例如:


```
training/text2image --text=training_text.txt --outputbase=eng.TimesNewRomanBold.exp0 --font='Times New Roman Bold' --fonts_dir=/usr/share/fonts
```
To list all fonts in your system which can render the training text, run:  
```
training/text2image --text=training_text.txt --outputbase=eng --fonts_dir=/usr/share/fonts  --find_fonts --min_coverage=1.0 --render_per_font=false
```
In this example, the `training_text.txt` file contains text written in English. A 'eng.fontlist.txt' file will be created.

`text2image`有很多其他命令行参数可用.
运行`text2image --help`以获取更多信息.


如果你使用`text2image`,你可以转到[Run Tesseract for Training](#run-tesseract-for-training)步骤.


###旧手动方法


*训练数据应按字体分组.
理想情况下,单个字体的所有样本都应该放在一个tiff文件中,但这可能是多页tiff(如果你安装了libtiff或leptonica),所以单个字体的总训练数据可能是多页和很多10s
成千上万的字符,允许训练大字符集语言.
  
*无需训练多种尺寸. 
10分会做. 
(例外情况是非常小的文本.如果要识别x高度小于约15像素的文本,您应该专门训练它或者在尝试识别它们之前缩放图像.)
  
* **不要混合图像文件中的**(准确地说是在单个.tr文件中.)这将导致在聚类时丢弃要素,这会导致识别错误.
  
*如果您不确定如何格式化训练数据,下载页面上的示例空白文件将有所帮助.


接下来打印和扫描(或使用一些电子渲染方法)来创建训练页面的图像.
最多可以使用64个培训文件(多个页面).
最好创建混合的字体和样式(但在单独的文件中),包括斜体和粗体.


您还需要将训练文本保存为UTF-8文本文件,以便在必须将代码插入另一个文件的下一步中使用.


**澄清大量培训数据**

64个图像的限制是** FONTS的数量.**每个字体应放在一个多页tiff中,并且可以修改box文件以指定坐标后每个字符的页码.
因此,可以为任何给定字体创建任意大量的训练数据,从而允许训练大字符集语言.
多页tiff的替代方法是为单个字体创建许多单页tiff,然后必须将每种字体的tr文件合并为几个单字体tr文件.
在任何情况下,mftraining的输入tr文件都必须包含单个字体.


####制作盒子文件


请参见单独的[Make Box Files](https://github.com/tesseract-ocr/tesseract/wiki/Make-Box-Files)页面.


##运行Tesseract进行培训


For each of your training image, boxfile pairs, run Tesseract in training mode:
```
tesseract [lang].[fontname].exp[num].tif [lang].[fontname].exp[num] box.train
```

要么


```
tesseract [lang].[fontname].exp[num].tif [lang].[fontname].exp[num] box.train.stderr
```

**注意**尽管tesseract要求此步骤中存在语言数据,但不使用语言数据,因此无论您正在训练什么语言,英语都会使用.


第一个表单将所有错误发送到名为tesseract.log的文件.
第二种形式将所有错误发送给stderr.


请注意,框文件名必须与tif文件名匹配,包括路径,否则Tesseract将无法找到它.
此步骤的输出是`fontfile.tr`,其中包含训练页面的每个字符的功能. 
`[lang].[fontname] .exp [num] .txt`也将用一个换行符写,没有文字.


**重要**检查apply \ _box输出中的错误.
如果报告了FATALITIES,那么在您修复Box文件之前,没有必要继续进行培训.
新的box.train.stderr配置文件使得更容易选择输出的位置.
致命性通常表示此步骤未能找到您的方框文件中列出的某个字符的任何训练样本.
坐标是错误的,或者有关人物的形象有问题.
如果没有可用的字符样本,则无法识别,并且生成的inttemp文件稍后将与unicharset文件不匹配,并且Tesseract将中止.


可能发生的另一个错误**也是致命的并且需要注意**是关于“行n上的Box文件格式错误”的错误.
如果前面有“Bad utf-8 char ...”,则UTF-8代码不正确,需要修复.
错误“utf-8 string too long ...”表示您已超过字符描述的24字节限制.
如果您需要超过24个字节的说明,请提出问题.


无需编辑`[lang].[fontname] .exp [num] .tr`文件的内容.
其中的字体名称无需设置.


对于好奇的,[这里](#the-tr-file-format)是关于格式的一些信息.


##生成unicharset文件


Tesseract的unicharset文件包含有关Tesseract OCR引擎经过训练识别的每个符号(unichar)的信息.


目前,生成`unicharset`文件使用以下命令分两步完成:`unicharset_extractor`和`set_unicharset_properties`.


**注意:**每当生成`inttemp`,`normproto`和`pffmtable`时,必须重新生成`unicharset`文件(即,当更改框文件时,它们必须**重新创建),因为它们必须
同步.


有关`un​​icharset`文件格式的更多详细信息,请参阅[本附录](#the-unicharset-file-format).


### unicharset_extractor


Tesseract需要知道它可以输出的可能字符集.
要生成`unicharset`数据文件,请在上面生成的box文件中使用`unicharset_extractor`程序:


```
unicharset_extractor lang.fontname.exp0.box lang.fontname.exp1.box ...
```

### set \ _unicharset \ _properties


*新增3.03 *


此工具与一组数据文件一起允许在unicharset中添加额外的属性,主要是从字体获得的大小.


```
training/set_unicharset_properties -U input_unicharset -O output_unicharset --script_dir=training/langdata
```

`--cript-dir`应指向包含训练字符集的相关.unicharset文件的目录.
这些可以从[https://github.com/tesseract-ocr/langdata](https://github.com/tesseract-ocr/langdata))下载.


在运行`unicharset_extractor`和`set_unicharset_properties`之后,你应该得到一个`unicharset`文件,其中所有字段都设置为正确的值,就像在这个[例子](#an-example-of-the-unicharset-file)中一样.


## font \ _properties文件


现在您需要创建一个`font_properties`文本文件.
此文件的目的是提供在识别字体时将出现在输出中的字体样式信息.


`font_properties`文件的每一行格式如下:

`fontname``italic``bold``固定``serif``fraktur`

其中`fontname`是一个命名字体的字符串(不允许空格!),`italic`,`bold`,`fixed`,`serif`和`fraktur`都是简单的`0`或`1`标志,表示是否
该字体具有命名属性.


**例**:


```
timesitalic 1 0 0 1 0
```

`shapeclustering`和`mftraining`命令将使用`font_properties`文件.


运行`mftraining`时,[* .tr文件](#the-tr-file-format)中的每个`fontname`字段必须与`font_properties`文件中的`fontname`条目匹配,否则`mftraining`将中止.


**注意**:有一个默认的[font_properties](https://raw.githubusercontent.com/tesseract-ocr/langdata/master/font_properties)文件,其中包含位于langdata存储库中的3000种字体(不一定准确) 
.


##聚类


当提取了所有训练页面的角色特征时,我们需要将它们聚类以创建原型.


可以使用`shapeclustering`,`mtraraining`和`cntraining`程序对字符形状特征进行聚类:


### shapeclustering


除了印度语之外,通常不应使用`shapeclustering` **.**(对于拉丁字母语言,可能需要使用`shapeclustering`,其中基本字符与两个或多个非间距修饰符组合,例如ḗ, 
ɔ̄,r̥̄:这包括但不限于拉丁语转录中的印度语.如果不这样做将导致`mftraining`给出一个`断言失败:文件unicharset.cpp`错误.)


```
shapeclustering -F font_properties -U unicharset lang.fontname.exp0.tr lang.fontname.exp1.tr ...
```

`shapeclustering`通过形状聚类创建一个主形状表,并将其写入名为`shapetable`的文件.


### mftraining


```
mftraining -F font_properties -U unicharset -O lang.unicharset lang.fontname.exp0.tr lang.fontname.exp1.tr ...
```

-U文件是上面的`unicharset_extractor`生成的unicharset,而lang.unicharset是将给`combine_tessdata`的输出unicharset.


`mftraining`将输出另外两个数据文件:`inttemp`(形状原型)和`pffmtable`(每个字符的预期特征数).


**注意**:如果你没有运行`shapeclustering`,`mftraining`会生成`shapetable`文件.
你**必须**在训练有素的数据文件中包含这个`shapetable`,无论是否使用了`shapeclustering`.


### cntraining


```
cntraining lang.fontname.exp0.tr lang.fontname.exp1.tr ...
```

这将输出`normproto`数据文件(字符规范化灵敏度原型).


##字典数据(可选)


Tesseract每种语言最多使用8个字典文件.
这些都是可选的,并帮助Tesseract决定不同可能的字符组合的可能性.


其中七个文件被编码为有向非循环字图(DAWG),另一个是纯UTF-8文本文件:


| **Name** | **Type** | **Description** |
|:---------|:---------|:----------------|
| word-dawg | dawg     | A dawg made from dictionary words from the language. |
| freq-dawg | dawg     | A dawg made from the most frequent words which would have gone into word-dawg. |
| punc-dawg | dawg     | A dawg made from punctuation patterns found around words. The _"word"_ part is replaced by a single space. |
| number-dawg | dawg     | A dawg made from tokens which originally contained digits. Each digit is replaced by a space character. |
| bigram-dawg | dawg     | A dawg of word bigrams where the words are separated by a space and each digit is replaced by a _?_. |
| user-words | text     | A list of extra words to add to the dictionary. Usually left empty to be added by users if they require it; see [tesseract(1)](https://github.com/tesseract-ocr/tesseract/blob/13b7900ebf21fbccbc3d89ebf63cc7165b6ae2ca/doc/tesseract.1.asc#config-files-and-augmenting-with-user-data). |

要制作DAWG词典文件,首先需要一个适合您语言的词汇表.
您可以找到一个合适的字典文件,用作拼写检查器中词表的基础(例如[ispell](http://ficus-www.cs.ucla.edu/geoff/ispell-dictionaries.html),[aspell] 
(http://aspell.net/)或[hunspell](http://hunspell.sourceforge.net/)) - 小心许可证. 
wordlist格式化为UTF-8文本文件,每行一个单词.
将单词列表拆分为需要的集合,例如:常用单词和其余单词,然后使用`wordlist2dawg`制作DAWG文件:


```
wordlist2dawg frequent_words_list lang.freq-dawg lang.unicharset
wordlist2dawg words_list lang.word-dawg lang.unicharset
```

对于从右到左(RTL)编写的语言,如阿拉伯语和希伯来语,将`-r 1`添加到`wordlist2dawg`命令.


其他选项可以在[wordlist2dawg手册页]中找到(https://github.com/tesseract-ocr/tesseract/blob/master/doc/wordlist2dawg.1.asc)


**注意:**如果组合的训练数据中包含字典文件,则必须包含至少一个条目. 
`combine_tessdata`步骤不需要原本为空的字典文件.


应将异常拼写的单词添加到词典文件中.
不寻常的拼写可以包括带有标点符号或数字字符的字母字符的混合. 
(例如,i18n,l10n,google.com,news.bbc.co.uk,io9.com,utf8,ucs2)


如果您需要字典单词列表的示例文件,请取消组合(使用[combine \ _tessdata](https://github.com/tesseract-ocr/tesseract/blob/master/doc/combine_tessdata.1.asc))现有语言数据文件(
例如eng.traineddata)然后用[dawg2wordlist](https://github.com/tesseract-ocr/tesseract/blob/master/doc/dawg2wordlist.1.asc)提取wordlist


## unicharambigs文件


`unicharambigs`文件是一个文本文件,用于描述字符或字符集之间可能存在的歧义,并且是手动生成的.


要了解文件格式,请查看以下示例:


```
v1
2       ' '     1       "       1
1       m       2       r n     0
3       i i i   1       m       0
```

第一行是版本标识符.


The remaining lines are **tab** separated fields, in the following format:  
```
<number of characters for match source> <characters for match source> <number of characters for match target> <characters for match target> <type indicator>
```

类型指示符[可能](https://github.com/tesseract-ocr/tesseract/blob/master/ccutil/ambigs.h#L44)以下值:


| **Value** | **Type** | **Description** |
|:----------|:---------|:----------------|
| 0         | A non-mandatory substitution. | This informs tesseract to consider the ambiguity as a hint to the segmentation search that it should continue working if replacement of 'source' with 'target' creates a dictionary word from a non-dictionary word. Dictionary words that can be turned to another dictionary word via the ambiguity will not be used to train the adaptive classifier. |
| 1         | A mandatory substitution. | This informs tesseract to always replace the matched 'source' with the 'target' strings. |

| **Example line** | **Explanation** |
|:-----------------|:----------------|
| 2       ' '     1       "       1 | A double quote (") should be substituted **whenever** 2 consecutive single quotes (') are seen. |
| 1       m       2       r n     0 | The characters 'rn' may sometimes be recognized incorrectly as 'm'. |
| 3       i i i   1       m       0 | The character 'm' may sometimes be recognized incorrectly as the sequence 'iii'. |

每个单独的角色必须包含在unicharset中.
也就是说,所使用的所有字符都必须是正在训练的语言的一部分.


规则不是双向的,因此如果你想在检测到'm'时考虑'rn',反之亦然,你需要为每个规则做一个规则.


3.03及更高版本支持unicharambigs文件的一种新的,更简单的格式:


```
v2
'' " 1
m rn 0
iii m 0
```

在这种格式中,“错误”和“更正”是由空格分隔的简单UTF-8字符串,并且在另一个空格之后,与v1相同的类型说明符(0表示可选,1表示强制替换).
请注意,这种更简单格式的缺点是Tesseract必须将UTF-8字符串编码为unicharset的组件.
在复杂的脚本中,此编码可能不明确.
在这种情况下,选择编码以便为每个组件使用最少的UTF-8字符,即最短的单字节组件将构成编码.


与训练中使用的大多数其他文件一样,`unicharambigs`文件必须编码为UTF-8,并且必须以换行符结尾.


`unicharambigs`格式也在[unicharambigs(5)手册页](https://github.com/tesseract-ocr/tesseract/blob/master/doc/unicharambigs.5.asc)中描述.


`unicharambigs`文件也可能不存在.


#把它们放在一起


That is all there is to it! All you need to do now is collect together all the files (`shapetable`, `normproto`, `inttemp`, `pffmtable`, `unicharset`) and rename them with a `lang.` prefix (for example `eng.`), and then run `combine_tessdata` on them as follows:
```
combine_tessdata lang.
```

虽然您可以使用任何您喜欢的字符串作为语言代码,但我们建议您使用3个字母的代码

为您的语言匹配[ISO 639-2代码]之一(http://en.wikipedia.org/wiki/List_of_ISO_639-2_codes).


The resulting lang.traineddata goes in your tessdata directory. Tesseract can then recognize text in your language (in theory) with the following:
```
tesseract image.tif output -l lang
```

更多`combine_tessdata`的选项可以在[手册页](https://github.com/tesseract-ocr/tesseract/blob/master/doc/combine_tessdata.1.asc)或其评论[源代码]中找到
](https://github.com/tesseract-ocr/tesseract/blob/master/training/combine_tessdata.cpp#L23).


您可以在第三方在线[Traineddata inspector](https://te-traineddata-ui.herokuapp.com)中检查一些训练有素的数据文件的内部结构.


#附录


## * .tr文件格式


box文件中的每个字符在.tr文件中都有一组相应的条目(按顺序),如下所示:


```
<fontname> <character> <left> <top> <right> <bottom> <pagenum>
 4
mf <number of features>
<x> <y> <length> <dir> 0 0
...
cn 1
<ypos> <length> <x2ndmoment> <y2ndmoment>
if <number of features>
<x> <y> <dir>
...
tb 1
<bottom> <top> <width>
```

微特征(`mf`)是规范化为的轮廓的多边形分段

第一和第二时刻. 
`mf`行后面会跟一组由\ <feature of features>确定的行.

x是x位置[-0.5,0.5]

y是y位置[-0.25,0.75]

length是多边形段的长度[0,1.0]

dir是段的方向[0,1.0]


Char Norm功能(`cn`)用于校正标准化的时刻

区分位置和大小(例如`c` vs`C`和`,`vs`'`)


`if`  -  Int Features


`tb`  - 地理特征


## unicharset文件格式


Tesseract的unicharset文件包含有关Tesseract OCR引擎经过训练识别的每个符号(unichar)的信息.


unicharset文件的第一行包含文件中的unichars数.


在此行之后,每个后续行提供单个unichar的信息.
第一个这样的行包含为空格字符保留的占位符.


每个unichar在Tesseract中通过其Unichar ID引用,Unichar ID是unicharset文件中的行号(减1).
因此,空间得到unichar 0.


unicharset文件中的每个unichar行都应该包含以空格分隔的字段:

`character``properties``glyph_metrics``Script``other_case``方向``镜子``normed_form`


*`字符`

要为此unichar生成的UTF-8编码字符串.

*`属性`

字符属性的整数掩码,每位一个.
从最小到最重要的位,这些是:isalpha,islower,isupper,isdigit,ispunctuation.

*`glyph_metrics`

十个以逗号分隔的整数,表示在基线标准化坐标系中找到该字形的各种标准,其中128被标准化为x高度.
  
 - `min_bottom`,`max_bottom`

可以找到角色底部的范围.
  
 - `min_top`,`max_top`

可以找到字符顶部的范围.
  
 - `min_width`,`max_width`

字符的水平宽度.
  
 - `min_bearing`,`max_bearing`

角色的最左边部分开始与通常的起始位置相距多远.
  
 - `min_advance`,`max_advance`

离打印机的单元格还有多远,我们才能开始下一个字符.

*`脚本`

脚本的名称(拉丁语,普通语,希腊语,西里尔语,汉语,NULL).

*`other_case`

此角色的另一个案例版本的Unichar ID(上部或下部).

*`方向`

此字符的Unicode BiDi方向,由ICU的枚举UCharDirection定义. 
(0 =从左到右,1 =从右到左,2 =欧洲数字......)

*`镜子`

此角色的双向镜像的Unichar ID.
例如,开放式paren的镜子很接近,但是Latin Capital C没有镜子,所以它仍然是拉丁语C.

*`normed_form`

UTF-8表示该unichar的“标准化形式”,目的是在给定地面实况文本的情况下将模块归咎于错误.
例如,左或右单引号可以标准化为ASCII引号.


### unicharset文件的一个示例


```
110
NULL 0 NULL 0
N 5 59,68,216,255,87,236,0,27,104,227 Latin 11 0 1 N
Y 5 59,68,216,255,91,205,0,47,91,223 Latin 33 0 2 Y
1 8 59,69,203,255,45,128,0,66,74,173 Common 3 2 3 1
9 8 18,66,203,255,89,156,0,39,104,173 Common 4 2 4 9
a 3 58,65,186,198,85,164,0,26,97,185 Latin 56 0 5 a
...
```

###更多关于`properties`字段的信息


这是另一个例子.
为简单起见,在此示例中仅显示每行中的前两个字段.
其他字段被省略.


```
...
; 10 ...
b 3 ...
W 5 ...
7 8 ...
= 0 ...
...
```


**Char** | **Punctuation** | **Digit** | **Upper** | **Lower** |  **Alpha** | **Binary num** |  **Hex.**
:------: | :-------------: | :-------: | :--------: | :------: | :--------: | :------------: | --------:
; | 1 | 0 | 0 | 0 | 0 | 10000 | 10
b | 0 | 0 | 0 | 1 | 1 | 00011 | 3
W | 0 | 0 | 1 | 0 | 1 | 00101 | 5
7 | 0 | 1 | 0 | 0 | 0 | 01000 | 8
= | 0 | 0 | 0 | 0 | 0 | 00000 | 0

在第2-6列中,“0”表示“否”,“1”表示“是”.


