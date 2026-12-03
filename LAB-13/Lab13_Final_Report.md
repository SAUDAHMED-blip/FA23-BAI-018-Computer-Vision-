# LAB 13: Vision Transformer (ViT) vs. CNN

## Inductive Bias, Patch Shuffling and Self-Attention Dynamics

**Course:** Computer Vision Laboratory

**Registration Number:** FA23-BAI-018

**Personal Digits:** d1 = 1, d2 = 8

**Random Seed:** 18

**Framework:** PyTorch

**Execution Environment:** Google Colab

**Device:** cuda

---

## 1. Objective

To implement, train, compare and critically analyze a
Convolutional Neural Network (CNN) and a Vision Transformer
(ViT) for image classification.

The experiment evaluates both models on original and
patch-shuffled images to investigate their sensitivity
to disrupted spatial structure.

## 2. Dataset Information

- Dataset: CIFAR-10
- Source: Kaggle
- Training images: 2000
- Testing images: 500
- Shuffled testing images: 500
- Image size: 32 x 32 pixels
- Color channels: 3 (RGB)
- Number of classes: 4
- Training epochs: 10
- Batch size: 64
- Optimizer: AdamW
- Learning rate: 0.001
- Loss function: CrossEntropyLoss

Dataset URL:

https://www.kaggle.com/datasets/swaroopkml/cifar10-pngs-in-folders

### Class Distribution

| Class      |   Training Images |   Testing Images |
|:-----------|------------------:|-----------------:|
| airplane   |               500 |              125 |
| automobile |               500 |              125 |
| bird       |               500 |              125 |
| cat        |               500 |              125 |

---

## 3. Model A: Convolutional Neural Network

The CNN consists of three convolutional layers,
ReLU activation functions, max-pooling layers,
and a linear classification head.

### CNN Architecture

```text
Input Image (3 x 32 x 32)
          |
          v
Convolution (3 -> 16)
          |
         ReLU
          |
Max Pooling (16 x 16)
          |
Convolution (16 -> 32)
          |
         ReLU
          |
Max Pooling (8 x 8)
          |
Convolution (32 -> 64)
          |
         ReLU
          |
Max Pooling (4 x 4)
          |
Flatten (1024 Features)
          |
Linear Classification Layer
          |
Output: 4 Classes
```

### Actual PyTorch Architecture

```text
CNN(
  (features): Sequential(
    (0): Conv2d(3, 16, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (1): ReLU()
    (2): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (3): Conv2d(16, 32, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (4): ReLU()
    (5): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (6): Conv2d(32, 64, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (7): ReLU()
    (8): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
  )
  (head): Linear(in_features=1024, out_features=4, bias=True)
)
```


## 4. Model B: Mini Vision Transformer

- Input resolution: 32 x 32
- Patch size: 4 x 4
- Total patches: 64
- Embedding dimension: 32
- Transformer encoder blocks: 2
- Attention heads: 2
- Classification token: 1
- Total tokens including CLS: 65

### Mini-ViT Architecture

```text
Input Image (3 x 32 x 32)
          |
          v
Patch Extraction (4 x 4)
          |
64 Non-overlapping Patches
          |
Linear Patch Embedding (D = 32)
          |
Add CLS Token
          |
Add Positional Embeddings
          |
Transformer Encoder Block 1
    Multi-Head Self-Attention
    Feed Forward Network
          |
Transformer Encoder Block 2
    Multi-Head Self-Attention
    Feed Forward Network
          |
CLS Token Representation
          |
Classification Head
          |
Output: 4 Classes
```

### Actual PyTorch Architecture

