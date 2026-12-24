# Template Overleaf — MBA em Inteligência Artificial Generativa e LLMs (ICA/PUC-Rio)

Template LaTeX para os trabalhos das disciplinas da pós-graduação **MBA em Inteligência Artificial Generativa e LLMs**, oferecida pelo **Laboratório de Inteligência Computacional Aplicada (ICA)** da **PUC-Rio**.

A formatação segue as normas da ABNT (NBR 14724, NBR 6023, NBR 6024, NBR 6027 e NBR 10520) e está adaptada para trabalhos de disciplina.

## Como usar no Overleaf

1. Baixe ou copie esta pasta (`mba-ia-generativa-llms-puc-rio/`).
2. No Overleaf, crie um projeto com **New Project → Upload Project**, enviando um `.zip` desta pasta; ou crie um projeto em branco e envie os arquivos preservando a estrutura de pastas.
3. Confirme que o documento principal é `main.tex` e que o compilador é **pdfLaTeX** (em **Menu → Compiler**). O Overleaf executa o BibTeX automaticamente.
4. Edite os arquivos indicados abaixo.
5. Compile (**Recompile**).

Não é necessário instalar pacotes adicionais: todos os pacotes utilizados estão disponíveis no TeX Live do Overleaf.

### O que editar

| Arquivo | Conteúdo |
| --- | --- |
| `config/metadados.tex` | Seu nome, título, subtítulo (opcional), disciplina, professor(a), cidade e ano. |
| `secoes/01-introducao.tex`, `secoes/02-desenvolvimento.tex`, `secoes/03-conclusao.tex` | Texto do trabalho (os arquivos já vêm com exemplos). |
| `referencias.bib` | Referências bibliográficas (entradas BibTeX). |
| `figuras/` | Imagens usadas no trabalho. |

Os arquivos em `config/` que não estão na tabela (`pacotes.tex`, `estilos.tex`, `capa.tex` e `identificacao.tex`) já estão configurados e não precisam ser alterados.

## Estrutura da pasta

```
mba-ia-generativa-llms-puc-rio/
├── main.tex                        # documento principal
├── config/
│   ├── pacotes.tex                 # pacotes carregados
│   ├── metadados.tex               # dados do trabalho (EDITAR)
│   ├── estilos.tex                 # identidade visual e formatação
│   ├── capa.tex                    # capa
│   └── identificacao.tex           # identificação do trabalho na primeira página
├── secoes/
│   ├── 01-introducao.tex           # conteúdo (EDITAR)
│   ├── 02-desenvolvimento.tex      # exemplos de citação, equação, código, tabela e figura
│   └── 03-conclusao.tex            # conteúdo (EDITAR)
├── referencias.bib                 # referências (EDITAR)
├── figuras/
│   ├── logo-puc-rio-horizontal.png
│   └── logo-ica.jpg
└── README.md
```

## Recursos do template

- **Capa institucional** com as marcas da PUC-Rio e do ICA, preenchida automaticamente a partir de `config/metadados.tex`.
- **Cabeçalho** com o nome do programa e número da página no canto superior direito. A capa é contada, mas não é numerada.
- **Títulos de seção** em negrito e caixa-alta (seção primária), conforme a ABNT.
- **Citações e referências** no sistema autor-data da ABNT (pacote `abntex2cite`, compilado com BibTeX):
  - `\cite{chave}` gera `(SOBRENOME, ano)`;
  - `\citeonline{chave}` gera `Sobrenome (ano)`;
  - a lista final de referências é gerada a partir de `referencias.bib`.
- **Figuras e tabelas** com legenda acima (travessão e rótulo em negrito) e indicação de fonte logo abaixo, com o comando `\fonte{...}`.
- **Listagens de código** com destaque de sintaxe (estilos `python` e `padrao`), numeração de linhas e suporte a acentos.
- **Equações** numeradas com `equation`, `\label` e `\eqref`.
- **Elementos opcionais** prontos para descomentar em `main.tex`: resumo, sumário e apêndice.

## Exemplos de uso

### Figura

Coloque a imagem em `figuras/` e use:

```latex
\begin{figure}[htbp]
  \centering
  \caption{Descrição da figura}
  \label{fig:minha-figura}
  \includegraphics[width=0.6\linewidth]{figuras/minha-imagem.png}
  \fonte{Fonte: Elaborada pelo autor (2026).}
\end{figure}
```

A legenda fica acima da imagem (posicione o `\caption` antes do `\includegraphics`). No texto, referencie com `Figura~\ref{fig:minha-figura}`.

### Tabela

```latex
\begin{table}[htbp]
  \centering
  \caption{Descrição da tabela}
  \label{tab:minha-tabela}
  \begin{tabular}{lcc}
    \toprule
    Coluna 1 & Coluna 2 & Coluna 3 \\
    \midrule
    Valor A  & 10       & 20       \\
    Valor B  & 30       & 40       \\
    \bottomrule
  \end{tabular}
  \fonte{Fonte: Elaborada pelo autor (2026).}
\end{table}
```

### Código

```latex
\begin{lstlisting}[style=python, caption={Descrição do código}, label={lst:meu-codigo}]
def exemplo(nome: str) -> str:
    return f"Olá, {nome}!"
\end{lstlisting}
```

Use `style=python` para Python ou `style=padrao` para outras linguagens e para blocos sem linguagem. No texto, referencie com `Listagem~\ref{lst:meu-codigo}`.

### Citação e referência

Cadastre a referência em `referencias.bib`:

```bibtex
@book{knuth1984texbook,
  author    = {Knuth, Donald E.},
  title     = {The {\TeX}book},
  year      = {1984},
  address   = {Reading},
  publisher = {Addison-Wesley}
}
```

E cite no texto com `\citeonline{knuth1984texbook}` ou `\cite{knuth1984texbook}`. A lista final é montada automaticamente no fim do documento.

## Elementos opcionais

Todos estão comentados em `main.tex`; para ativar, remova o `%` do início das linhas indicadas.

- **Resumo**: descomente o bloco `\begin{resumo} ... \end{resumo}` e a linha `\newpage` logo depois. Preencha o texto e as palavras-chave com `\palavraschave{...}`.
- **Sumário**: descomente `\tableofcontents` e a linha `\newpage` seguinte. Recomendado para trabalhos com mais de 10 páginas.
- **Apêndices**: descomente `\apendices` e `\input{secoes/99-apendice}`, crie o arquivo `secoes/99-apendice.tex` e escreva seções normalmente com `\section{Título do apêndice}`.
- **Novas seções**: crie arquivos em `secoes/` e inclua-os em `main.tex` com `\input{secoes/nome-do-arquivo}`.

## Personalização

- **Subtítulo vazio**: em `config/metadados.tex`, use `\newcommand{\subtitulo}{}` (ou apague o texto entre chaves).
- **Cores e fontes**: as cores institucionais estão definidas em `config/estilos.tex` (`azulica`, `tealica`, `azulprofundo`, `amarelopuc`).
- **Compilação local** (opcional): requer TeX Live completo; rode `latexmk -pdf main.tex` dentro da pasta do template. Os pacotes usados são `abntex2` (inclui `abntex2cite`), `babel-portugues`, `psnfss`, `inconsolata`, `upquote`, `textcase`, `microtype`, `indentfirst`, `etoolbox`, `booktabs`, `caption`, `enumitem`, `float`, `listings`, `amsmath`/`amsfonts`, `fancyhdr`, `titlesec` e `hyperref`.
