Perfect! We'll go theory-first, then apply what you’ve learned in well-designed, hands-on exercises.

---

## 🧭 Roadmap: PyTorch Core Theory – Step-by-Step

We’ll split PyTorch theory into the following **bite-sized slides**, one concept at a time:

---

### 📚 Phase 1: PyTorch Fundamentals

1. **Tensors**
   🔹 Creation, shapes, types, device, and conversion

2. **Tensor Operations**
   🔹 Indexing, slicing, broadcasting, math ops

3. **Autograd (Automatic Differentiation)**
   🔹 `requires_grad`, `backward()`, gradient tracking

4. **Computation Graph**
   🔹 How PyTorch builds graphs dynamically

5. **Gradient Flow and Detaching**
   🔹 `.detach()`, `with torch.no_grad()`

---

### ⚙️ Phase 2: Model Components

6. **PyTorch Modules (`nn.Module`)**
   🔹 Base class for all models

7. **Parameters & Buffers**
   🔹 How to register trainable parameters

8. **Loss Functions**
   🔹 MSELoss, CrossEntropyLoss, etc.

9. **Optimizers**
   🔹 SGD, Adam, weight updates, `step()` and `zero_grad()`

10. **Training Loop (from scratch)**
    🔹 Forward → Loss → Backward → Update → Repeat

---

### 🧪 Phase 3: Training Infrastructure

11. **Data Handling (`Dataset` & `DataLoader`)**
    🔹 Custom dataset, batching, shuffling

12. **Device Management (CPU vs GPU)**
    🔹 `.to(device)`, `cuda()` checks

13. **Saving & Loading Models**
    🔹 `state_dict`, checkpoints, reproducibility

---
