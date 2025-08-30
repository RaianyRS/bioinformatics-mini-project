# Projeto de Bioinformática

Este repositório contém um script em Python desenvolvido para trabalhar com sequências genômicas no formato **GenBank** utilizando a biblioteca [Biopython](https://biopython.org/).

## Arquivo principal
- `ProjetoBI.py`

## Funcionalidades do script
O programa realiza as seguintes tarefas:
1. **Leitura de ficheiros GenBank** (`ls_orchid.gbk.txt`).
2. **Conversão para formato FASTA** (`orchid_sequences.fasta`).
3. **Exibição de informações sobre as sequências**:
   - IDs
   - Tamanho das sequências
   - Primeiros nucleótidos
4. **Contagem de nucleótidos** (A, T, G, C).
5. **Cálculo do conteúdo GC%**.
6. **Busca de motivos específicos** (exemplo: `ATG`) e suas posições na sequência.

## Requisitos
- Python 3.11.4
- [Biopython](https://biopython.org/)
  
Instalação da dependência principal:
```bash
pip install biopython
