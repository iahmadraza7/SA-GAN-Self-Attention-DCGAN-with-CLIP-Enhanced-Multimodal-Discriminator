# SA-GAN++: Self-Attention DCGAN with CLIP-Enhanced Multimodal Discriminator

## Project Overview

**SA-GAN++** extends the classic DCGAN architecture with two major innovations:
1. **Self-Attention Generator (G++)**: SAGAN-style self-attention block at 16×16 resolution for long-range spatial dependencies
2. **CLIP-Enhanced Dual-Head Discriminator (D++)**: Multimodal discriminator with real/fake classification and semantic consistency scoring

**Dataset:** CIFAR-10 (60,000 images, 10 classes, 32×32 RGB)

**Hardware Requirements:**
- ⚠️ **GPU REQUIRED** - This project MUST run on GPU (tested on RTX 4050 with 6GB VRAM)
- PyTorch with CUDA 12.1: `2.5.1+cu121`
- CUDA drivers installed

## Project Structure

- **Phase 0**: Baseline DCGAN
- **Phase 1**: Add Self-Attention to Generator
- **Phase 2**: Add CLIP-Enhanced Dual-Head Discriminator
- **Phase 3**: Evaluation & Ablation Study

## Installation

### 1. Install PyTorch with CUDA
```bash
# For CUDA 12.1 (recommended for RTX 4050)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### 2. Install Other Dependencies
```bash
pip install -r requirements.txt
```

## Quick Start

1. Open `code.ipynb` in Jupyter Notebook
2. Run all cells sequentially
3. The notebook will:
   - Load and visualize CIFAR-10 dataset
   - Train Phase 0 (Baseline DCGAN)
   - Train Phase 1 (Self-Attention Generator)
   - Train Phase 2 (Full SA-GAN++)
   - Evaluate all phases and generate metrics

## Submission Requirements

### 📋 Complete Submission Checklist

#### 1. Source Code
- ✅ `code.ipynb` - Complete Jupyter notebook with all implementation
- ✅ `requirements.txt` - All dependencies listed

#### 2. Research Paper
- ✅ `paper.tex` - LaTeX source file (IEEE Conference format)
- ⚠️ `paper.pdf` - **YOU NEED TO COMPILE THIS** (see instructions below)
- ⚠️ `figures/` - Directory containing:
  - `loss_comparison.png` - Loss curves for all phases
  - `sample_comparison.png` - Generated samples comparison
  - `clip_similarity.png` - CLIP similarity scores
  - `confusion_matrix.png` - **GENERATE THIS** (see instructions below)

#### 3. ZIP File Structure
```
RollNo_Name_Project/
├── code.ipynb
├── requirements.txt
├── paper.tex
├── paper.pdf
├── README.md (this file)
└── figures/
    ├── loss_comparison.png
    ├── sample_comparison.png
    ├── clip_similarity.png
    └── confusion_matrix.png
