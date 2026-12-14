## Hi, I'm Ahmer 👋

I'm an **AI Researcher at [MBZUAI](https://mbzuai.ac.ae)** ([@mbzuai-nlp](https://github.com/mbzuai-nlp)) working on **LLM evaluation, multilingual NLP and AI agents**. I build benchmarks and evaluation pipelines that show where language models and agents actually fail, especially for under-served languages like Urdu and Arabic.

**Research interests:** LLM evaluation & benchmarks · multilingual & low-resource NLP (Urdu, Arabic) · RAG & long-context QA · phone and computer-use agents · safety & reasoning data · code-switched speech

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=JAZ7mlsAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmer-tabassum/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ahmertabassumuet@gmail.com)

---

### 📰 News
- **2026**: Two papers at **EMNLP 2026** (first-author UrduMMLU in the main conference, and a co-first-author paper in Findings)
- **2026**: Contributor to the **Jais 3** technical report on Arabic-centric agentic AI
- **2026**: Three papers at the **COLM 2026 Workshop on Efficient Reasoning**

### 📄 Publications
*\* Equal contribution. Full list on [Google Scholar](https://scholar.google.com/citations?user=JAZ7mlsAAAAJ).*

**Conference**
- **UrduMMLU: A Massive Multitask Benchmark for Urdu Language Understanding**<br>
  **A. Tabassum**\*, S. Ahmad\*, H. Iqbal\*, O. Aijaz, M. Ahsan, P. Nakov. *EMNLP 2026 (Main)* · **First author** · [paper](https://arxiv.org/abs/2606.07167)
- **The Bottleneck Is Retrieval, Not Reading: Diagnosing Evidence-Based Generation with RAG for Long Context Question Answering**<br>
  D. Banerjee\*, O. Aijaz\*, **A. Tabassum**\*, Z. Xie, P. Nakov, V. Stoyanov. *Findings of EMNLP 2026* · **Co-first author** · [paper](https://arxiv.org/abs/2610.26951)

**Technical reports & preprints**
- **Jais 3: Introducing Arabic-centric Agentic AI**<br>
  IFM Team (incl. **A. Tabassum**). *arXiv:2611.10224, 2026*
- **SyRA-CS: Synthetic-to-Real Adaptation for Code-Switched ASR with Meta-Learning**<br>
  F. Thior, **A. Tabassum**, H. Siddiqui, H. Aldarmaki, T. Solorio. *arXiv:2610.31415, 2026* .
- **PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks**<br>
  O. Aijaz, N. Ranjan, **A. Tabassum**, et al. *arXiv:2611.41383, 2026*
- **Ignorance Is Shared, Knowledge Is Private: Efficiently Mapping Knowledge Boundaries**<br>
  O. Aijaz, N. Ranjan, M. Maqsood, **A. Tabassum**, et al. *arXiv:2611.41565, 2026*

**Workshop**
- **Safety Lost in Translation: Usable Yield and the Cost of Thinking in Safety-Data Localization**<br>
  **A. Tabassum**, N. Ranjan, M. Maqsood, O. Aijaz, et al. *COLM 2026 Workshop on Efficient Reasoning* · **First author**
- **Minimum Sufficient Reasoning: How Much Chain-of-Thought Does Training Data Need?**<br>
  M. Maqsood, N. Ranjan, O. Aijaz, **A. Tabassum**, et al. *COLM 2026 Workshop on Efficient Reasoning*

### 🔬 Current work
- **Mechanistic interpretability**: understanding how LLMs represent and use knowledge internally
- **Alignment in high-stakes domains**: studying misalignment and refusal behaviour of LLMs in medical settings
- **Cultural knowledge in LLMs**: building benchmarks that test how well models understand under-represented cultures
- **Agent evaluation**: reproducible pipelines for computer-use, web and multimodal agents (OSWorld-Verified, MMMU-Pro, web-agent benchmarks)

### 🧪 Selected projects
| Project | What it is | Stack |
|---|---|---|
| [Meta-Learning-NLP](https://github.com/ahmertabassum4/Meta-Learning-NLP) | Code for **SyRA-CS**: Hindi–English code-switched ASR, fine-tuning Wav2Vec2 on CS-FLEURS and evaluating on real-world OpenSLR-104 speech (WER/CER) | Wav2Vec2, torchaudio |
| [bea2025-mistake-identification](https://github.com/ahmertabassum4/bea2025-mistake-identification) | BEA 2025 Shared Task (Track 1): does an AI tutor recognise a student's math mistake? Classical ML ensemble vs. LLM prompting (few-shot, retrieval, CoT) vs. LoRA/QLoRA fine-tuning | PyTorch, PEFT, FAISS |
| [Interpretability-lab](https://github.com/ahmertabassum4/Interpretability-lab) | How Gemma-2-2B encodes sentiment: MLP activations, layer-wise PCA, linear probes, predictive neurons and ablations | Transformers, scikit-learn |
| [media-scope](https://github.com/ahmertabassum4/media-scope) | Visual dataset of ~2,900 news-site snapshots labelled with MBFC factuality and bias, for multimodal source-credibility research | Python, pandas |


### 🛠️ Toolbox
**ML / NLP:** PyTorch · 🤗 Transformers · PEFT / LoRA / QLoRA · Unsloth · scikit-learn · FAISS<br>
**Evaluation:** benchmark construction · LLM-as-judge pipelines · agent eval harnesses · human annotation platforms<br>
**Engineering:** Python · AWS EC2 · Git · LaTeX
