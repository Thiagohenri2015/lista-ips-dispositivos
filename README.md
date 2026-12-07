# Lista de IPs de Dispositivos

Aplicativo desktop em Python para padronizar o registro dos endereços IP dos equipamentos instalados em clientes.

## Funcionalidades

- Cadastro e edição de dispositivos por categoria: interfones, leitores faciais, LPR, controladoras, computadores, Raspberry/Orange Pi, antenas TAG, leitores biométricos, câmeras, roteadores e outros
- Abertura da página do equipamento no navegador ao clicar no IP
- Geração de relatório em PDF com a lista de IPs

## Tecnologias

Python · CustomTkinter · Pillow · ReportLab · PyInstaller

## Como executar

Na pasta do projeto:

```bash
pip install -r requirements.txt
python main.py
```

Os dados são gravados em arquivos de texto na pasta `data/`.

## Gerar o executável

```bash
pyinstaller main.spec
```

O resultado é criado em `dist/`.
