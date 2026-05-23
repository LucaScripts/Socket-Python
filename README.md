<div align="center">

# Socket Python

> Transferência de arquivos via socket TCP com Python — cliente e servidor.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## Sobre o Projeto

Implementação simples de **comunicação via socket TCP** em Python, demonstrando como enviar e receber arquivos entre um cliente e um servidor em rede local.

---

## Estrutura

```
Socket-Python/
├── Cliente/
│   └── Cliente.py     # Conecta ao servidor e solicita o arquivo
└── Servidor/
    └── Servidor.py    # Aguarda conexão e envia o arquivo
```

---

## Como Usar

### 1. Inicie o Servidor

```bash
cd Servidor
python Servidor.py
```

O servidor ficará ouvindo na porta `7777` por uma conexão.

### 2. Execute o Cliente

```bash
cd Cliente
python Cliente.py
```

O cliente se conecta ao servidor, informa o nome do arquivo desejado e recebe os dados.

---

## Requisitos

- Python 3.x
- Módulo `socket` (nativo da biblioteca padrão — sem instalação extra)

---

## Como Funciona

```
Cliente                    Servidor
  |                            |
  |--- conecta porta 7777 ---> |
  |--- envia nome do arquivo ->|
  |<-- recebe bytes do arquivo-|
  |                            |
```

1. O servidor abre um socket TCP e aguarda conexão
2. O cliente conecta e envia o nome do arquivo
3. O servidor lê o arquivo e transmite os bytes
4. O cliente recebe e salva o arquivo

---

<div align="center">

*Feito por [LucaScripts](https://github.com/LucaScripts)*

</div>
