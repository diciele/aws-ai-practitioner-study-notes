# AI and Machine Learning Fundamentals

Study date: **December 25, 2026**  
Exam: AWS Certified AI Practitioner (AIF-C01)

## AI, ML, Deep Learning and Generative AI

- **Artificial intelligence (AI):** the broad field of creating systems that perform tasks normally associated with human intelligence.
- **Machine learning (ML):** a subset of AI in which models learn patterns from data instead of relying only on explicitly programmed rules.
- **Deep learning (DL):** a subset of ML that uses neural networks with multiple layers to learn complex patterns. A neural network typically has input, hidden and output layers.
- **Generative AI (GenAI):** AI that creates new content, such as text, images, audio or code. Many modern GenAI systems are built using deep learning and foundation models. A pretrained model can often be used with prompting, without retraining.

Amazon Rekognition is an example of an AWS service that uses machine learning to analyze images and videos.

## Machine Learning Workflow

```text
Collect data -> Prepare data -> Select an algorithm
             -> Train a model -> Evaluate -> Improve
             -> Use the model for inference
```

Data quality matters. Bad, biased or incomplete training data can lead to unreliable predictions: **garbage in, garbage out**.

## Types of Data

| Type | Meaning | Example |
| --- | --- | --- |
| Labeled | Each example has a known target or label. | Images labeled with animal species |
| Unlabeled | No target label is provided. | A collection of images without categories |
| Structured | Data organized in a defined schema. | Tables, CSV files, customer records |
| Unstructured | Data without a fixed tabular structure. | Text, images, audio and video |
| Time series | Measurements ordered by time. | Sensor readings or weather observations |

A table normally represents observations as rows and features as columns. Relational databases are useful for structured records, while Amazon S3 and data lakes are often used for storing large collections of unstructured data. SQL is commonly used for structured queries; embeddings can support semantic search over unstructured content.

## Learning Approaches

| Approach | How it learns | Example |
| --- | --- | --- |
| Supervised learning | Learns from labeled examples to predict a target. | Classifying animal species from labeled images |
| Unsupervised learning | Finds patterns or groups in unlabeled data. | Clustering similar images |
| Reinforcement learning | Learns a strategy by taking actions and receiving rewards or penalties. | An agent learning to play a game |

Reinforcement learning is not simply training on partially labeled data. Human preferences can be used as feedback in reinforcement learning from human feedback (RLHF), but human review is not required in every reinforcement learning system.

### AWS: Data Labeling

- **Amazon SageMaker Ground Truth:** helps organize and manage labeling workflows to create training datasets. AWS currently states it is no longer available to new customers; existing customers may continue using it.
- **Amazon Mechanical Turk:** historically supplied a human workforce for tasks such as data labeling. AWS announced its permanent closure for September 30, 2026. Older learning materials may still mention it.

## Training vs. Inference

Training is the process of learning patterns from data. Inference is the use of a trained model to make predictions or perform tasks on new inputs.

| Inference type | Main consideration | Example |
| --- | --- | --- |
| Batch inference | Processing many inputs together when immediate responses are not required. | Analyzing a collection of images overnight |
| Real-time inference | Providing a prediction with low latency when a request arrives. | A live fraud-detection or image-classification application |

Batch inference is not necessarily more accurate than real-time inference. The distinction is mainly about latency, throughput and how the workload is processed.
# Data Types and Machine Learning Concepts

## Data Types and AWS Storage

| Data Type | AWS Services |
|---|---|
| Structured data | Amazon RDS, Amazon Redshift, Amazon S3 |
| Semi-structured data | Amazon DynamoDB, Amazon DocumentDB, Amazon S3 |
| Unstructured data | Amazon S3 |
| Time-series data | Amazon RDS, Amazon S3 |

- Structured data: organized into rows and columns.
- Semi-structured data: JSON and XML files.
- Unstructured data: images, videos, audio and text documents.
- Time-series data: observations recorded over time.

Amazon S3 provides scalable object storage and is commonly
used to store datasets and model artifacts.

## Inference

Inference is the process of using a trained model to make
predictions on new data.

- Real-time inference: provides predictions with low latency.
- Batch inference: processes a large amount of data without
  requiring an immediate response.

Model artifacts contain files and learned parameters
produced during model training.

## Machine Learning Concepts

- Overfitting: the model performs well on training data
  but poorly on unseen data.
- Underfitting: the model is too simple to learn important
  patterns in the data.
- Bias: systematic assumptions or tendencies that can lead
  to inaccurate or unfair predictions.

## Reinforcement Learning

An agent learns by interacting with an environment and
receiving rewards or penalties.

Example: AWS DeepRacer.

## Traditional Machine Learning vs Deep Learning

| Traditional ML | Deep Learning |
|---|---|
| Often uses structured data | Works well with complex and unstructured data |
| Often requires manual feature engineering | Can automatically learn features |
| Generally requires fewer computational resources | Generally requires more computational resources |

## Neural Networks

Neural networks are inspired by the human brain.

They consist of:
- Input layer
- Hidden layers
- Output layer

During training, weights are adjusted to reduce prediction
errors.

## Computer Vision

Computer vision enables machines to analyze and understand
visual information.

Deep learning models can automatically learn relevant
features from images.

Examples:
- Image classification
- Object detection
- Facial recognition

## Key Takeaways

- AI is the umbrella term; ML and DL describe more specific approaches.
- The choice of learning approach depends on the available data and the problem.
- Training and inference are different stages of the ML lifecycle.
- Batch and real-time inference should be selected based on workload requirements.

## Learning Resources

- [AWS Skill Builder](https://skillbuilder.aws/)
- [Balaio de Gatos – Interactive AI lessons](https://brianmonteiro54.github.io/Balaio-de-Gatos/)
- [AWS AIF-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01.html)
- [SageMaker AI inference options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html)
- [SageMaker Ground Truth workforce information](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-security-workforce-authentication.html)
- [Amazon Mechanical Turk documentation](https://docs.aws.amazon.com/mturk/)
