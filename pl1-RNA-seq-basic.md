# RNA-seq Basic

この演習ではシロイヌナズナを材料に、RNA-seq解析のパイプラインを学ぶ。シロイヌナズナ(_Arabidopsis thaliana_)はアブラナ科の植物でモデル植物として広く研究されている。今回の実験では、明暗異なる２条件で生育した植物の遺伝子発現を比較するためにRNA-seq解析を行った。条件は、2D sample (2-day dark；2日間暗環境で生育させた黄色芽生え)と2D2L sample (2-day dark + 2-day light; 2日間暗環境で生育させた後に2日間明環境で生育させた緑化芽生え）の２つ。それぞれ繰り替えし実験を3回行った(biological replicates)。つまり２条件x3反復＝６サンプル、となる。それぞれのサンプル植物から定法に従ってRNAを抽出し、ショートリード型次世代シーケンサーIllumina用のRNA-seqライブラリを作成した。完成したライブラリはIllumina社のMiSeqでpaired-end（インサートの両端を読む）の条件で76bpずつシークエンスした。今回の演習で提供するシーケンスデータは、シーケンサーから得られた生リードをすでに前処理 (cutadaptを利用して無駄なアダプター配列や質の低い配列を除去)してある。

この演習の目標は、HISAT2 -> StringTie -> edgeR のパイプラインの学習を通して、明暗条件の差で発現の差がある遺伝子=DEG (differential expressed genes)を同定することである。

このパイプラインは[基礎生物学研究所 ゲノムインフォマティクストレーニングコース（GITC）](https://github.com/nibb-gitc/gitc2023mar-rnaseq/wiki)の演習問題 case2 をベースに、作成した。


## クラウド環境構築 AWS webコンソール編

Notes: 重信がウェブコンソールでEC2を作成した時の画面のキャプチャがこちら。

* [PDF](https://github.com/shujishigenobu/omics-collab-cm-nibb/blob/main/wiki_data/files/230319a-LaunchEC2_shige_Console_capture.pdf)

Setting

* OS: Ubuntu 22.04LTS
* instance type: t3a.xlarge
* EBS: 30GB type=gp3 （もう少し少なめでも大丈夫かも）

## 環境構築 ソフトウェアインストール

このセクション、2023-3-22　重信初稿

ssh でEC2にログイン

apt で必要最低限のソフトウェアをインストール

```
sudo apt-get update
sudo apt-get upgrade

sudo apt install emacs-nox  # もしくは何らかのテキストエディタ
sudo apt install unzip
```

今回のバイオインフォマティクス環境は基本的にbiocondaで整える。

miniconda のinstall

公式HPの指示通り。

```
wget https://repo.anaconda.com/miniconda/Miniconda3-py310_23.1.0-1-Linux-x86_64.sh
bash Miniconda3-py310_23.1.0-1-Linux-x86_64.sh -b -p $HOME/miniconda
source ~/miniconda/bin/activate
conda init
```
一度logout then login again.

condanの設定
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

このチュートリアル用に、conda environmentを作成

```
conda create -n tutorial-rnaseq
conda activate tutorial-rnaseq
```

condaによるソフトウェアのインストール

```
conda install hisat2=2.2.1
conda install stringtie=2.2.1
conda install samtools=1.16.1
conda install bioconductor-edger=3.40.0
conda install seqkit=2.4.0
```

ここから下の記述は、オンプレ用のチュートリアルのコピペ。順次改訂する。(重信 230322)

## Overview

### Workflow

* 1. リードをゲノムにマップする。ソフトウェアは、hisat2を使う。
* 2. マッピング結果から遺伝子ごとにリード数をカウントする。ソフトウェアは、stringtieを使う。
* 3. ２で得られたカウントデータに基づいて明暗条件の２群間比較の統計解析を行う。ソフトウェアは、edgeRを使う。

## Data

データファイルをXから取得する [FIXME]

Input reads

ファイルは、~/data/reads [FIXME]　にある。paired-end シーケンスしているので（断片の両方から読んでいる）、６サンプルそれぞれ、２つずつファイルがある(Read1, Read2もしくはforward, reverseと呼ばれる）。

* 2D_rep1: 実験条件＝2日間暗条件, 繰り返し実験#1: 2D_rep1_R1.fastq, 2D_rep1_R2.fastq [R1: Read1 (Fwd); R2: Read2 (Rev) 以下同様]
* 2D_rep2: 実験条件＝2日間暗条件 繰り返し実験#2: 2D_rep2_R1.fastq, 2D_rep2_R2.fastq
* 2D_rep3: 実験条件＝2日間暗条件, 繰り返し実験#3: 2D_rep3_R1.fastq, 2D_rep3_R2.fastq
* 2D2L_rep1: 実験条件＝2日間暗条件の後2日間明条件, 繰り返し実験#1: 2D2L_rep1_R1.fastq, 2D2L_rep1_R2.fastq
* 2D2L_rep2: 実験条件＝2日間暗条件の後2日間明条件, 繰り返し実験#2: 2D2L_rep2_R1.fastq, 2D2L_rep2_R2.fastq
* 2D2L_rep3: 実験条件＝2日間暗条件の後2日間明条件, 繰り返し実験#3, 2D2L_rep3_R1.fastq, 2D2L_rep3_R2.fastq

Reference

* genome sequence: genome.fa -- シロイヌナズナのゲノムシーケンス。FASTA フォーマット。
* gene annotation: genes.gtf -- シロイヌナズナの遺伝子アノテーション情報。GTF フォーマット。

Software

* hisat2 
* stringtie
* samtools
* edgeR

上記環境構築のステップでインストール済み。

## Preparation
### Prepare working directory

作業ディレクトリを作成し、以下の解析はその下で作業しよう。

```
$ mkdir project-1
$ cd project-1
```
ファイルにアクセスしやすいようにシンボリックリンクを貼っておこう。
```
ln -s ../data/genome.fa
ln -s ../data/genes.gtf
ln -s ../data/reads
```

インストールしたconda環境をactivateする（まだであれば）
```
conda activate tutorial-rnaseq
```

### Sequence reads

解析対象のシーケンスリードの基本情報（リードの本数や長さなど）を取得する。seqkitの stats サブコマンドが便利。

```
seqkit stats ../data/reads/*.fastq,gz
```
出力結果の例
```
file                              format  type  num_seqs     sum_len  min_len  avg_len  max_len
data/reads/2D2L_rep1_R1.fastq.gz  FASTQ   DNA    539,633  40,955,449       50     75.9       76
data/reads/2D2L_rep1_R2.fastq.gz  FASTQ   DNA    539,633  40,933,587       50     75.9       76
data/reads/2D2L_rep2_R1.fastq.gz  FASTQ   DNA    479,469  36,390,170       50     75.9       76
data/reads/2D2L_rep2_R2.fastq.gz  FASTQ   DNA    479,469  36,371,085       50     75.9       76
data/reads/2D2L_rep3_R1.fastq.gz  FASTQ   DNA    403,488  30,623,819       50     75.9       76
data/reads/2D2L_rep3_R2.fastq.gz  FASTQ   DNA    403,488  30,610,016       50     75.9       76
data/reads/2D_rep1_R1.fastq.gz    FASTQ   DNA    377,791  28,676,854       50     75.9       76
data/reads/2D_rep1_R2.fastq.gz    FASTQ   DNA    377,791  28,657,121       50     75.9       76
data/reads/2D_rep2_R1.fastq.gz    FASTQ   DNA    328,491  24,922,717       50     75.9       76
data/reads/2D_rep2_R2.fastq.gz    FASTQ   DNA    328,491  24,919,185       50     75.9       76
data/reads/2D_rep3_R1.fastq.gz    FASTQ   DNA    430,418  32,661,169       50     75.9       76
data/reads/2D_rep3_R2.fastq.gz    FASTQ   DNA    430,418  32,648,214       50     75.9       76
```

## ゲノムへのマッピングをhisat2で行う

### hisat2検索用のインデックスを作成

hisat2で検索するためにはリファレンスゲノムの配列をインデックス化する準備が必要

```
hisat2-build ../genome.fa genome
```

genome.1.ht2　など８つのファイルが生成される。

### hisat2を使ってマッピング

hisat2を使ってリード配列をゲノム（上記で作成したインデックスを利用）にマッピングする。まず、hisat2コマンドの使い方を確認。

```
hisat2 --help

Usage:
  hisat2 [options]* -x <ht2-idx> {-1 <m1> -2 <m2> | -U <r>} [-S <sam>]

  <ht2-idx>  Index filename prefix (minus trailing .X.ht2).
  <m1>       Files with #1 mates, paired with files in <m2>.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <m2>       Files with #2 mates, paired with files in <m1>.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <r>        Files with unpaired reads.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <sam>      File for SAM output (default: stdout)

  <m1>, <m2>, <r> can be comma-separated lists (no whitespace) and can be
  specified many times.  E.g. '-U file1.fq,file2.fq -U file3.fq'.

以下略
```
-x の後に先ほど作成したインデックス名。今回はpaired-endシーケンスなので、-1と-2オプションでそれぞれRead1, Read2のファイル名を指定。出力はsamフォーマットで欲しいので、-Sの後に出力先のファイル名。

（例）
```
hisat2 -p 4 --dta -x genome -1 reads/2D_rep1_R1.fastq.gz -2 reads/2D_rep1_R2.fastq.gz -S 2D_rep1.sam
```

その他のオプションの説明

* -p:  number of alignment threads。利用している計算機環境に合わせて設定する。今回使っているEC2はvCPUが４つなので４以下を指定。
* --dta:  report alignments tailored for transcript assemblers including StringTie. この後、StringTieを使うので、このオプションをつける。

他の５つも同様に。

```
 hisat2 -p 4 --dta -x genome -1 reads/2D_rep2_R1.fastq.gz -2 reads/2D_rep2_R2.fastq.gz -S 2D_rep2.sam
 hisat2 -p 4 --dta -x genome -1 reads/2D_rep3_R1.fastq.gz -2 reads/2D_rep3_R2.fastq.gz -S 2D_rep3.sam
 hisat2 -p 4 --dta -x genome -1 reads/2D2L_rep1_R1.fastq.gz -2 reads/2D2L_rep1_R2.fastq.gz -S 2D2L_rep1.sam
 hisat2 -p 4 --dta -x genome -1 reads/2D2L_rep2_R1.fastq.gz -2 reads/2D2L_rep2_R2.fastq.gz -S 2D2L_rep2.sam
 hisat2 -p 4 --dta -x genome -1 reads/2D2L_rep3_R1.fastq.gz -2 reads/2D2L_rep3_R2.fastq.gz -S 2D2L_rep3.sam
```

### Inspect Results

hisat2実行時にmappning stats情報がreportされる。これは記録しておくとよい。

あるいは以下、--new-summary --summary-fileのオプションを付けておくと、mappning stats情報が指定するファイルに出力される。
また後述のmultiqcで、さらにまとめたreportを得ることもできる。

```
$ hisat2 -p 4 --dta --new-summary --summary-file 2D_rep1.summary -x genome -1 reads/2D_rep1_R1.fastq.gz -2 reads/2D_rep1_R2.fastq.gz -S 2D_rep1.sam
```

## SAM フォーマットから BAMへの変換

hisat2の結果ファイルをSAMフォーマットからBAMに変換する。さらにインデックスを作成する。これらの処理には、samtoolsを使う。

```
samtools sort -@ 3 -o 2D_rep1.sorted.bam  2D_rep1.sam
samtools index 2D_rep1.sorted.bam
```

他の５つも同様。ちなみに、シェルスクリプトで６つ自動で処理するには以下のようにする。
```bash
for f in *sam
do 
  samtools sort -@ 3 -o `basename $f .sam`.sorted.bam $f
done

for f in *bam
do
  samtools index $f
done
```


### ゲノムブラウザでマッピング結果を可視化

ゲノムブラウザIGV上で、マッピング結果を可視化する。

1. 手元のマシンに全ての ```sorted.bam``` を ```scp``` コマンドで転送してくること。

2. IGVを立上げる。

3. メニュー ```Genomes > Load Genome From File...``` で ```ｇenome.fa``` を選択、```File > Load from File ...``` 
で ```genes.gtf``` を選択

4. ```File > Load from File ...``` で作製した ```.sorted.bam``` を読み込む

5. 適当にズームアップする。


<img src="https://raw.githubusercontent.com/nibb-gitc/gitc2015a-rnaseq/master/images4wiki/ws_2012_000661.png" width="320">




## Transcript assembly and quantification with StringTie

```
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D_rep1/2D_rep1.gtf 2D_rep1.sorted.bam
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D_rep2/2D_rep2.gtf 2D_rep2.sorted.bam
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D_rep3/2D_rep3.gtf 2D_rep3.sorted.bam
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D2L_rep1/2D2L_rep1.gtf 2D2L_rep1.sorted.bam
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D2L_rep2/2D2L_rep2.gtf 2D2L_rep2.sorted.bam
 stringtie -p 4 -e -G genes.gtf -o stringtie_count_no_e/2D2L_rep3/2D2L_rep3.gtf 2D2L_rep3.sorted.bam
```

ここれは、-e オプションをつけることによりgtfファイルに記載されている遺伝子モデルのみを解析対象にする。もし-eをつけなければ新規の遺伝子を探索する。

出力されたgtfファイルのリストを作成
sample.list
```
stringtie_count_no_e/2D_rep1/2D_rep1.gtf
stringtie_count_no_e/2D_rep2/2D_rep2.gtf
stringtie_count_no_e/2D_rep3/2D_rep3.gtf
stringtie_count_no_e/2D2L_rep1/2D2L_rep1.gtf
stringtie_count_no_e/2D2L_rep2/2D2L_rep2.gtf
stringtie_count_no_e/2D2L_rep3/2D2L_rep3.gtf
```
ここではcommand user interfaceで以下の流れで作製
```
emacs sample.list
stringtie_count_no_e/2D_rep1/2D_rep1.gtf
stringtie_count_no_e/2D_rep2/2D_rep2.gtf
stringtie_count_no_e/2D_rep3/2D_rep3.gtf
stringtie_count_no_e/2D2L_rep1/2D2L_rep1.gtf
stringtie_count_no_e/2D2L_rep2/2D2L_rep2.gtf
stringtie_count_no_e/2D2L_rep3/2D2L_rep3.gtf
C-x C-c　←ctrlキーを押しながらxおよびc
y ←で確認
```

元のgene.gtfファイルに新規に見出されたgtfがmergeされたgtfファイルが出力される。

```
stringtie --merge -p 4 -G ../genes.gtf -o stringtie_merged_no_e.gtf sample.list

```
## Inspect new anntation

gffcompareを使って、stringtie mergeによって追加されたgtf情報を確認

```
gffcompare -r ../genes.gtf -o merged stringtie_merged_no_e.gtf
```
merged.statsを見る、以下新規に229のexonが見出されている。
```
# gffcompare v0.12.6 | Command line was:
#gffcompare -r ../genes.gtf -o merged stringtie_merged_no_e.gtf
#

#= Summary for dataset: stringtie_merged_no_e.gtf 
#     Query mRNAs :   44126 in   33311 loci  (32630 multi-exon transcripts)
#            (7113 multi-transcript loci, ~1.3 transcripts per locus)
# Reference mRNAs :   41611 in   33350 loci  (30130 multi-exon)
# Super-loci w/ reference transcripts:    33274
#-----------------| Sensitivity | Precision  |
        Base level:   100.0     |    99.5    |
        Exon level:    99.6     |    97.5    |
      Intron level:   100.0     |    99.1    |
Intron chain level:   100.0     |    92.3    |
  Transcript level:    99.9     |    94.2    |
       Locus level:    99.9     |    99.8    |

     Matching intron chains:   30127
       Matching transcripts:   41551
              Matching loci:   33321

          Missed exons:       0/169268  (  0.0%)
           Novel exons:     229/171803  (  0.1%)
        Missed introns:       0/127896  (  0.0%)
         Novel introns:     232/129089  (  0.2%)
           Missed loci:       0/33350   (  0.0%)
            Novel loci:      37/33311   (  0.1%)

 Total union super-loci across all input datasets: 33311 
44126 out of 44126 consensus transcripts written in merged.annotated.gtf (0 discarded as redundant)
```

## Transcript quantification with StringTie
再度、この新しいgtfファイルをrefとして、今度は-eを付加してカウントさせる。
```
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D_rep1/2D_rep1.gtf 2D_rep1.sorted.bam
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D_rep2/2D_rep2.gtf 2D_rep2.sorted.bam
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D_rep3/2D_rep3.gtf 2D_rep3.sorted.bam
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D2L_rep1/2D2L_rep1.gtf 2D2L_rep1.sorted.bam
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D2L_rep2/2D2L_rep2.gtf 2D2L_rep2.sorted.bam
$ stringtie -p 4 -e -G stringtie_merged_no_e.gtf -o stringtie_count_e/2D2L_rep3/2D2L_rep3.gtf 2D2L_rep3.sorted.bam
```

## Build count matrix

prepDE.pyあるいはprepDE.py3 を使う。(stringtie開発者がedgeR / DEseq2用に提供)

```
$ prepDE.py3 -i stringtie_count_e
```

Results => transcript_count_matrix.csv, gene_count_matrix.csv

less コマンドで確認


## DEG test using edgeR
```R
> library(edgeR)
> dat <- read.csv("gene_count_matrix.csv",row.names=1)
> head(dat)
                    X2D2L_rep1 X2D2L_rep2 X2D2L_rep3 X2D_rep1 X2D_rep2 X2D_rep3
MSTRG.1|ARV1                 8          8          4        5        0       19
AT1G01060|LHY                3          3          0        0        0        4
AT1G01070|AT1G01070         11          9          4        0        0        0
MSTRG.6|DCL1                36         18         22       24       42       18
MSTRG.6|MIR838A              0          0          1        0        0        0
MSTRG.7|AtPPa1              67         70         54       45       33       25

group <- c(rep("2D2L", 3), rep("2D", 3))
D <- DGEList(dat, group=group)
D <- calcNormFactors(D)
D <- estimateCommonDisp(D)
D <- estimateTagwiseDisp(D)

> de.2D.vs.2D2L <- exactTest(D, pair=c("2D", "2D2L"))
> topTags(de.2D.vs.2D2L)
Comparison of groups:  2D2L-2D 
                        logFC    logCPM       PValue          FDR
MSTRG.6096|LHB1B1   10.403846 10.606981 1.797278e-71 6.416821e-67
MSTRG.16054|PORA   -12.884845  9.322153 2.861336e-65 5.107913e-61
MSTRG.4846|AGT1     13.052784  9.491300 2.999409e-63 3.569597e-59
MSTRG.1971|AB165     8.280229 10.313082 7.898897e-62 7.050358e-58
MSTRG.16091|THI1     6.920644 10.675690 6.906838e-57 4.931897e-53
MSTRG.1364|ATLFNR2  12.134788  8.578639 6.279815e-56 3.294726e-52
MSTRG.8665|ICL      -6.486209 11.514574 6.459705e-56 3.294726e-52
MSTRG.11196|XTR7    -6.249156  9.324708 4.418952e-53 1.972123e-49
MSTRG.6393|LTP2     -5.451952 11.454657 5.350753e-53 2.122644e-49
MSTRG.9927|LHCA1     5.237290 11.382122 2.425320e-50 8.659121e-47

> tmp <- topTags(de.2D.vs.2D2L, n=nrow(de.2D.vs.2D2L))
> write.table(tmp$table, "de.2D.vs.2D2L.txt", sep="\t", quote=F)
```









## Links
hisat2

https://ccb.jhu.edu/software/hisat2/index.shtml

stringtie

http://www.ccb.jhu.edu/software/stringtie/

edgeR

http://bioconductor.org/packages/release/bioc/html/edgeR.html


## Notes

論文情報

Transcript-level expression analysis of RNA-seq experiments with HISAT, StringTie and Ballgown
https://www.nature.com/articles/nprot.2016.095