```

## Paper Completion Guide

### Step 1: Run Evaluation (Get Your Numbers)

1. Run all training phases in `code.ipynb`
2. Run the FID/IS computation cell (Cell 32)
3. Run confusion matrix generation:
   ```bash
   python generate_confusion_matrix.py
   ```
4. **Write down your actual numbers:**
   - FID scores for each phase
   - IS scores for each phase
   - CLIP similarity scores
   - Confusion matrix accuracy

### Step 2: Update paper.tex

#### Abstract (Update with actual results)
- [ ] Replace placeholder FID, IS, CLIP scores with your actual values
- [ ] Update improvement percentages based on your results

#### Literature Review (Expand to 20+ papers)
- [ ] Currently has ~30 citation placeholders
- [ ] Add more recent papers (2020-2025)
- [ ] Include papers on:
  - Attention mechanisms in vision
  - Multimodal learning
  - GAN evaluation metrics
  - CIFAR-10 specific GAN work

#### Methodology (Verify accuracy)
- [ ] Check that architecture description matches your code
- [ ] Verify hyperparameters (batch size=256, learning rate=0.0002, etc.)
- [ ] Update model capacity (ngf=ndf=128) if different
- [ ] Add any preprocessing steps you used

#### Results Section (CRITICAL - 40 marks)
- [ ] **Table I**: Update with your actual FID, IS, CLIP scores
  - Run evaluation code to get these numbers
  - Be accurate - this is heavily weighted
  
- [ ] **Confusion Matrix**: 
  - Generate using `generate_confusion_matrix.py`
  - Add detailed analysis in text
  - Explain what the matrix shows
  
- [ ] **Figures**: Ensure all figures exist:
  - `figures/loss_comparison.png` ✅ (should exist)
  - `figures/sample_comparison.png` ✅ (should exist)
  - `figures/clip_similarity.png` ✅ (should exist)
  - `figures/confusion_matrix.png` ⚠️ (need to generate)
  
- [ ] **Per-Class Analysis**: 
  - Add detailed analysis of which classes improved most
  - Explain why certain classes are easier/harder

#### Discussion (Add your insights)
- [ ] Add specific challenges you encountered
- [ ] Discuss why certain hyperparameters worked
- [ ] Explain any unexpected results
- [ ] Compare with related work (if you found similar papers)

#### Conclusion (Summarize findings)
- [ ] List your 3-5 key findings
- [ ] State contributions clearly
- [ ] Mention limitations honestly
- [ ] Suggest concrete future directions

#### References (20+ papers required)
- [ ] Currently has 30 placeholders
- [ ] Ensure all citations are properly formatted
- [ ] Add DOI/URLs where available
- [ ] Verify all citations are relevant

### Step 3: Compile PDF

1. Install LaTeX distribution (MiKTeX for Windows, TeX Live for Linux/Mac)
2. Compile the paper:
   ```bash
   pdflatex paper.tex
   bibtex paper  # If using .bib file
   pdflatex paper.tex
   pdflatex paper.tex
   ```
3. The output will be `paper.pdf`

### Step 4: Final Checks Before Submission

- [ ] All figures are high resolution (300 DPI)
- [ ] All citations are properly formatted
- [ ] Table numbers match your actual results
- [ ] No placeholder text remains
- [ ] Paper compiles without errors
- [ ] PDF is readable and properly formatted
- [ ] All sections are complete

## Presentation Guide

**Date:** December 8, 2025, 8:30 AM  
**Venue:** C-310  
**Duration:** ~15-20 minutes

### Slide Structure (Present from your paper)

#### Slide 1: Title Slide (1 min)
- **Title:** SA-GAN++: A Self-Attention DCGAN with CLIP-Enhanced Multimodal Discriminator for Semantic Image Generation on CIFAR-10
- **Your Name**
- **Course:** Generative AI

#### Slide 2: Abstract/Introduction (2 min)
**Key Points:**
- Problem: DCGAN limitations in long-range dependencies and semantic consistency
- Solution: Self-attention + CLIP-enhanced discriminator
- Contribution: Improved FID, IS, and semantic alignment

#### Slide 3-5: Literature Review (5 min)
- GANs Foundation (Goodfellow et al., Radford et al.)
- Self-Attention in GANs (SAGAN, BigGAN, StyleGAN)
- Multimodal Learning & CLIP (Radford et al., DALL-E, StyleCLIP)
- Gap identification

#### Slide 6-8: Methodology (5 min)
- Dataset & Architecture Overview (CIFAR-10, three-phase approach)
- Architecture Details (Generator with self-attention, dual-head discriminator)
- Training Setup (GPU: RTX 4050, batch size: 256, ngf=ndf=128)

#### Slide 9-12: Results (5 min)
- Quantitative Results (Table with FID, IS, CLIP scores)
- Visual Results (Sample comparison grid)
- Confusion Matrix (Diagonal dominance = better semantic alignment)
- Training Dynamics (Loss curves, GPU memory utilization)

#### Slide 13: Discussion (2 min)
- Self-attention improves global coherence
- CLIP provides effective semantic guidance
- Challenges: Memory constraints, computational cost
- Future work: Higher resolution, class-conditional generation

#### Slide 14: Conclusion (1 min)
- Successfully combined self-attention and CLIP
- Significant improvements in all metrics
- Validates approach
- Opens directions for future research

### Q&A Preparation

**Possible Questions:**
1. **Why 16×16 for self-attention?**
   - Balance between computational cost and effectiveness
   - 16×16 = 256 locations, manageable attention matrix

2. **Why freeze CLIP?**
   - Maintains stable embeddings
   - Prevents overfitting to CIFAR-10

3. **Why not use conditional GAN?**
   - Focus on semantic guidance through discriminator
   - Future work could combine both approaches

4. **How does this compare to StyleGAN?**
   - Different approach: StyleGAN uses style modulation
   - Our focus: Low-resolution + semantic consistency

5. **What about mode collapse?**
   - We didn't observe mode collapse
   - CLIP semantic loss helps maintain diversity

### Presentation Tips

1. **Practice Timing**: Aim for 15 minutes, leave 5 for Q&A
2. **Know Your Numbers**: Memorize key metrics (FID, IS, CLIP scores)
3. **Explain Architecture**: Be ready to draw/diagram the architecture
4. **Highlight Contributions**: Clearly state what's novel
5. **Be Honest**: Acknowledge limitations and future work

## Required Metrics for Paper

You MUST include these in your paper:

1. **FID Score** (Fréchet Inception Distance)
   - Lower is better
   - Typical range for CIFAR-10: 20-50
   - Your values: [Fill from evaluation]

2. **Inception Score (IS)**
   - Higher is better
   - Typical range for CIFAR-10: 5-8
   - Your values: [Fill from evaluation]

3. **CLIP Semantic Similarity**
   - Higher is better (0-1 range)
   - Your values: [Fill from evaluation]

4. **Confusion Matrix**
   - Shows per-class accuracy
   - Diagonal = correct classifications
   - Your accuracy: [Fill from evaluation]

## Quick Start Commands

```bash
# 1. Generate confusion matrix
python generate_confusion_matrix.py