```text
MiniViT(
  (patch): Conv2d(3, 32, kernel_size=(4, 4), stride=(4, 4))
  (blocks): Sequential(
    (0): TransformerEncoderLayer(
      (self_attn): MultiheadAttention(
        (out_proj): NonDynamicallyQuantizableLinear(in_features=32, out_features=32, bias=True)
      )
      (linear1): Linear(in_features=32, out_features=64, bias=True)
      (dropout): Dropout(p=0.1, inplace=False)
      (linear2): Linear(in_features=64, out_features=32, bias=True)
      (norm1): LayerNorm((32,), eps=1e-05, elementwise_affine=True, bias=True)
      (norm2): LayerNorm((32,), eps=1e-05, elementwise_affine=True, bias=True)
      (dropout1): Dropout(p=0.1, inplace=False)
      (dropout2): Dropout(p=0.1, inplace=False)
    )
    (1): TransformerEncoderLayer(
      (self_attn): MultiheadAttention(
        (out_proj): NonDynamicallyQuantizableLinear(in_features=32, out_features=32, bias=True)
      )
      (linear1): Linear(in_features=32, out_features=64, bias=True)
      (dropout): Dropout(p=0.1, inplace=False)
      (linear2): Linear(in_features=64, out_features=32, bias=True)
      (norm1): LayerNorm((32,), eps=1e-05, elementwise_affine=True, bias=True)
      (norm2): LayerNorm((32,), eps=1e-05, elementwise_affine=True, bias=True)
      (dropout1): Dropout(p=0.1, inplace=False)
      (dropout2): Dropout(p=0.1, inplace=False)
    )
  )
  (head): Sequential(
    (0): LayerNorm((32,), eps=1e-05, elementwise_affine=True, bias=True)
    (1): Linear(in_features=32, out_features=4, bias=True)
  )
)
```


---

## 5. Controlled Patch-Shuffling Experiment

Each test image is divided into a 4 x 4 spatial grid,
producing 16 blocks of size 8 x 8 pixels.

The positions of these blocks are randomly permuted
without changing their internal pixel values.

Both models are trained on original images and evaluated
on the same original and shuffled test sets.

### Patch-shuffling diagram (illustrative)

Each number represents one intact 8 x 8 pixel block.

```text
Original grid       Example shuffled grid
01 02 03 04         10 04 13 02
05 06 07 08         15 08 01 11
09 10 11 12         06 16 09 03
13 14 15 16         12 05 14 07
```

---

## 6. Experimental Results

### CNN vs Mini-ViT Comparison

|                                   |        CNN |   Mini-ViT |
|:----------------------------------|-----------:|-----------:|
| Trainable parameters              | 27684      | 20964      |
| Training time (seconds)           |     4.9063 |     2.8342 |
| Original accuracy (%)             |    73.6    |    66.4    |
| Shuffled accuracy (%)             |    48.2    |    62.6    |
| Accuracy drop (percentage points) |    25.4    |     3.8    |

### Complete Training History

| model    |   epoch |   loss |   train_accuracy |
|:---------|--------:|-------:|-----------------:|
| CNN      |       1 | 1.2892 |            38.15 |
| CNN      |       2 | 1.0725 |            56.8  |
| CNN      |       3 | 0.9174 |            62.1  |
| CNN      |       4 | 0.8318 |            66.05 |
| CNN      |       5 | 0.777  |            68.3  |
| CNN      |       6 | 0.7498 |            69.7  |
| CNN      |       7 | 0.7001 |            71.35 |
| CNN      |       8 | 0.6692 |            72.6  |
| CNN      |       9 | 0.6311 |            75.25 |
| CNN      |      10 | 0.6185 |            75.7  |
| Mini-ViT |       1 | 1.2642 |            43.35 |
| Mini-ViT |       2 | 1.1892 |            48.4  |
| Mini-ViT |       3 | 1.1516 |            50.1  |
| Mini-ViT |       4 | 1.14   |            51.35 |
| Mini-ViT |       5 | 1.1141 |            53.4  |
| Mini-ViT |       6 | 1.085  |            53.95 |
| Mini-ViT |       7 | 1.0411 |            56.45 |
| Mini-ViT |       8 | 1.0031 |            59.95 |
| Mini-ViT |       9 | 0.9293 |            63.3  |
| Mini-ViT |      10 | 0.89   |            64.3  |

## 7. Graphical Analysis

### 7.1 Training Loss

```text
Epoch  CNN                         Mini-ViT
 1     ##################   1.2892   ##################   1.2642
 2     ###############      1.0725   #################    1.1892
 3     #############        0.9174   ################     1.1516
 4     ############         0.8318   ################     1.1400
 5     ###########          0.7770   ################     1.1141
 6     ###########          0.7498   ###############      1.0850
 7     ##########           0.7001   ###############      1.0411
 8     ##########           0.6692   ##############       1.0031
 9     #########            0.6311   #############        0.9293
10     #########            0.6185   #############        0.8900
```

