# Vision Transformer (ViT) - From Scratch Implementation

## 🚀 Overview

This repository contains a **minimal Vision Transformer (ViT) implementation** built from scratch in a single file (`vit.py`). The goal is to deeply understand how transformer architectures can be applied to computer vision tasks without relying on high-level abstractions.

The implementation follows the original ViT architecture:

* Image → Patch Embedding
* Positional Encoding
* Transformer Encoder Blocks
* Classification Head

---

## 🧠 Key Concepts Covered

* Patch Embedding
* Multi-Head Self Attention (MHSA)
* Layer Normalization
* Residual Connections
* Feed Forward Network (MLP)
* Positional Embeddings
* CLS Token for classification

---

## 📁 Project Structure

```
vit-reimplementation/
│── vit.py        # Full Vision Transformer implementation (single file)
│── README.md     # Project documentation
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/vit-from-scratch.git
cd vit-from-scratch
```

Install dependencies:

```bash
pip install torch torchvision
```

---

## ▶️ Usage

You can directly import and run the model from `vit.py`:

```python
from vit import VisionTransformer
import torch

model = VisionTransformer(
    image_size=224,
    patch_size=16,
    num_classes=10,
    embed_dim=768,
    depth=12,
    num_heads=12,
    mlp_dim=3072
)

x = torch.randn(1, 3, 224, 224)
out = model(x)
print(out.shape)
```

---

## 🧪 Example Configuration

```python
image_size = 224
patch_size = 16
num_classes = 10
embed_dim = 768
depth = 12
num_heads = 12
mlp_dim = 3072
```

---

## 📊 Model Pipeline

1. Split image into fixed-size patches
2. Flatten patches into vectors
3. Project patches into embeddings
4. Add positional embeddings
5. Pass through Transformer encoder blocks
6. Use CLS token for classification

---

## 🔍 Why This Implementation?

* Fully **from scratch** (no heavy abstractions)
* Easy to read single-file design
* Great for learning and interviews

---

## 📌 Future Improvements

* Add training script
* Support pretrained weights
* Visualize attention maps
* Improve modular structure

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork and improve the implementation.

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

* Paper: *An Image is Worth 16x16 Words (ViT)*
* Inspired by open-source transformer implementations

---

## ⭐ If you like this project

Give it a star on GitHub!
