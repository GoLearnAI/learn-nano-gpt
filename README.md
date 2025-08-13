# learn-nano-gpt
Code for course "Lets build GPT from scratch"

# 2025/8/13记录
今天进行了一个简单的学习、阅读与代码编写，初步了解了一些“黑话”。

+ token，一个数字，自然语言中的一个单词、一个字母被转化成一个数字的形式。
+ vocabulary，一个词汇表，记录着词汇与数字之间的转换关系
+ encode、decode，即编码与解码
+ batch_size，模型同时处理的样本数量
+ block_size，模型处理的样本的最大长度

现在，模型能够在input.txt上进行初步的训练，并输出一些存在规律的乱码，但目前仅仅只是根据文本的最后一个字符预测下一个字符，token之间还没有对话存在。