# Programa Certo

Projeto recriado do zero para gerar certificados `.docx` a partir de:

- modelo Word do certificado;
- pasta do servidor com a lista mestre de gabaritos;
- planilha anual de instrumentos;
- dados digitados pelo usuario.

## Regras principais desta versao

- a pasta de gabaritos pode ser uma pasta do servidor;
- o programa procura automaticamente o arquivo anual mais recente dentro dela;
- a busca do gabarito usa o workbook completo:
  - `Cadastro`
  - `Gab. Dimensionais`
  - `Gab. Normativos e aprov padrão`
- a aba `Cadastro` e a base principal do certificado;
- a aba `Gab. Dimensionais` complementa resultados numericos;
- gabaritos usados como padrao podem ser informados no mesmo campo de instrumentos;
- o certificado usa `Cambria`, tamanho `10` e alinhamento central para o texto inserido.

## Como executar

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

## Formato de entrada dos instrumentos

Exemplos aceitos:

```text
BMPQ288 externo, BMPQ288 ressalto, GAB-22C, GAB-155D, GAB-635B
BMPQ288|externo, BMPQ288|interno, GAB-22C
```

## Campo de instrumentos manuais

Formato:

```text
codigo | descricao | incerteza | certificado | vencimento | modo
```
