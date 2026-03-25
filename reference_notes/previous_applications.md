# Previous Application Notes

## Google Vertex AI - Software Engineer, Foundation Models

I am writing to express my strong interest in the Software Engineer position within the foundation models team at Vertex AI. With a Master's degree in Quantitative Economics and extensive experience as a Machine Learning and MLOps Engineer, I have dedicated my career to building scalable, production-grade ML systems. My recent work—specifically winning and executing a project on the Gefion supercomputer—aligns directly with Google's mission to productize cutting-edge research through robust infrastructure.

At Go Autonomous, I have served as a Machine Learning Engineer and Chapter Lead, where I architected an encoder-based B2B document model utilizing an xlm-roberta textual backbone and a Swin2 visual backbone. This project required deep expertise in distributed computing and the Slurm platform to efficiently scale and debug training across over 100 GPUs. My technical background directly addresses the core requirements of this role:

Distributed Systems & Infrastructure: I have managed complex Kubernetes clusters, implementing IaC with Terraform and setting up services such as Triton Inference Server and KServe.

Large-Scale Data Processing: My work involves processing multi-modular data (textual and visual) for semantic entity recognition and relation extraction.

Operational Excellence: I transitioned our ML team from monolith to microservices, establishing CI/CD pipelines with GitHub Actions and implementing semantic versioning and automated distributed training workflows.

I am a curious, collaborative engineer who thrives on identifying impactful technical solutions to business problems. I would welcome the opportunity to discuss how my experience with large-scale ML infrastructure and distributed training can contribute to the Vertex AI team.

## Mistral

I am hugely interested in joining Mistral. To go to the forefront of development of intelligence at scale and to be the best European sovereign answer to the competition on LLM development would be immense for me. I highly appreciate the novel introductions of fx. being the first to deliver MoE at scale, but also the immense pressure to stay up-to-date on developments by other forefront AI labs and scaling the delivery of these solutions.

At my current role at Go Autonomous, I have been instrumental in building and scaling our ML infrastructure and models from the ground up. My most relevant achievements include:

Advanced Computer Vision & Multi-Modal Models: I co-designed and trained a complex, multi-modal b2b document model. This involved fusing a Swin2-based visual backbone with a custom multilingual text model (built on RoPE, GQA, and Flash-Attention 2), demonstrating my capability in the CV space.

High-Performance Distributed Computing: This project was executed on the Gefion supercomputer, requiring me to orchestrate distributed training and debugging across over 100 GPUs on multiple nodes using Slurm. I am comfortable managing compute at a massive scale.

End-to-End MLOps & Infrastructure: As Chapter Lead, I managed our entire production and development infrastructure. This includes hands-on expertise in Kubernetes (IaC with Terraform), managing nodepools, setting up CI/CD pipelines (GitHub Actions), and deploying quantized models using ONNX and TensorRT.

## Technical Notes (reusable across applications)

### Gefion / Foundation Model
As part of the Gefion project, we worked on a mixture of pdfs, images and text. We used the FineWeb 2 dataset as the primary textual resource, while in itself (somewhat) finely curated, requires knowledge of distribution of text lengths, languages and packing, truncating and distributed processing at scale. From pre-training a multilingual multimodal embedding model for text, vision and layout to prediction to token prediction and relation extraction (of fx. keys and values defined in the token prediction) and then classification of those relations. Separately same backbone used for object detection of visual elements from pdfs collected in a very versatile processing pipeline.

### Document Processing Pipeline
At Go Autonomous I have been the main person behind the machine learning processing infrastructure (kubernetes, triton inference server, etc.) and developing many of our models for different processing pipelines. This processing is a core part of Go Autonomous, which automates order-to-cash flows through unstructured data going through the email inbox (mainly). We have been doing email extraction for many years, where I have been leading the architecture of the compute and many of the model developments in the pipeline. Among this is extraction from documents which involves entity extraction into IOB tags with about 30 categories. These entities would then be linked (relation extraction) into groups, which could be classified into flexible customizable extractions for the platform. These would both come in tables and outside of tables. The base model for this was first Microsoft's layout series of models combining textual information with layout information that besides textual index position embeddings include embeddings for xy distances. The extractions from these documents could be adjusted or automatically advising order and quotes going to the ERP system resulting in goods being sold and delivered.

### Model Deployment
At Go Autonomous, we normally deploy our models with tensorrt in triton inference server. The quantization and compilation path for this is usually model -> quantization -> onnx -> tensorrt. For deformable detr on our own pre-trained model, I had the issue that the window patching meant that I couldn't convert it to onnx without performance degradation, since some of the patching became data dependent. In this case, we opted with trying to see if there was kernels we could use for this out-of-the-box, but there weren't, so in the end we compiled to torchscript instead.

### Intent Prediction Upgrade
For our intent prediction of emails, I recently made an upgrade to the learning capacity our customers feel. We don't retrain this model a lot, as many of our customers require a lot of stability in how the model predicts, but they also want to see the model learning. I kept our very fast intent prediction, but I also outputted the pooled last hidden state. Every time a customer has confirmed or changed an intent a CDC flow runs to re-predict the email and ingest the pooled last hidden state to a vector database with the confirmed intent and other relevant information, so that we at inference time can find similar emails that are confirmed, and with this information can feed this information and another customer-specific intent structure so that we can make the predictions more flexible and provide faster feedback for the users.

### Agent Building
I have built agents for internal use-cases with tools in pydantic ai and some earlier cases with langchain (though less pleasantly). The internal agent was using tools to get logs, database structure and internal relevant documents and analyze them for usage through Cursor or Slack to aid in debugging and development.

### Alipes Capital Notes
Quantitative Researcher and Quantitative Trading in both Energy and other are of interest. Finance domain fits well given econometrics background.