### 7.2 Training Accuracy (%)

```text
Epoch  CNN                         Mini-ViT
 1     ##########           38.15   ###########          43.35
 2     ##############       56.80   ############         48.40
 3     ################     62.10   #############        50.10
 4     #################    66.05   #############        51.35
 5     #################    68.30   #############        53.40
 6     #################    69.70   #############        53.95
 7     ##################   71.35   ##############       56.45
 8     ##################   72.60   ###############      59.95
 9     ###################  75.25   ################     63.30
10     ###################  75.70   ################     64.30
```

### 7.3 Test Accuracy (%)

```text
CNN original    #####################################    73.6%
CNN shuffled    ########################                 48.2%
ViT original    #################################        66.4%
ViT shuffled    ###############################          62.6%
```

---

## 8. Result Interpretation

### CNN Performance

- Original accuracy: 73.60%
- Shuffled accuracy: 48.20%
- Accuracy drop: 25.40 percentage points
- Training time: 4.91 seconds
- Trainable parameters: 27,684

### Mini-ViT Performance

- Original accuracy: 66.40%
- Shuffled accuracy: 62.60%
- Accuracy drop: 3.80 percentage points
- Training time: 2.83 seconds
- Trainable parameters: 20,964

### Comparative Analysis

- Best original accuracy: CNN
- Best shuffled accuracy: Mini-ViT
- Largest accuracy drop: CNN

CNNs contain built-in spatial inductive biases such as
locality and translation equivariance.

Vision Transformers use self-attention to model
relationships between image patches.

The results above are based on actual model execution.
A single experiment does not establish a universal
advantage for either architecture.

---

## 9. Part 2: Analytical Trace

Study reference: this section must be handwritten
for submission according to the assignment instructions.

```text
Personal digits: 1, 8; seed: 18
Row-vector projection: z1 = [1*1+0*2, 1*1+0*0] = [1, 1].
z2 = [0*1+8*2, 0*1+8*0] = [16, 0].
z3 = [1*1+1*2, 1*1+1*0] = [3,1].
Prepend CLS [1,0] and add P row by row.
Z0 = [[1, 0], [2, 1], [16, 1], [4, 2]]
Q = Z0 I = [[1, 0], [2, 1], [16, 1], [4, 2]]
K = Z0 WK = [[1, 0], [2, 0], [16, 0], [4, 0]]
Each product entry is Q[i,0]*K[j,0] + Q[i,1]*0.
Row 1: (1*1+0*0)/sqrt(2)=0.71, (1*2+0*0)/sqrt(2)=1.41, (1*16+0*0)/sqrt(2)=11.31, (1*4+0*0)/sqrt(2)=2.83
Row 2: (2*1+1*0)/sqrt(2)=1.41, (2*2+1*0)/sqrt(2)=2.83, (2*16+1*0)/sqrt(2)=22.63, (2*4+1*0)/sqrt(2)=5.66
Row 3: (16*1+1*0)/sqrt(2)=11.31, (16*2+1*0)/sqrt(2)=22.63, (16*16+1*0)/sqrt(2)=181.02, (16*4+1*0)/sqrt(2)=45.25
Row 4: (4*1+2*0)/sqrt(2)=2.83, (4*2+2*0)/sqrt(2)=5.66, (4*16+2*0)/sqrt(2)=45.25, (4*4+2*0)/sqrt(2)=11.31
Raw QK^T = [[1, 2, 16, 4], [2, 4, 32, 8], [16, 32, 256, 64], [4, 8, 64, 16]]
S = [[0.71, 1.41, 11.31, 2.83], [1.41, 2.83, 22.63, 5.66], [11.31, 22.63, 181.02, 45.25], [2.83, 5.66, 45.25, 11.31]]
Swapped Z0 = [[1, 0], [1, 2], [17, 0], [4, 2]]
Original CLS scores = [0.71, 1.41, 11.31, 2.83]
Swapped CLS scores = [0.71, 0.71, 12.02, 2.83]
The CLS query stays [1,0]. Patch 1 loses 1/sqrt(2) in its score and patch 2 gains 1/sqrt(2). CLS and patch 3 are unchanged. Thus positional encoding changes relative attention scores even with the same content.
```

