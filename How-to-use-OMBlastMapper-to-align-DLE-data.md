Introduction 
------------
At first, **OMBlast** mapper was designed for Irys data and data from other optical mapping providers. With the release of the Saphyr platform by Bionano Genomics, the throughput, map length and label density have been increased. To make **OMBlast** better to be applied for Saphyr data, particularly for the DLE-1 data, recently, we have updated the source code. 

You may download the latest version on the [release page](https://github.com/TF-Chan-Lab/OMTools/releases) or directly clone the source code from the [main page](https://github.com/TF-Chan-Lab/OMTools) to compile.

How to run OMBlastMapper  
------------
### For Irys data

You may refer to the command line below 

```
maxRam="" ## the max ram used. 
omtools="" ## full path to OMTools.jar
refCMAP="" ## full path to the reference cmap file
bnx="" ## full path to the bnx file 
outDir="" ## full path to the output directory 
prefix="" ##output prefix 
alignmentjoinmode="" ## for instance: 3
filtermode="" ## for instance: 1
minscore="" ## for instance: 50
threads="" ##number of threads
$ java -Xmx${maxRam} -jar ${omtools} OMBlastMapper --refmapin ${refCMAP} --optmapin ${bnx} \
    --optresout ${outDir}/{prefix}.oma --alignmentjoinmode ${alignmentjoinmode} \
    --filtermode ${filtermode} --minscore ${minscore} --thread ${threads}
```

**NOTE: You may adjust the parameters above depending on the purpose of your project**

### For Saphry/DLE data

As the throughput, map length and label density have been improved, the parameters used in Irys data analysis may be not suitable for the Saphyr data. Hence, we give some advice to help run OMBlastMapper.

* Advice 1
```
* Increase the size of RAM 
* Decrease the number of threads 
```
If you align long contigs to a reference, you may further increase the RAM size, for instance 200GB depending on your data and the computing resource you have. If your job still fail after the attempt of advice 1, you may consider advice 1 + advice 2.

* Advice 2
```
* set alignmentjoinmode to 0 and set minconf to 0 in your first round running 
* Perform a partial alignment joining using ResultTools
```
During the partial alignment joining, you may need to run twice. The first run we advice
```
* set alignmentjoinmode to 1
* set minscore to a number greater than 50
```
The second run, we advice 
```
* set alignmentjoinmode to 3
```

