# Curso de Machine Learning 2025 — DATA ICMC / USP

Projetos práticos em Python, apostilas e slides desenvolvidos ao longo do **Curso de Machine Learning 2025**, organizado pelo grupo de extensão **DATA ICMC** da **Universidade de São Paulo (USP — Instituto de Ciências Matemáticas e de Computação, São Carlos)**, sob coordenação do Prof. Renato Moraes Silva (março a junho de 2025 · 10 horas).

- **Aluno:** Ricardo Oliveira Junqueira Leite
- **Certificado:** [`docs/certificado.pdf`](docs/certificado.pdf)
- **Organização do curso:** `data@icmc.usp.br` · `@data.icmc` · `data.icmc.usp.br`

## Estrutura do Repositório

| Pasta | Aula / Tema | Conteúdo Principal |
| :--- | :--- | :--- |
| `01-introducao-perceptron/` | Aula 1 – Introdução e Perceptron | Nota de referência (`PerceptronBase` disponível na Aula 2) |
| `02-sgd-bag-of-words/` | Aula 2 – SGD e Bag of Words | `Model.py`, `BagOfWords.py`, `AnaliseSentimento.py`, `Comparacao.py`, `LoadDataset.py`, `visualizacao.py`, `datasets/`, `apostila.pdf` |
| `03-regressao-linear-polinomial/` | Aula 3 – Regressão Linear e Polinomial | `teste1.py`, `teste3.py`, `teste4.py`, `src/lib/` (`feature_map.py`, `gradients.py`, `plotting.py`) |
| `04-svm-kernel-trick/` | Aula 4 – SVMs e Kernel Trick | `aula4.py`, `generate.py` |
| `05-sistemas-recomendacao/` | Aula 5 – Sistemas de Recomendação | `knn.py`, `als.py`, `sig.py`, `functions.py`, `Amazon.csv`, `Slide.pptx` |
| `06-redes-neurais-mlp/` | Aula 6 – Redes Neurais (MLP) | `ANN.py`, `main.py` *(requer `dataset/train.csv` do MNIST)* |
| `07-cnn-yolov8/` | Aula 7 – CNNs e YOLOv8 | `detect_vru.py`, `yolov8n.pt`, `Slide.pdf`, `Apostila.pdf` *(requer vídeo `vru.mp4`)* |
| `docs/` | Certificação | `certificado.pdf` |

## Como Executar

1. Crie e ative um ambiente virtual e instale as dependências:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS (ou .venv\Scripts\activate no Windows)
   pip install -r requirements.txt
   ```
2. Execute os scripts dentro da pasta de cada aula para manter os caminhos relativos de datasets (`datasets/`, `Amazon.csv`, `yolov8n.pt`).

### Observações sobre Datasets Externos
- **Aula 6 (MLP):** `main.py` espera o arquivo MNIST `../dataset/train.csv` (não incluído no repositório).
- **Aula 7 (YOLOv8):** `detect_vru.py` usa `yolov8n.pt` (incluído) e espera um vídeo de entrada `vru.mp4` para gerar `saida_vru_detectado.mp4`.

## Otimizações e Correções Aplicadas

- **`02-sgd-bag-of-words/Model.py`:** corrigido o decaimento da taxa de aprendizado no `SGD` para usar o índice da iteração `t` em vez do total fixo `T`.
- **`03-regressao-linear-polinomial/src/`:** adicionados arquivos `__init__.py` em `src/` e `src/lib/` para garantir imports `from src.lib import ...`.
- **`05-sistemas-recomendacao/sig.py`:** corrigido erro de atribuição `=-` para subtração incremental `-=` na atualização das matrizes latentes `U` e `F`.
- **`06-redes-neurais-mlp/ANN.py`:** adicionada estabilidade numérica em `softmax` (subtração do máximo por coluna), proteção `np.clip` no `np.log` da cross-entropy e redução por linha (`axis=1, keepdims=True`) nos gradientes `db1` e `db2`.
- **Repositório:** estrutura padronizada (`01-...` a `07-...`), `.gitignore` atualizado para ignorar vídeos e artefatos locais, e `requirements.txt` adicionado.

## Licença

Consulte o arquivo [`LICENSE`](LICENSE) para mais informações.
