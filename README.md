<img src="./hero.svg" alt="Lucas Kpatah, machine learning research engineer. SGD, Momentum and Adam descending a loss landscape." width="100%">
 
I'm an AI and Robotics student in Ghana working on language models, multimodal learning and representation learning. I also spend a lot of time on the lower-level side: inference, GPU efficiency and what happens inside a transformer.
 
I contribute to GhanaNLP, where the goal is to make language technology work for African languages. Long term, I want to do research on world models and superintelligence.
 
[Email](mailto:lucaskpatah8@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/lucas-kpatah-351086376/) &nbsp;·&nbsp; [CV](https://docs.google.com/document/d/1jhXlhqbLOCrSLMDeTkt7LWNJfQdY2yTJmcrt9A1pgPs/edit?usp=sharing) &nbsp;·&nbsp; [Recommendations](https://www.linkedin.com/in/lucas-kpatah-351086376/details/recommendations/)

My Portfolio : https://lucaskpatah.github.io/
 
## Publications

**[EweBridge: Evaluating Back-Translation Filtering and Synthetic Data Scaling for Low-Resource English-Ewe Translation with QLoRA](https://doi.org/10.21203/rs.3.rs-12240576/v1)**<br>
Sole author. Preprint, Research Square, December 2026.

Checking LLM-generated Ewe training data by back-translation made no measurable difference. Even pairs that failed the check trained a model just as good.

<details>
<summary>BibTeX</summary>

```bibtex
@misc{kpatah2026ewebridge,
  title     = {EweBridge: Evaluating Back-Translation Filtering and Synthetic Data Scaling for Low-Resource English-Ewe Translation with QLoRA},
  author    = {Kpatah, Lucas Woedem},
  year      = {2026},
  publisher = {Research Square},
  doi       = {10.21203/rs.3.rs-12240576/v1},
  note      = {Preprint}
}
```

</details>

**[Nsanku: Evaluating Zero-Shot Translation Performance of LLMs for Ghanaian Languages](https://arxiv.org/abs/2605.04208)**<br>
Co-author. arXiv, May 2026.
 
We tested 19 LLMs on translation between English and 43 Ghanaian languages. None of them was both accurate and consistent across languages.
 
<details>
<summary>BibTeX</summary>
 
```bibtex
@misc{moore2026nsanku,
  title         = {Nsanku: Evaluating Zero-Shot Translation Performance of LLMs for Ghanaian Languages},
  author        = {Moore, Stephen E. and Owusu, Mich-Seth and Asare, Akwasi and Gyamfi, Lawrence Adu and Azunre, Paul and Budu, Joel and Asiamah, Jonathan and Dzobo, Elias and Newman, Kelvin and Benefo, Edmund O. and Datsomor, Gerhardt and Appiah, Onesimus Addo and Banful, Ama Branoa and Kpatah, Lucas Woedem and Deishini, Saani Mustapha and Ayernor, John},
  year          = {2026},
  eprint        = {2605.04208},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL}
}
```
 
</details>
 
## Selected work

### [EweBridge](https://github.com/Licht005/ewebridge)
Does LLM-generated text help translation for a language with little data? I fine-tuned NLLB-200 (600M) with QLoRA on human and synthetic English-Ewe pairs, all on a free Colab T4.

- Fine-tuning gained 2.2 chrF++ into Ewe and 2.8 into English over zero-shot on FLORES-200
- Synthetic pairs added a little more, while filtering them by back-translation made no measurable difference
- Found look-alike Greek and Hebrew letters in 327 of the 2,009 Ewe references in FLORES-200

[Paper](https://doi.org/10.21203/rs.3.rs-12240576/v1) · [Code](https://github.com/Licht005/ewebridge) · [Demo](https://huggingface.co/spaces/LucasLicht/ewebridge) · [Model](https://huggingface.co/LucasLicht/ewebridge-nllb-600m-ee-en)

### [ReligionBERT](https://github.com/Licht005/ReligionBERT_DAPT)
Continued pre-training of BERT and mBERT on Bible text in English and 12 languages. I built three benchmarks to test it (similarity, book classification and extractive QA), plus zero-shot evaluation on five African languages.

[Code](https://github.com/Licht005/ReligionBERT_DAPT) · [Model](https://huggingface.co/LucasLicht/religion-bert)

### [Noesis Compendium Visuals](https://licht005.github.io/noesis-compendium-visuals/)
Learn AI and maths by playing with them. Drag vectors and matrices in 2D and 3D, connect blocks to build a working circuit, and see why a wrong connection fails. Vectors, matrices and transformer attention are live, with matching NumPy code in every lesson. It is built in plain JavaScript with its own 3D scenes and block builder, tested and published through GitHub Actions, and based on the Intelligent Systems Compendium.

[Live site](https://licht005.github.io/noesis-compendium-visuals/) · [Code](https://github.com/Licht005/noesis-compendium-visuals)

<img src="./decode.svg" alt="A language model writing 'every language deserves a model that understands it' one word at a time, with attention arcs" width="100%">

## Research interests
 
- **Models:** multimodal learning, transformer internals, language model adaptation
- **Systems:** inference engineering, high-performance computing, ML system design
- **Medicine:** interpretability and robustness in medical AI, brain modelling, disease-to-healthy state simulation
 
## Tools
 
![Python](https://img.shields.io/badge/Python-30363d?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-30363d?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-30363d?style=flat-square&logo=huggingface&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-30363d?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-30363d?style=flat-square&logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-30363d?style=flat-square&logo=mysql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-30363d?style=flat-square&logo=jupyter&logoColor=white)
