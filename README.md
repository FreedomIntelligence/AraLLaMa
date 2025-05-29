# AraLLama
# Second Language (Arabic) Acquisition of LLMs via Progressive Vocabulary Expansion

# ✨ Latest News
* Our paper was accepted at ACL 2025 main conference (2025.05.15)

# ⚡ Introduction

Welcome to the AraLlama (AceGPT-V1.5) repository!

AraLlama (AceGPT-V1.5) has achieved top performance among open-source Arabic language models, excelling in benchmark tests such as `Arabic MMLU`, `EXAMS`, `Arabic Cultural & Value Alignment(ACVA)`, `BoolQ` and `ARC-C`.



# 💭 Overview
This paper addresses the critical need for democratizing large language models (LLM) in the Arab world, a region that has seen slower progress in developing models comparable to state-of-the-art offerings like GPT-4 or ChatGPT 3.5, due to a predominant focus on mainstream languages (e.g., English and Chinese). One practical objective for Arabic LLMs is to utilize Arabic-specific vocabulary in the tokenizer to accelerate decoding. However, using a different vocabulary often leads to degradation of the model's learned knowledge, since many words become out-of-vocabulary (OOV) at the beginning of training. Inspired by the vocabulary learning during Second Language (Arabic) Acquisition for humans, the released AraLlama (AceGPT-V1.5) employs progressive vocabulary expansion, which is implemented by a modified BPE algorithm that progressively extends the Arabic subwords in its dynamic vocabulary during training, thereby balancing the OOV ratio at every stage.  The ablation study demonstrated the effectiveness of Progressive Vocabulary Expansion. Moreover, AraLlama (AceGPT-V1.5) achieves decent performance comparable to the best Arabic LLMs across a variety of Arabic benchmarks.



# 👨‍⚕️ Model

## Model Access
| Model                | Backbone      | Link                                                                          |
|----------------------|---------------|-------------------------------------------------------------------------------|
| AraLlama (AceGPT-V1.5)-7B | LlaMA2-7B | [Model_Weigths](https://huggingface.co/FreedomIntelligence/AceGPT-v1.5-7B) |
| AraLlama (AceGPT-V1.5)-7B-Chat | AraLlama (AceGPT-V1.5)-7B | [Model_Weigths](https://huggingface.co/FreedomIntelligence/AceGPT-v1.5-7B-Chat) |
| AraLlama (AceGPT-V1.5)-13B | LlaMA2-13B | [Model_Weigths](https://huggingface.co/FreedomIntelligence/AceGPT-v1.5-13B) |
| AraLlama (AceGPT-V1.5)-13B-Chat | AraLlama (AceGPT-V1.5)-13B | [Model_Weigths](https://huggingface.co/FreedomIntelligence/AceGPT-v1.5-13B-Chat) |




# 🤖 Limitations
This paper exhibits several limitations. Due to constraints in resources and budget, the models has not undergone evaluation by native Arabic speakers, which could affect its practicality and adoption. Consequently, its use is currently confined to academic research rather than online deployment. 

# 😀 Acknowledgement

We are aware that our works are inspired by the following works, including but not limited to

- AceGPT: https://github.com/FreedomIntelligence/AceGPT
- LLMZoo: https://github.com/FreedomIntelligence/LLMZoo
- LLaMA-Factory：https://github.com/hiyouga/LLaMA-Factory
  
Without these, nothing could happen in this repository.


# Citation
```
@article{zhu2025second,
  title={Second Language (Arabic) Acquisition of LLMs via Progressive Vocabulary Expansion},
  author={Zhu, Jianqing and Huang, Huang and Lin, Zhihang and Liang, Juhao and Tang, Zhengyang and Almubarak, Khalid and Alharthi, Mosen and An, Bang and He, Juncai and Wu, Xiangbo and Yu, Fei and Chen, Junying and Ma, Zhuoheng and Du, Yuhao and Hu, Yan and Zhang, He and Alghamdi, Emad A. and Zhang, Lian and Sun, Ruoyu and Li, Haizhou and Wang, Benyou and Xu, Jinchao},
  journal={ACL 2025},
  year={2025}
}
```
We are from the King Abdullah University of Science and Technology (KAUST), the Chinese University of Hong Kong, Shenzhen (CUHKSZ), the Shenzhen Research Institute of Big Data (SRIBD), and King AbdulAziz University (KAU).
