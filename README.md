# Templates Overleaf — PUC-Rio

Coleção de templates LaTeX para o Overleaf voltados a trabalhos acadêmicos da PUC-Rio.

## Templates disponíveis

| Template | Pasta | Público |
| --- | --- | --- |
| MBA em Inteligência Artificial Generativa e LLMs | [`templates/mba-ia-generativa-llms-puc-rio/`](templates/mba-ia-generativa-llms-puc-rio/) | Trabalhos das disciplinas da pós-graduação (ICA/PUC-Rio) |

## Como usar no Overleaf

1. Baixe este repositório (ou apenas a pasta do template desejado).
2. No Overleaf, crie um projeto com **New Project → Upload Project**, enviando um `.zip` da pasta do template; ou crie um projeto em branco e envie os arquivos preservando a estrutura de pastas.
3. Confirme que o documento principal é `main.tex` e que o compilador é **pdfLaTeX** (em **Menu → Compiler**).
4. Edite `config/metadados.tex`, os arquivos em `secoes/` e `referencias.bib`, e compile (**Recompile**).

Não há pacotes extras para instalar: todos os pacotes utilizados estão disponíveis no TeX Live do Overleaf. Para compilar localmente, use TeX Live completo e `latexmk -pdf main.tex`.

## Estrutura do repositório

```
.
├── images/                                    # logos institucionais originais (PUC-Rio e ICA)
└── templates/
    └── mba-ia-generativa-llms-puc-rio/        # template para trabalhos de disciplina
```

Cada pasta em `templates/` é autocontida: ao copiá-la para um projeto no Overleaf, o template funciona sem dependências externas.

## Imagens

A pasta `images/` reúne os arquivos originais das marcas utilizadas nos templates:

- `logo_hor.png` — logotipo horizontal da PUC-Rio (fundo transparente);
- `logo_ver.jpg` — logotipo vertical da PUC-Rio;
- `logo_ica_1.jpg` — logotipo do ICA/PUC-Rio (fundo azul);
- `logo_ica_2.png` — logotipo do ICA/PUC-Rio (versão reduzida).

Cada template mantém suas próprias cópias em `figuras/`, garantindo que a pasta do template seja autossuficiente no Overleaf.