### Projection Matrix E

|   0 |   1 |
|----:|----:|
|   1 |   1 |
|   2 |   0 |

### Positional Embedding Matrix

|   0 |   1 |
|----:|----:|
|   0 |   0 |
|   1 |   0 |
|   0 |   1 |
|   1 |   1 |

### Encoder Input Matrix Z0

|   0 |   1 |
|----:|----:|
|   1 |   0 |
|   2 |   1 |
|  16 |   1 |
|   4 |   2 |

### Query Matrix Q

|   0 |   1 |
|----:|----:|
|   1 |   0 |
|   2 |   1 |
|  16 |   1 |
|   4 |   2 |

### Key Matrix K

|   0 |   1 |
|----:|----:|
|   1 |   0 |
|   2 |   0 |
|  16 |   0 |
|   4 |   0 |

### Unscaled Attention Matrix QK Transpose

|   0 |   1 |   2 |   3 |
|----:|----:|----:|----:|
|   1 |   2 |  16 |   4 |
|   2 |   4 |  32 |   8 |
|  16 |  32 | 256 |  64 |
|   4 |   8 |  64 |  16 |

### Scaled Self-Attention Matrix

|     0 |     1 |      2 |     3 |
|------:|------:|-------:|------:|
|  0.71 |  1.41 |  11.31 |  2.83 |
|  1.41 |  2.83 |  22.63 |  5.66 |
| 11.31 | 22.63 | 181.02 | 45.25 |
|  2.83 |  5.66 |  45.25 | 11.31 |

### Swapped Positional Encoder Input

|   0 |   1 |
|----:|----:|
|   1 |   0 |
|   1 |   2 |
|  17 |   0 |
|   4 |   2 |

### Swapped Attention Matrix

|     0 |     1 |      2 |     3 |
|------:|------:|-------:|------:|
|  0.71 |  0.71 |  12.02 |  2.83 |
|  0.71 |  0.71 |  12.02 |  2.83 |
| 12.02 | 12.02 | 204.35 | 48.08 |
|  2.83 |  2.83 |  48.08 | 11.31 |

---

## 10. Part 3: Conceptual Analysis and Viva Defense

Study reference: handwrite these answers for submission.

### Questions

1. The Inductive Bias Trap
2. Small-Data Regime Bottleneck
3. Ablating Positional Embeddings
4. Quadratic Memory Scaling

### Answers

1. Local receptive fields preserve many within-block textures after shuffling. CNN weight sharing can detect them at new positions. ViT attention can combine distant tokens with positional information, so disruption may hurt learned shape relations. This is a hypothesis, not a guaranteed outcome; both models can exploit texture. In this experiment, CNN lost 25.4 percentage points and Mini-ViT lost 3.8, so the expected pattern was reversed.
2. CNNs directly encode locality and translation equivariance through local, shared convolution kernels. ViT must learn spatial relationships from limited examples; this can reduce sample efficiency. Pooling also provides approximate local translation tolerance.
3. Without positional embeddings, self-attention and tokenwise layers are permutation equivariant: permuting patch tokens permutes their outputs. Keeping CLS fixed makes the classification output permutation invariant (in evaluation mode). The patches behave as an unordered set of tokens.
4. At 32 x 32: (32/4)^2 = 64 patches; at 64 x 64: (64/4)^2 = 256 patches. Patch-only attention entries increase from 4096 to 65536, exactly 16 times. Including CLS, the exact ratio is 257^2 / 65^2 = 66049/4225, about 15.63 times.

---

## 11. Conclusion

The experiment successfully compares a three-layer CNN
and a Mini Vision Transformer using a balanced subset
of the CIFAR-10 dataset.

The CNN achieved 73.60% accuracy on original
images and 48.20% on shuffled images.

The Mini-ViT achieved 66.40% accuracy on
original images and 62.60% on shuffled images.

The model with the highest original test accuracy was
CNN.

The model with the largest measured accuracy drop was
CNN.

These findings demonstrate how the selected architectures
respond to spatial disruption under the given experimental
configuration.


