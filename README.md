# Simple PyTorch Implementation of Evoformer and Transformer Architectures

> 🚧 Work in Progress

## Overview

This repository provides a unified PyTorch implementation of the following architectures:

1. Transformer Encoder [1]
2. Transformer Decoder [2]
3. Evoformer Encoder [3]
4. Evoformer Decoder [4]

The implementation is modular and built from reusable attention and interaction blocks. 

## Core Building Blocks

The models rely on the following components:

- **SAB** — Self-Attention Block  
- **CAB** — Cross-Attention Block  
- **FFB** — Feed-Forward Block  
- **OPB** — Outer Product Block  
- **bSAB** — Biased Self-Attention Block  
- **tSAB** — Triangular Self-Attention Block  

Block definitions are implemented [attentions/blocks.py](attentions/blocks.py). See [3] for detailed definitions.

## Architecture Diagrams

The blocs are combined in [attentions/modules.py](attentions/modules.py) and implement the following modules:

### Transformer Encoder
Denoting F the set of features/tokens to encode...
<p align="center">
  <img src="figures/TransformerEncoder.png" height="100" alt="Transformer Encoder">
</p>

### Transformer Decoder
Denoting F the set of features/tokens to decode from a latent set of features/tokens Z...
<p align="center">
  <img src="figures/TransformerDecoder.png" height="150" alt="Transformer Decoder">
</p>

### Evoformer Encoder
Denoting F the nodes features, C edge features to encode...
<p align="center">
  <img src="figures/EvoformerEncoder.png" height="150" alt="Evoformer Encoder">
</p>

### Evoformer Decoder
Denoting F the nodes features, C edge features to decode from a latent set of features/tokens Z..
<p align="center">
  <img src="figures/EvoformerDecoder.png" height="150" alt="Evoformer Decoder">
</p>

## References

```bibtex

[1] Transformer Encoder & Decoder

@article{vaswani2017attention,
  title={Attention is all you need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N and Kaiser, Łukasz and Polosukhin, Illia},
  journal={Advances in Neural Information Processing Systems},
  volume={30},
  year={2017}
}

[2] Evoformer Encoder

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

[3] Evoformer Decoder

@article{krzakala2025quest,
  title={The quest for the GRAph Level autoEncoder (GRALE)},
  author={Krzakala, Paul and Melo, Gabriel and Laclau, Charlotte and d'Alché-Buc, Florence and Flamary, Rémi},
  journal={arXiv preprint arXiv:2505.22109},
  year={2025}
}


