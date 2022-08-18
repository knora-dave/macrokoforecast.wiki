<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 6.4.7.2 (Linux)"/>
	<style type="text/css">
		@page { size: 21cm 29.7cm; margin: 2cm }
		th p { font-weight: bold; text-align: center; background: transparent }
		td p { background: transparent }
		p { margin-bottom: 0.25cm; line-height: 115%; background: transparent }
		code.western { font-family: "Liberation Mono", monospace }
		code.cjk { font-family: "Noto Sans Mono CJK SC", monospace }
		code.ctl { font-family: "Liberation Mono", monospace }
		a:link { color: #000080; so-language: zxx; text-decoration: underline }
		a:visited { color: #800000; so-language: zxx; text-decoration: underline }
	</style>
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr"><p style="margin-bottom: 0cm; line-height: 100%">
<b>Models</b></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/nreimers/MiniLM-L6-H384-uncased">https://huggingface.co/nreimers/MiniLM-L6-H384-uncased</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">all-MiniLM-L6-v2</p>
<p style="margin-bottom: 0cm; line-height: 100%">- Part of the
project:
<a href="https://discuss.huggingface.co/t/train-the-best-sentence-embedding-model-ever-with-1b-training-pairs/7354">https://discuss.huggingface.co/t/train-the-best-sentence-embedding-model-ever-with-1b-training-pairs/7354</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">- train script:
<a href="https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/blob/main/train_script.py">https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/blob/main/train_script.py</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">By default, input
text longer than 256 word pieces is truncated.</p>
<p style="margin-bottom: 0cm; line-height: 100%">- Training env: We
benefited from efficient hardware infrastructure to run the project:
7 TPUs v3-8</p>
<p style="margin-bottom: 0cm; line-height: 100%">We trained ou model
on a TPU v3-8. We train the model during 100k steps using a batch
size of 1024 (128 per TPU core).</p>
<p style="margin-bottom: 0cm; line-height: 100%">We use a learning
rate warm up of 500. The sequence length was limited to 128 tokens.
We used the AdamW optimizer with a 2e-5 learning rate. The full
training script is accessible in this current repository:
<code class="western">train_script.py</code>.</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>
<br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">How to run Pytorch
on TPUs</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.kaggle.com/docs/tpu">https://www.kaggle.com/docs/tpu</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.kaggle.com/code/tanlikesmath/the-ultimate-pytorch-tpu-tutorial-jigsaw-xlm-r/notebook">https://www.kaggle.com/code/tanlikesmath/the-ultimate-pytorch-tpu-tutorial-jigsaw-xlm-r/notebook</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.kaggle.com/abhishek/i-like-clean-tpu-training-kernels-i-can-not-lie">https://www.kaggle.com/abhishek/i-like-clean-tpu-training-kernels-i-can-not-lie</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.kaggle.com/code/abhishek/super-duper-fast-pytorch-tpu-kernel/notebook">https://www.kaggle.com/code/abhishek/super-duper-fast-pytorch-tpu-kernel/notebook</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.kaggle.com/code/philippsinger/xlm-roberta-large-pytorch-pytorch-tpu/notebook?scriptVersionId=38462589">https://www.kaggle.com/code/philippsinger/xlm-roberta-large-pytorch-pytorch-tpu/notebook?scriptVersionId=38462589</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><b>MultipleNegativesRankingLoss</b></p>
<p style="margin-bottom: 0cm; line-height: 100%">MultipleNegativesRankingLoss
is currently the best method to train sentence embeddings. 
</p>
<p style="margin-bottom: 0cm; line-height: 100%">As training data, we
need text-pairs (textA, textB) where we want textA and textB close in
vector space. This can be anything like (question, answer), (text,
summary), (paper, related_paper), (input, response)</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.sbert.net/docs/package_reference/losses.html#multiplenegativesrankingloss">https://www.sbert.net/docs/package_reference/losses.html#multiplenegativesrankingloss</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">SBERT datasets</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.sbert.net/examples/training/paraphrases/README.html#datasets">https://www.sbert.net/examples/training/paraphrases/README.html#datasets</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://archive.org/download/stackexchange">https://archive.org/download/stackexchange</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/UKPLab/sentence-transformers/blob/master/examples/training/paraphrases/training.py">https://github.com/UKPLab/sentence-transformers/blob/master/examples/training/paraphrases/training.py</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">The initial training
will focus on English. After the event, <b>Multi-Langual Knowledge
Distillation</b><span style="font-weight: normal">
(<a href="https://arxiv.org/abs/2004.09813">https://arxiv.org/abs/2004.09813</a>)
will be used to transfer the model to 50+ languages. </span>
</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">Training
Script:</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">We
need a token embeddings from the model + mean pooling + cosine
similarity + CrossEntropyLoss</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">More
data:</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">-
Data crawling &amp; preparation</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">-
Creating a suitable JAX train script for InfoNCE script</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">-
Create code for data loading so that we can train on 1B train pairs.</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><span style="font-weight: normal">Flax/Jax
Projects</span></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://discuss.huggingface.co/c/flax-jax-projects/22"><span style="font-weight: normal">https://discuss.huggingface.co/c/flax-jax-projects/22</span></a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">Google Cloud TPU v3</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://allcalc.org/25708">https://allcalc.org/25708</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">Edge TPU</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>


  | Edge 			(Devices/nodes, 			Gateways, Servers) | Google 			Cloud
-- | -- | --
ML inference | ML training and inference
Cloud IoT Edge, Linux OS | Cloud 			ML Engine, Kubernetes Engine, Compute Engine, Cloud IoT Core
TensorFlow Lite, NN API | TensorFlow, 			scikit-learn, 			XGBoost, 			Keras
Edge TPU, GPU, CPU | Cloud TPU, GPU, and CPU


<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://tech.scatterlab.co.kr/tpu-with-tf2-and-gcp/">https://tech.scatterlab.co.kr/tpu-with-tf2-and-gcp/</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">Edge TPU <font face="Noto Serif CJK SC"><font size="2" style="font-size: 10pt"><span lang="zh-CN">구매</span></font></font></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://coral.ai/products/">https://coral.ai/products/</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">multi news</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/datasets/multi_news">https://huggingface.co/datasets/multi_news</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">FED <font face="Noto Serif CJK SC"><font size="2" style="font-size: 10pt"><span lang="zh-CN">금리
인상</span></font></font></p>
<p style="margin-bottom: 0cm; line-height: 100%">Financial analysis</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/pouyaardehkhani/FinancialAnalysis">https://github.com/pouyaardehkhani/FinancialAnalysis</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/isaac2math/time_series_intro">https://github.com/isaac2math/time_series_intro</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">Run RoBERTa</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://towardsdatascience.com/news-category-classification-fine-tuning-roberta-on-tpus-with-tensorflow-f057c37b093">https://towardsdatascience.com/news-category-classification-fine-tuning-roberta-on-tpus-with-tensorflow-f057c37b093</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://blog.tensorflow.org/2019/03/build-ai-that-works-offline-with-coral.html">https://blog.tensorflow.org/2019/03/build-ai-that-works-offline-with-coral.html</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">Coral SOM</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://coral.ai/products/som/">https://coral.ai/products/som/</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://coral.ai/models/">https://coral.ai/models/</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://news.ycombinator.com/item?id=22195516">https://news.ycombinator.com/item?id=22195516</a></p>
<p style="margin-bottom: 0cm; line-height: 100%">Fine-tuning GPT-2
1.5B using TPUs</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://colab.research.google.com/drive/1BXry0kcm869-RVHHiY6NZmY9uBzbkf1Q">https://colab.research.google.com/drive/1BXry0kcm869-RVHHiY6NZmY9uBzbkf1Q</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://colab.research.google.com/drive/1ohuxvB7nuvcjpLLIF1L3WR7SSzFENwQY">https://colab.research.google.com/drive/1ohuxvB7nuvcjpLLIF1L3WR7SSzFENwQY</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://codelabs.developers.google.com/codelabs/keras-flowers-tpu/#0">https://codelabs.developers.google.com/codelabs/keras-flowers-tpu/#0</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.youtube.com/watch?v=1pdwRQ1DQfY">https://www.youtube.com/watch?v=1pdwRQ1DQfY</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://news.ycombinator.com/item?id=22195516"><b>https://news.ycombinator.com/item?id=22195516</b></a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">The TPU software
does data parallelism transparently, and it’s somewhat easier to do
model parallelism because the memory link is solid and requires no
special setup / drivers. You’ll still get an OOM from XLA if you
have a tensor that won’t fit in the 16GB of a single core.</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">TPU pods are easier
to use than clusters of infiniband-linked volta boxes. For TPUs you
just give GCE money and make some small changes to your use of the
TPU API. For the volta cluster you’d probably need to bring your
own orchestration (e.g. Horovod). So a TPU pod is easier for one
person to use and admin currently. 
</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">TPU <font face="Noto Serif CJK SC"><font size="2" style="font-size: 10pt"><span lang="zh-CN">학습</span></font></font></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/monologg/KoELECTRA/blob/master/docs/tpu_training.md">https://github.com/monologg/KoELECTRA/blob/master/docs/tpu_training.md</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">DeepSpeed for BERT</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/microsoft/DeepSpeed">https://github.com/microsoft/DeepSpeed</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/docs/transformers/main/main_classes/deepspeed">https://huggingface.co/docs/transformers/main/main_classes/deepspeed</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/microsoft/DeepSpeedExamples">https://github.com/microsoft/DeepSpeedExamples</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">Datasets</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://arxiv.org/abs/2102.07033">https://arxiv.org/abs/2102.07033</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://arxiv.org/pdf/1904.06472.pdf">https://arxiv.org/pdf/1904.06472.pdf</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">Lectures</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/dl4nlp-tuda/deep-learning-for-nlp-lectures">https://github.com/dl4nlp-tuda/deep-learning-for-nlp-lectures</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://intellabs.github.io/nlp-architect/transformers_distillation.html">https://intellabs.github.io/nlp-architect/transformers_distillation.html</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">bert distillation</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/huggingface/transformers/tree/main/examples/research_projects/distillation">https://github.com/huggingface/transformers/tree/main/examples/research_projects/distillation</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">BERT/ALBERT</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://arxiv.org/pdf/2101.10642.pdf">https://arxiv.org/pdf/2101.10642.pdf</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">Korean BERT
(huggingface)</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/Huffon/sentence-klue-roberta-base">https://huggingface.co/Huffon/sentence-klue-roberta-base</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/models?language=ko">https://huggingface.co/models?language=ko</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/ainize/kobart-news">https://huggingface.co/ainize/kobart-news</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://ainize.ai/teachable-nlp">https://ainize.ai/teachable-nlp</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/spacy/ko_core_news_lg">https://huggingface.co/spacy/ko_core_news_lg</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://spacy.io/models/ko#ko_core_news_sm">https://spacy.io/models/ko#ko_core_news_sm</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/spacy/ko_core_news_sm">https://huggingface.co/spacy/ko_core_news_sm</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/spacy/ko_core_news_md">https://huggingface.co/spacy/ko_core_news_md</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/datasets/sentence-transformers/embedding-training-data">https://huggingface.co/datasets/sentence-transformers/embedding-training-data</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/sentence-transformers">https://huggingface.co/sentence-transformers</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/models?library=sentence-transformers&amp;sort=downloads">https://huggingface.co/models?library=sentence-transformers&amp;sort=downloads</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/UKPLab/sentence-transformers/blob/master/sentence_transformers/SentenceTransformer.py#L417">https://github.com/UKPLab/sentence-transformers/blob/master/sentence_transformers/SentenceTransformer.py#L417</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/kaldi-asr/kaldi/blob/master/src/decoder/lattice-simple-decoder.cc">https://github.com/kaldi-asr/kaldi/blob/master/src/decoder/lattice-simple-decoder.cc</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://kaldi-asr.org/doc/nnet-nnet_8cc.html">https://kaldi-asr.org/doc/nnet-nnet_8cc.html</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://github.com/kaldi-asr/kaldi/blob/master/src/online2bin/online2-wav-nnet3-wake-word-decoder-faster.cc">https://github.com/kaldi-asr/kaldi/blob/master/src/online2bin/online2-wav-nnet3-wake-word-decoder-faster.cc</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/distilbert-base-uncased">https://huggingface.co/distilbert-base-uncased</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">sbert</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.sbert.net/docs/training/overview.html">https://www.sbert.net/docs/training/overview.html</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://www.deepspeed.ai/tutorials/bert-pretraining/">https://www.deepspeed.ai/tutorials/bert-pretraining/</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0cm; line-height: 100%">train gpu one</p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://huggingface.co/docs/transformers/perf_train_gpu_one">https://huggingface.co/docs/transformers/perf_train_gpu_one</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><a href="https://medium.com/nvidia-ai/how-to-scale-the-bert-training-with-nvidia-gpus-c1575e8eaf71">https://medium.com/nvidia-ai/how-to-scale-the-bert-training-with-nvidia-gpus-c1575e8eaf71</a></p>
<p style="margin-bottom: 0cm; line-height: 100%"><br/>

</p>
</body>
</html> 