---

## 12. Complete Implementation Code


### Code Cell 1

```python
%pip -q install kagglehub reportlab tabulate
```

### Code Cell 2

```python
import os, re, random, time, shutil
from pathlib import Path
import numpy as np
import pandas as pd
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from PIL import Image
import matplotlib.pyplot as plt
import kagglehub
REG = input('University registration number: ').strip().upper()
assert re.fullmatch(r'[A-Z0-9-]+', REG), 'Enter a valid registration number'
digits = re.findall(r'\d', REG)
assert len(digits)>=2
# Last two nonzero digits; explicitly replace a terminal zero with 3.
if digits[-1]=='0': digits[-1]='3'
d1,d2=map(int,[x for x in digits if x!='0'][-2:])
SEED=10*d1+d2
DEVICE=torch.device('cuda' if torch.cuda.is_available() else 'cpu')
def seed_all():
    random.seed(SEED); np.random.seed(SEED); torch.manual_seed(SEED)
    if torch.cuda.is_available(): torch.cuda.manual_seed_all(SEED)
    torch.backends.cudnn.deterministic=True
    torch.backends.cudnn.benchmark=False
seed_all()
OUT=Path('/content/lab13_outputs'); OUT.mkdir(exist_ok=True)
CLASSES=['airplane','automobile','bird','cat']
print(REG, d1,d2,SEED,DEVICE)
```

### Code Cell 3

```python
root=Path(kagglehub.dataset_download('swaroopkml/cifar10-pngs-in-folders'))
def locate(split):
    candidates=[p for p in root.rglob(split) if p.is_dir() and all((p/k).is_dir() for k in CLASSES)]
    if not candidates: raise RuntimeError(f'Cannot find labeled {split} folders in {root}')
    return sorted(candidates)[0]
def sample(split,count,offset):
    folder=locate(split); rng=np.random.default_rng(SEED+offset)
    images=[]; labels=[]; paths=[]
    for label,cls in enumerate(CLASSES):
        files=sorted(p for p in (folder/cls).rglob('*') if p.suffix.lower() in ('.png','.jpg','.jpeg'))
        assert len(files)>=count
        for i in rng.choice(len(files),count,replace=False):
            f=files[i]
            with Image.open(f) as im: a=np.array(im.convert('RGB'))
            assert a.shape==(32,32,3)
            images.append(a); labels.append(label); paths.append(str(f.relative_to(root)))
    return np.stack(images),np.array(labels),paths
Xtr,ytr,ptr=sample('train',500,0)
Xte,yte,pte=sample('test',125,1)
assert len(Xtr)==2000 and len(Xte)==500
rng=np.random.default_rng(SEED+2)
perms=np.stack([rng.permutation(16) for _ in Xte])
def shuffle_blocks(img,perm):
    blocks=img.reshape(4,8,4,8,3).transpose(0,2,1,3,4).reshape(16,8,8,3)
    return blocks[perm].reshape(4,4,8,8,3).transpose(0,2,1,3,4).reshape(32,32,3)
Xsh=np.stack([shuffle_blocks(im,p) for im,p in zip(Xte,perms)])
np.savez_compressed(OUT/'dataset.npz',X_train=Xtr,y_train=ytr,X_test=Xte,y_test=yte,X_shuffled=Xsh,permutations=perms,classes=CLASSES)
pd.DataFrame({'split':['train']*2000+['test']*500,'path':ptr+pte,'label':np.concatenate([ytr,yte])}).to_csv(OUT/'dataset_manifest.csv',index=False)
def ds(x,y): return TensorDataset(torch.from_numpy(x).permute(0,3,1,2).float()/127.5-1,torch.from_numpy(y).long())
train=ds(Xtr,ytr); test=ds(Xte,yte); shuffled=ds(Xsh,yte)
fig,ax=plt.subplots(2,4,figsize=(9,5))
for j in range(4):
    i=j*125
    for r,arr in enumerate([Xte,Xsh]):
        ax[r,j].imshow(arr[i]); ax[r,j].set_title(('Original' if r==0 else 'Shuffled')+' '+CLASSES[j]); ax[r,j].axis('off')
fig.tight_layout(); fig.savefig(OUT/'patch_shuffle.png'); plt.show()
```

