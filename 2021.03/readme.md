# ONNX Community Virtual Meetup · March 24, 2021

The meetup began at 5 p.m. Pacific on March 24 (8 a.m. in China on March 25).

[Q&A](#qa) · [YouTube playlist](https://www.youtube.com/playlist?list=PLNqLlwTfo3216JwYg7oVExSULuFxf8Dl8) · [Host instructions](host-instructions.md)

## Program

| Session | Speaker | Slides | Recording |
| --- | --- | --- | --- |
| Welcome and opening | Ti Zhou | [01 PDF](slides/01-opening.pdf) | [Opening on YouTube](https://www.youtube.com/watch?v=ta9sBtL-4LQ) · [Full meeting](#full-meeting-recording) |
| ONNX progress update | Sheng Zha and Joohoon Lee | [02 PDF](slides/02-progress-update.pdf) | [Sheng Zha](https://www.youtube.com/watch?v=OH38o3T4Ffo), [Joohoon Lee](https://www.youtube.com/watch?v=JoFRXc9pOCQ) |
| PopART support for ONNX on IPUs | Han Zhao | [03 PDF](slides/03-popart.pdf) | [Video](https://www.youtube.com/watch?v=8LMtU7Nxjhs) |
| Spring Project: multi-backend neural network quantization and deployment | Fengwei Yu | [04 PDF](slides/04-spring-project.pdf) | [Video](https://www.youtube.com/watch?v=HRPxyx_lVhc) |
| ONNX Runtime for mobile scenarios | Tom Wildenhain and Scott McKay | [05 PDF](slides/05-onnx-runtime-mobile.pdf) | [Video](https://www.youtube.com/watch?v=bgVyuaoWrxs) |
| ONNX on PaddlePaddle 2.0 | Wranky Wang | [06 PDF](slides/06-paddlepaddle.pdf) | [Video](https://www.youtube.com/watch?v=ciC4pCHdlRI) |
| ONNX on microcontrollers | Rohit Sharma | [07 PDF](slides/07-microcontrollers.pdf) | [Video](https://www.youtube.com/watch?v=cT87n24PGKQ) |
| Monitoring and explaining ONNX models in production | Krishna Gade | [08 PDF](slides/08-monitoring.pdf) | [Video](https://www.youtube.com/watch?v=9u4eH4s-R40) |
| ONNX client for Acumos | Philippe Dooze | [09 PDF](slides/09-acumos.pdf) | [Video](https://www.youtube.com/watch?v=8BEmINNOw6g) |
| Deploying ONNX models across cloud, edge and mobile with MindSpore | Leon Wang | [10 PDF](slides/10-mindspore.pdf) | [Video](https://www.youtube.com/watch?v=374hZaik6_k) |
| ONNX Runtime training | Peng Wang | [11 PDF](slides/11-onnx-runtime-training.pdf) | [Video](https://www.youtube.com/watch?v=-wHzQHJLB7w) |
| Quantization support for ONNX using Intel Neural Compressor | Haihao Shen and Saurabh Tangri | [12 PDF](slides/12-neural-compressor.pdf) | [Video](https://www.youtube.com/watch?v=bOyPzPRfffU) |
| Architecture and infrastructure SIG | Ashwini Khade and Jacky Chen | [13a PDF](slides/13a-architecture-infrastructure.pdf) · [13b Selective schema and pipelines (PDF)](slides/13b-selective-schema-pipelines.pdf) | [Part 1](https://www.youtube.com/watch?v=xos1s0ychMI), [Part 2](https://www.youtube.com/watch?v=rRIdWVe_5J8) |
| Operators SIG | Michał Karzyński and G. Ramalingam | [14 PDF](slides/14-operators.pdf) | [Video](https://www.youtube.com/watch?v=OS1hWTD9TJ8) |
| Converters SIG | Guenther Schmuelling, Kevin Chen and Chin Huang | [15 PDF](slides/15-converters.pdf) | [Video](https://www.youtube.com/watch?v=5SqHs2iLyQY) |
| Model Zoo and Tutorials SIG | Wenbing Li | [16 PDF](slides/16-model-zoo.pdf) | [Video](https://www.youtube.com/watch?v=HEvpM323fEg) |

## Full meeting recording

The four MP4 files cover the full meeting in order. Times are measured from the start of the recording.

| Start | Recording |
| --- | --- |
| 0:00:00 | [Part 1](recordings/full-meetup-part-01.mp4) |
| 0:45:00 | [Part 2](recordings/full-meetup-part-02.mp4) |
| 1:25:12 | [Part 3](recordings/full-meetup-part-03.mp4) |
| 2:05:24 | [Part 4](recordings/full-meetup-part-04.mp4) |

## Additional community submissions

These presentations were shared separately from the live program.

| Session | Speaker | Slides | Recording |
| --- | --- | --- | --- |
| Implementing ONNX import for GAP processors | Martin Croome | [PDF](slides/supplement-01-gap-processors.pdf) | [Video](https://www.youtube.com/watch?v=mekizqRCd-I) |
| Visualizing internal data in ONNX models | Mina Amiri | [PDF](slides/supplement-03-visualization.pdf) | [Video](https://www.youtube.com/watch?v=K4hjaVjiw3I) |

## Q&A

| Speaker | Question | Answer |
| --- | --- | --- |
| Welcome |  |  |
| Ti Zhou | How many models in the PaddlePaddle model zoo? How many in ONNX format? |  |
| Sheng Zha | Please remind where to find information on upcoming ONNX SC elections? |  |
| Joohoon Lee | What is the best way to get started learning about the ONNX roadmap, and getting involved? |  |
| Community Talks |  |  |
| Han Zhao (GraphCore-China) | Are an performance benchmarks available on ML Perf/ML Commons? |  |
| Fengwei Yu (SenseTime-China) |  |  |
| Tom Wildenhain (Microsoft-USA) and Scott McKay (Microsoft-Australia) | Are any ONNX models being run a lot on smartphones today that you know of? |  |
| Wranky Wang (Baidu-China) | Are there plans to put PaddlePaddle into open governance in LF AI & Data? |  |
| Rohit Sharma (AITechSystems-USA_CA) | How many of the models in ONNX model zoo have you compiled onto tinyml devices using DeepC? of the 36, have 2-3 been compiled? on what device? | Over 50 ONNX models have been compiled. We do not keep the record of the source of those ONNX models, so we can't comment on how many of them come from ONNX model zoo. Some of them are available in [cAInvas gallery](https://cainvas.ai-tech.systems/gallery/) . [deepSea](https://www.ai-tech.systems/deepsea/) supports most RISC and CISC devices. Cortex M4 based boards like Arduino Nano is one of the popular ones in the [gallery](https://cainvas.ai-tech.systems/gallery/) . |
| Krishna Gade (FiddlerAI-USA_CA) | Why is model versioning a big problem? Of the models in the ONNX model zoo, which are black box and which are explainable, from a Fiddler perspective? |  |
| Philippe Dooze (Orange-France) | Who are the biggest users of Acumos today? |  |
| Leon Wang (Huawei-China) | Are any unique models in the ONNX model zoo currently being developed with Mindspore? |  |
| Peng Wang (Microsoft China) | What are the challenges of building an training graph from existing ONNX models in the ONNX model zoo? |  |
| Speakers: Haihao Shen (Intel - China) and Saurabh Tangri (Intel) Contact: Rajeev Nalawadi (Intel-China) | Is LPOT open source? [https://github.com/intel/lpot](https://github.com/intel/lpot) Are there plans to move it to LF AI & Data? |  |
| SIG Talks |  |  |
| Ashwini Khade (Microsoft) and Jacky Chen (Microsoft) |  |  |
| Michał Karzyński (Intel) and G. Ramalingam (Microsoft) |  |  |
| Guenther Schmuelling (Microsoft), Kevin Chen (Nvidia) , Chin Huang (IBM) |  |  |
| Model Zoo/Tutorials SIG Update Co-Chair: Wenbing Li (Microsoft) | When do you think the number of models in the ONNX model zoo will be much greater than the number of ONNX operators? |  |