# 2. Compile LaTeX paper
pdflatex paper.tex
pdflatex paper.tex

# 3. Create ZIP file (Windows PowerShell)
Compress-Archive -Path code.ipynb,requirements.txt,paper.tex,paper.pdf,figures -DestinationPath RollNo_Name_Project.zip
```

## Critical Deadlines

- ⚠️ **Submission:** December 7, 2025 (NO EXTENSIONS)
- ⚠️ **Presentation:** December 8, 2025, 8:30 AM (C-310)

**Zero Marks If:**
- ❌ Project not submitted on time
- ❌ Missing presentation slot
- ❌ Paper submitted but no presentation

## Evaluation Breakdown

- Introduction: **10 marks**
- Literature Review (20+ papers): **30 marks**
- Methodology: **30 marks**
- Results & Discussion: **40 marks**
- Abstract & Conclusion: **10 marks**
- Presentation: **30 marks**
- **Total: 150 marks**

## Architecture Details

### Generator (G++)
- Base: DCGAN generator
- Self-Attention Block at 16×16 resolution
- Learnable residual weight (γ)

### Discriminator (D++)
- **Head 1**: Real/Fake binary classification (BCE)
- **Head 2**: Semantic consistency score via CLIP embeddings (BCE)
- Fuses CNN features + CLIP image embedding + CLIP text embedding

### Loss Functions

**Discriminator Loss:**
```
L_D = L_D_adv + α * L_D_sem
```
Where α = 1.0

**Generator Loss:**
```
L_G = L_G_adv + λ * L_G_sem
```
Where λ = 0.5-1.0

### Training Hyperparameters

| Parameter | Value |
|-----------|-------|
| Batch Size | 256 |
| Learning Rate | 0.0002 |
| Beta1 (Adam) | 0.5 |
| Latent Dim (z) | 100 |
| Epochs (Phase 0) | 10 |
| Epochs (Phase 1) | 10 |
| Epochs (Phase 2) | 15 |
| ngf (Generator) | 128 |
| ndf (Discriminator) | 128 |

## Troubleshooting

### Issue: CUDA OOM (Out of Memory)
- **Solution**: Reduce batch size to 128 or 64
- **Solution**: Freeze CLIP earlier in training

### Issue: Shape Mismatch Error
- **Solution**: Ensure discriminator outputs are squeezed: `.squeeze()`
- Fixed in Phase 2 training loop

### Issue: Semantic loss stays constant
- **Solution**: Increase λ to 1.0
- **Solution**: Verify class prompts are correct

### Issue: FID score very high (>100)
- **Solution**: Train more epochs
- **Solution**: Verify image normalization [-1,+1]

### Issue: Generated images are blank/gray
- **Solution**: Check gradient flow
- **Solution**: Reduce learning rate
- **Solution**: Verify loss computation

## Need Help?

1. **LaTeX Issues**: Check `paper.tex` for compilation errors
2. **Missing Figures**: Run evaluation cells in notebook
3. **Confusion Matrix**: Use `generate_confusion_matrix.py`
4. **FID/IS**: Ensure pytorch-fid and torchmetrics are installed

## License

This project is for academic purposes only.

---

**Good luck with your submission! 🚀**