### Code Cell 4

```python
class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        layers=[]
        for a,b in [(3,16),(16,32),(32,64)]:
            layers += [nn.Conv2d(a,b,3,padding=1),nn.ReLU(),nn.MaxPool2d(2)]
        self.features=nn.Sequential(*layers)
        self.head=nn.Linear(64*4*4,4)
    def forward(self,x): return self.head(self.features(x).flatten(1))
class MiniViT(nn.Module):
    def __init__(self):
        super().__init__()
        self.patch=nn.Conv2d(3,32,4,stride=4)
        self.cls=nn.Parameter(torch.zeros(1,1,32))
        self.pos=nn.Parameter(torch.randn(1,65,32)*0.02)
        self.blocks=nn.Sequential(*[nn.TransformerEncoderLayer(32,2,dim_feedforward=64,dropout=0.1,batch_first=True,activation='gelu') for _ in range(2)])
        self.head=nn.Sequential(nn.LayerNorm(32),nn.Linear(32,4))
    def forward(self,x):
        x=self.patch(x).flatten(2).transpose(1,2)
        x=torch.cat([self.cls.expand(x.size(0),-1,-1),x],1)+self.pos
        return self.head(self.blocks(x)[:,0])
for cls in [CNN,MiniViT]:
    model=cls(); assert model(torch.zeros(2,3,32,32)).shape==(2,4)
    print(cls.__name__,sum(p.numel() for p in model.parameters() if p.requires_grad))
```

### Code Cell 5

```python
def sync():
    if DEVICE.type=='cuda': torch.cuda.synchronize()
@torch.no_grad()
def evaluate(model,data):
    model.eval(); predictions=[]
    for x,y in DataLoader(data,batch_size=64): predictions.extend(model(x.to(DEVICE)).argmax(1).cpu().tolist())
    return 100*np.mean(np.array(predictions)==data.tensors[1].numpy()),predictions
rows={}; history=[]; pred=pd.DataFrame({'true_label':yte})
for name,ctor in [('CNN',CNN),('Mini-ViT',MiniViT)]:
    seed_all(); model=ctor().to(DEVICE)
    loader=DataLoader(train,batch_size=64,shuffle=True,generator=torch.Generator().manual_seed(SEED))
    opt=torch.optim.AdamW(model.parameters(),lr=0.001,weight_decay=0.01)
    loss_fn=nn.CrossEntropyLoss(); sync(); start=time.perf_counter()
    for epoch in range(1,11):
        model.train(); total=correct=0; loss_sum=0.
        for x,y in loader:
            x,y=x.to(DEVICE),y.to(DEVICE); opt.zero_grad(); logits=model(x); loss=loss_fn(logits,y); loss.backward(); opt.step()
            total+=len(y); correct+=(logits.argmax(1)==y).sum().item(); loss_sum+=loss.item()*len(y)
        history.append({'model':name,'epoch':epoch,'loss':loss_sum/total,'train_accuracy':100*correct/total})
        print(name,epoch,round(loss_sum/total,4),round(100*correct/total,2))
    sync(); elapsed=time.perf_counter()-start
    a,p1=evaluate(model,test); b,p2=evaluate(model,shuffled)
    rows[name]=[sum(p.numel() for p in model.parameters() if p.requires_grad),elapsed,a,b,a-b]
    pred[name+'_original']=p1; pred[name+'_shuffled']=p2
    torch.save(model.state_dict(),OUT/(name+'.pt'))
results=pd.DataFrame(rows,index=['Trainable parameters','Training time (seconds)','Original accuracy (%)','Shuffled accuracy (%)','Accuracy drop (percentage points)'])
results.to_csv(OUT/'results.csv'); pred.to_csv(OUT/'predictions.csv',index=False)
hist=pd.DataFrame(history); hist.to_csv(OUT/'training_history.csv',index=False)
print(results.round(2))
for metric in ['loss','train_accuracy']:
    fig,ax=plt.subplots(figsize=(7,4))
    for name,g in hist.groupby('model'): ax.plot(g.epoch,g[metric],marker='o',label=name)
    ax.set(xlabel='Epoch',ylabel=metric); ax.legend(); fig.tight_layout(); fig.savefig(OUT/(metric+'.png')); plt.show()
fig,ax=plt.subplots(figsize=(7,4)); results.iloc[2:4].T.plot.bar(ax=ax,rot=0); ax.set_ylabel('Accuracy (%)'); ax.set_ylim(0,100); fig.tight_layout(); fig.savefig(OUT/'accuracy.png'); plt.show()
```

