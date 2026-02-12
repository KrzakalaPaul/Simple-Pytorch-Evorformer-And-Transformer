# Simple PyTorch Implementation of Evoformer and Transformer Architectures

> 🚧 Work in Progress

## Overview

This repository provides a unified PyTorch implementation of the following architectures:

1. Transformer Encoder  
2. Transformer Decoder  
3. Evoformer Encoder  
4. Evoformer Decoder  

The implementation is modular and built from reusable attention and interaction blocks.

---

## Core Building Blocks

The models rely on the following components:

- **SAB** — Self-Attention Block  
- **CAB** — Cross-Attention Block  
- **FFB** — Feed-Forward Block  
- **OPB** — Outer Product Block  
- **bSAB** — Biased Self-Attention Block  
- **tSAB** — Triangular Self-Attention Block  

Block definitions are implemented in:

attentions/blocks.py

Main architecture classes are implemented in:


## Architecture Diagrams

### Transformer Encoder
![Transformer Encoder](figures/TransformerEncoder.png)

### Transformer Decoder
![Transformer Decoder](figures/TransformerDecoder.png)

### Evoformer Encoder
![Evoformer Encoder](figures/EvoformerEncoder.png)

### Evoformer Decoder
![Evoformer Decoder](figures/EvoformerDecoder.png)

---

## References

### (1) Transformer

```bibtex
@article{vaswani2017attention,
  title={Attention is all you need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N and Kaiser, Łukasz and Polosukhin, Illia},
  journal={Advances in Neural Information Processing Systems},
  volume={30},
  year={2017}
}

### (2) Evoformer

@article{jumper2021highly,
  title={Highly accurate protein structure prediction with AlphaFold},
  author={Jumper, John and Evans, Richard and Pritzel, Alexander and Green, Tim and Figurnov, Michael and Ronneberger, Olaf and Tunyasuvunakool, Kathryn and Bates, Russ and Žídek, Augustin and Potapenko, Anna and others},
  journal={Nature},
  volume={596},
  number={7873},
  pages={583--589},
  year={2021},
  publisher={Nature Publishing Group}
}

### (3) GRALE

@article{krzakala2025quest,
  title={The quest for the GRAph Level autoEncoder (GRALE)},
  author={Krzakala, Paul and Melo, Gabriel and Laclau, Charlotte and d'Alché-Buc, Florence and Flamary, Rémi},
  journal={arXiv preprint arXiv:2505.22109},
  year={2025}
}


