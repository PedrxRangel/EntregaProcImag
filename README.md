# PathoShift-CRC: filtro de mediana e normalização de luminosidade

Trabalho final de Processamento de Imagens: Pedro Rangel, Thiago Alves, Luiz Azeredo e João Carneiro.
Sem finalidade clínica.

| O quê | Onde |
|---|---|
| Relatório | [`relatorio.pdf`](relatorio.pdf) |
| Código, instruções e resultados | [`projeto/`](projeto/) (comece pelo [`projeto/README.md`](projeto/README.md)) |
| Predições da proposta (entrega) | `projeto/predictions_validation.csv` e `projeto/predictions_robustness.csv` |

## Como reproduzir

1. Coloque o pacote oficial `PathoShift-CRC-images/` (não incluído aqui) na raiz deste repositório, ao lado de `projeto/`.
2. Rode:

```bash
cd projeto
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
python reproduzir.py
```

Leva cerca de 10 minutos em CPU com 4 núcleos e gera exatamente os mesmos CSVs.
