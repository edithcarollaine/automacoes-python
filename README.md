# Automações em Python

Coleção de automações para tarefas repetitivas de escritório: cadastros a partir de planilhas, certificados em lote e coleta de dados da web.

| Pasta | O que faz | Bibliotecas |
| --- | --- | --- |
| [`cadastros-por-planilha/`](cadastros-por-planilha) | Lê uma planilha do Excel e preenche os cadastros automaticamente, simulando teclado e mouse. | openpyxl, pyautogui, pyperclip |
| [`certificados-em-lote/`](certificados-em-lote) | Gera um certificado para cada pessoa de uma planilha, a partir de um modelo de imagem. | Pillow, openpyxl |
| [`certificado-manual/`](certificado-manual) | Interface gráfica para gerar certificados um a um, digitando os dados. | Pillow, PySimpleGUI |
| [`coleta-de-dados-web/`](coleta-de-dados-web) | Coleta informações de um site e salva tudo numa planilha nova. | Selenium, openpyxl |

## Como rodar

```bash
pip install openpyxl pyautogui pyperclip pillow PySimpleGUI selenium
cd certificados-em-lote
python app.py
```

Entre na pasta da automação antes de rodar: cada script procura as planilhas e imagens na própria pasta.

## Origem

Projetos feitos a partir de tutoriais da série "Projeto para Freelancer" e adaptados por mim. Os links de cada tutorial estão no README de cada pasta.