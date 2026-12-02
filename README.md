# 🎬 Stable Video Diffusion - Image-to-Video

Image-to-Video generation com o modelo `stabilityai/stable-video-diffusion-img2vid-xt`.

## 🚀 Como Usar

### No Colab:
1. Abra este notebook no Colab:
   ```
   https://colab.research.google.com/github/codenameraziel/video-diffusion-stable/blob/master/stable-video-diffusion.ipynb
   ```

2. Clique em "Open in Colab"

3. Substitua a imagem de teste por sua imagem

4. Execute todas as células (Runtime → Run all)

### No Kaggle:
1. Abra: https://www.kaggle.com/code/codebameraziel/stable-video-diffusion-t4
2. Copy and Edit
3. Settings → GPU → T4
4. Runtime → Run all

## 📋 Requisitos

- GPU: T4 ou P100 (mínimo 12GB VRAM)
- PyTorch com suporte CUDA
- Internet (para download do modelo ~10GB)

## 🔧 Configurações

| Parâmetro | Valor |
|-----------|-------|
| Modelo | stabilityai/stable-video-diffusion-img2vid-xt |
| Resolução | 512x384 (padrão) |
| FPS | 8 |
| Inference Steps | 8 |
| Frames | 12 |
| VRAM mínima | 12GB |

## 📁 Estrutura

```
video-diffusion-stable/
├── stable-video-diffusion.ipynb  # Notebook principal
├── README.md                     # Este arquivo
└── requirements.txt              # Dependências
```

## ⚙️ Dependências

```
diffusers[torch]
transformers
accelerate
einops
imageio[ffmpeg]
```

## 📝 Notas

- O Stable Video Diffusion é um modelo Image-to-Video (não usa prompt)
- Requer GPU com pelo menos 12GB de VRAM
- O offload automático gerencia a memória de forma otimizada
