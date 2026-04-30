# Amazon SageMaker - Complete Study Guide

---

## What is SageMaker?

SageMaker is AWS's **fully managed machine learning platform** that provides tools for every stage of the ML life cycle:
- **Data preparation**
- **Feature stores**
- **Training**
- **Hyperparameter tuning**
- **Model deployment**
- **Monitoring**

---

## SageMaker Core Components

### 1. **Notebooks**
- JupyterLab/Lab environments with GPU acceleration
- For developing and testing models
- Pre-installed ML libraries

### 2. **Processing Jobs**
- Scale data preprocessing with distributed jobs
- Use Glue SDK for Python
- Process TBs of data quickly

### 3. **Training Jobs**
- Train models at scale
- Distribute across multiple instances
- Supports popular frameworks

### 4. **Endpoints**
- Real-time model serving
- Auto-scaling
- Low-latency inference

### 5. **Batch Transform**
- Offline predictions
- Run on S3 data
- Scheduled workflows

### 6. **Pipelines**
- Automated ML workflows
- Version-controlled steps
- CI/CD for ML

### 7. **Feature Store**
- Feature management
- Online/batch feature stores
- Consistent features across training/inference

---

## Common SageMaker Scenarios

### Pattern 1: End-to-End Training
```
1. Upload data to S3
2. Create Notebook for exploration
3. Run Processing jobs for data prep
4. Train model on training job
5. Deploy to Endpoints
6. Monitor with Model Monitor
```

### Pattern 2: Model Evaluation
```python
# Step 1: Upload model artifacts
s3_model_path = "s3://bucket/model.tar.gz"

# Step 2: Create endpoint configuration
sagemaker.EndpointConfig(
    EndpointName="MyEndpoint",
    RuntimeHostname="endpoint",
    Runtime=EndpointConfigRuntimeType.SagemakerEndpoint,
    ProductionVariants=[
        {
            "VariantName": "AllTraffic",
            "ModelName": "MyModel",
            "InitialVariantWeight": 1.0,
            "InstanceType": "ml.m5.xlarge",
            "InitialInstanceCount": 1
        }
    ]
)

# Step 3: Deploy endpoint
```

### Pattern 3: Hyperparameter Tuning
```yaml
Hyperparameter Tuning:
  - Training: Train model
  - Tuning: Try hyperparam combinations
  - Selection: Pick best model
  - Deployment: Deploy best model
```

---

## SageMaker Studio

### Features

- **Unified interface**: All SageMaker components
- **Integration**: Connect notebooks, training jobs, Pipelines
- **Collaboration**: Version control with Git
- **Security**: IAM roles, VPC settings
- **Cost monitoring**: Visualize spending

### Workflow

```
Login → Create Project Space
  ↓
Open Notebook → Develop model
  ↓
Run Training Job
  ↓
Review Results → Deploy
  ↓
Monitor with Studio
```

---

## Instance Types

### General Purpose

| Type | vCPUs | Memory | Best For |
|------|-------|--------|-----------|
| ml.m5.xlarge | 4 | 16GB | General training |
| ml.m5.2xlarge | 8 | 32GB | Larger models |

### GPU Instances

| Type | GPU | Best For |
|------|-----|-----------|
| ml.g4dn.xlarge | 1x T4 | Standard training |
| ml.g5.xlarge | 1x A10G | Better GPU |
| ml.p3.8xlarge | 8x V100 | Large models |
| ml.c5n.18xlarge | None (network) | Network-bound |

### Cost Optimization

**Spot Instances:**
- Save up to 90% for training
- Use for fault-tolerant workloads
- Good for batch jobs

**On-Demand:**
- Pay per hour
- Best for predictable/low-volume
- Good for real-time serving

**Reserved:**
- Commit for 1/3 years
- Best for long-running endpoints

---

## Advanced Features

### SageMaker Autopilot
**Automated ML**:
- Upload data
- Auto-generate models
- Deploy best performing
- No ML knowledge required

### SageMaker Neo
**Model Optimization**:
- Binary model optimization
- Deploy to edge devices
- Compile for different backends

### SageMaker Clarify
**Model Interpretability**:
- Feature importance
- Bias detection
- Explain model predictions

### SageMaker Model Monitor
**Quality Monitoring**:
- Data drift detection
- Concept drift alerts
- Error rate monitoring

### SageMaker Ground Truth
**Data Labeling**:
- Create labeling jobs
- Human labels
- Ground truth datasets

---

## Deployment Strategies

### Real-time Inference (Endpoints)
- **Pros**: Low latency, per-request billing
- **Cons**: More expensive, managed
- **Best for**: Customer interactions

### Batch Transform
- **Pros**: Lower cost, S3 input/output
- **Cons**: Higher latency, scheduled
- **Best for**: Churn analysis, bulk predictions

### Async Inference
- **Pros**: Queued requests, scaling
- **Cons**: Higher latency
- **Best for**: Large request volumes

---

## Security Considerations

### IAM Best Practices

- **Least privilege**: Specific roles for data/model access
- **VPC Configuration**: Isolate workloads
- **Encryption**: KMSCM for sensitive data
- **Audit Logging**: Track API calls

### Network Configuration

```yaml
VPC Setup:
  - Public subnet: Internet access (no)
  - Private subnet: SageMaker resources
  - NAT Gateway: Allow outbound for S3
  - SG Rules: Restrict to port 80/443 only
```

---

## Cost Management

### Monitoring
- **Cost Explorer**: Track SageMaker spend
- **Budgets**: Set alerts for overspending
- **Trusted Advisor**: Check recommendations

### Optimization

1. **Right-size instances**
2. **Use spot for training**
3. **Auto-stop idle endpoints**
4. **Batch inference** vs real-time
5. **Model compression**: Reduce size

---

## Common Exam Questions

**Q: What is a key benefit of SageMaker Processing?**
A: Scale data preparation at low cost

**Q: When would you use Batch Transform?**
A: For offline predictions on large datasets

**Q: What is the purpose of Feature Store?**
A: Manage features consistently for training/inference

**Q: Which component provides automated ML?**
A: SageMaker Autopilot

**Q: What does Model Monitor detect?**
A: Data drift and concept drift in deployed models

---

*Study this guide alongside practice questions to master SageMaker concepts for the exam.*