### Code Cell 6

```python
E=np.array([[1,1],[2,0]])
X=np.array([[d1,0],[0,d2],[1,1]])
P=np.array([[0,0],[1,0],[0,1],[1,1]])
base=np.vstack([[1,0],X@E]); Z=base+P
WQ=np.eye(2,dtype=int); WK=np.array([[1,0],[0,0]])
Q=Z@WQ; K=Z@WK; raw=Q@K.T; S=raw/np.sqrt(2)
Ps=P.copy(); Ps[[1,2]]=Ps[[2,1]]; Zs=base+Ps; Ss=(Zs@WQ)@(Zs@WK).T/np.sqrt(2)
trace=f"""Personal digits: {d1}, {d2}; seed: {SEED}
Row-vector projection: z1 = [{d1}*1+0*2, {d1}*1+0*0] = [{d1}, {d1}].
z2 = [0*1+{d2}*2, 0*1+{d2}*0] = [{2*d2}, 0].
z3 = [1*1+1*2, 1*1+1*0] = [3,1].
Prepend CLS [1,0] and add P row by row.
Z0 = {Z.tolist()}
Q = Z0 I = {Q.tolist()}
K = Z0 WK = {K.tolist()}
Each product entry is Q[i,0]*K[j,0] + Q[i,1]*0.
"""
for i in range(4):
    trace+='Row '+str(i+1)+': '+', '.join(f'({Q[i,0]}*{K[j,0]}+{Q[i,1]}*0)/sqrt(2)={S[i,j]:.2f}' for j in range(4))+'\n'
trace+=f"Raw QK^T = {raw.tolist()}\nS = {S.round(2).tolist()}\nSwapped Z0 = {Zs.tolist()}\nOriginal CLS scores = {S[0].round(2).tolist()}\nSwapped CLS scores = {Ss[0].round(2).tolist()}\nThe CLS query stays [1,0]. Patch 1 loses 1/sqrt(2) in its score and patch 2 gains 1/sqrt(2). CLS and patch 3 are unchanged. Thus positional encoding changes relative attention scores even with the same content."
print(trace)
```

### Code Cell 7

```python
CONCEPT='1. Local receptive fields preserve many within-block textures after shuffling. CNN weight sharing can detect them at new positions. ViT attention can combine distant tokens with positional information, so disruption may hurt learned shape relations. This is a hypothesis, not a guaranteed outcome; both models can exploit texture.\n2. CNNs directly encode locality and translation equivariance through local, shared convolution kernels. ViT must learn spatial relationships from limited examples; this can reduce sample efficiency. Pooling also provides approximate local translation tolerance.\n3. Without positional embeddings, self-attention and tokenwise layers are permutation equivariant: permuting patch tokens permutes their outputs. Keeping CLS fixed makes the classification output permutation invariant (in evaluation mode). The patches behave as an unordered set of tokens.\n4. At 32 x 32: (32/4)^2 = 64 patches; at 64 x 64: (64/4)^2 = 256 patches. Patch-only attention entries increase from 4096 to 65536, exactly 16 times. Including CLS, the exact ratio is 257^2 / 65^2 = 66049/4225, about 15.63 times.'
print(CONCEPT)
```


---

## 13. References

1. Alex Krizhevsky. Learning Multiple Layers of Features
   from Tiny Images, 2009.

2. Dosovitskiy et al. An Image is Worth 16x16 Words:
   Transformers for Image Recognition at Scale, 2021.
   https://arxiv.org/abs/2010.11929

3. PyTorch Documentation.
   https://pytorch.org/docs/stable/

4. CIFAR-10 Dataset on Kaggle.
   https://www.kaggle.com/datasets/swaroopkml/cifar10-pngs-in-folders

---

**END OF LAB 13 REPORT**

