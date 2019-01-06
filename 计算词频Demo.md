# 案例

句子：<br/>
Hello World Bye World<br/>
Hello Hadoop Goodbye Hadoop 

输出的结果：<br/>
Bye 1<br/>
Goodbye 1<br/>
Hadoop 2<br/>
Hello 2<br/>
World 2

# 导入库

share/hadoop/mapreducehadoop-common-xx.jar, <br/>
share/hadoop/common/hadoop-mapreduce-client-core-xx.jar

# MapReduce

MapReduce分三步处理：

1. map先输入本地数据，再以键值对的形式输出数据，存储到临时的路径里
2. 整理map输出的数据，相同key存储在同一节点内。
3. Reduce 异步处理map的输出数据。

```java
public static class StringTokenizerMapper 
		extends Mapper<Object, Text, Text, LongWritable> {
    
    private final LongWritable one = new LongWritable(1);
    private Text word = new Text();

    @Override
    public void map(Object key, Text value, Context context) 
        		throws IOException, InterruptedException {
    	//把句子分解成单词
        StringTokenizer str = new StringTokenizer(value.toString());
        //再遍历单词，以 key,value 的形式存储
        while (str.hasMoreTokens()) {
            word.set(str.nextToken());
            context.write(word, one);
        }
    }
}

public static class CountReducer 
    	extends Reducer<Text, LongWritable, Text, LongWritable> {
    
    private LongWritable result = new LongWritable();

    @Override
    public void reduce(Text key, Iterable<LongWritable> values, Context context) 
        		throws IOException, InterruptedException {
        long num = 0;

        //遍历读取Map的输出键值，计算词频
        for (LongWritable val : values) {
            num += val.get();
        }
        result.set(num);
        context.write(key, result);
    }
}
```

Map和Reduce通过Context通信的。

Mapper 类的输入键值对是文件和句子，输出键值对是单词和 int 集合。

Reducer 类的输入键值对是单词和 int 集合，输出键值对是单词和单词出现次数。

# 创建任务执行

```java
public static void main(String[] args) throws Exception {
    if (args.length < 2) {
        System.out.println("usage: WordCount <inDir> <outDir>");
    } else {
        Configuration conf = new Configuration();
        Path inDir = new Path(args[0]);
        Path outDir = new Path(args[1]);
        //创建任务
        Job wordCountJob = Job.getInstance(conf);
        wordCountJob.setJobName("word count");
        wordCountJob.setJarByClass(WordCountDemo.class);
        //设置文件输入和输出的路径
        FileInputFormat.setInputPaths(wordCountJob, inDir);
        FileOutputFormat.setOutputPath(wordCountJob, outDir);
        //设置输出的键值的类型
        wordCountJob.setOutputKeyClass(Text.class);
        wordCountJob.setOutputValueClass(LongWritable.class);

        wordCountJob.setMapperClass(StringTokenizerMapper.class);
        wordCountJob.setCombinerClass(CountReducer.class);
        wordCountJob.setReducerClass(CountReducer.class);
        //执行任务
        wordCountJob.waitForCompletion(true);
    }
}
```

设置的 Combiner 类要和 Reducer 类相同。它的负责合并 map 输出的数据，减少 reduce 端资源消耗。但只适用于计算总和以及求最大值的情况。

# IDEA 打包jar

设置：Project Structure -->  Artifacts --> Add --> JAR --> From model... --> 指定 Main Class
生成jar：Build --> Build Artifacts --> Build/Rebuild
文件会生成在 out/artifacts/项目名_jar/ 目录下。

# 查看结果

命令行

```
//上传文件
./bin/hdfs dfs -put words /user/<用户名>/
//计算并输出
./bin/hadoop jar .../out/artifacts/BigDataDemo_jar/BigDataDemo.jar wordcount /user/<用户名>/words /user/<用户名>/wordcount
//查看结果
./bin/hdfs dfs -cat /user/kokutouda/wordcount/part-r-00000

Bye	1
Goodbye	1
Hadoop	2
Hello	2
World	2
```





完整代码见 [WordCountDemo](https://github.com/KokutouDa/BigDataDemo/blob/master/src/com/kokutouda/wordcount/WordCountDemo.java)