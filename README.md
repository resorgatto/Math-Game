# 🧮 Python Math Game

Um jogo de console interativo desenvolvido em Python para praticar operações matemáticas básicas. O projeto utiliza **Orientação a Objetos** para gerenciar a lógica de dificuldade, geração de cálculos e validação de resultados.

## 📋 Funcionalidades

* **Níveis de Dificuldade Progressivos:**
    * *Nível 1:* Números de 0 a 10
    * *Nível 2:* Números de 0 a 100
    * *Nível 3:* Números de 0 a 1.000
    * *Nível 4:* Números de 0 a 10.000
    * *Nível 5+:* Números de 0 a 100.000
* **Operações Aleatórias:** O sistema gera automaticamente operações de **Soma**, **Subtração** ou **Multiplicação**.
* **Sistema de Pontuação:** Acompanhe quantos acertos consecutivos você consegue.
* **Feedback Instantâneo:** O jogo mostra a resposta correta imediatamente após um erro.

## 📂 Estrutura de Arquivos

Para que o sistema de importações do Python funcione corretamente (`from models.calcular ...`), organize seus arquivos da seguinte forma:

```text
math-game/
│
├── game.py            # Arquivo principal para iniciar o jogo
├── teste.py           # Script simples para testar a instância da classe
└── models/            # Diretório de módulos
    ├── __init__.py    # (Opcional) Indica que é um pacote Python
    └── calcular.py    # Classe contendo a lógica do jogo

```

## 🛠️ Tecnologias

* **Linguagem:** Python 3.x
* **Conceitos:** POO (Programação Orientada a Objetos), Type Hinting, Recursividade.

## 🚀 Como Executar

1. Certifique-se de ter o Python instalado.
2. Crie a pasta `models` e coloque o arquivo `calcular.py` dentro dela.
3. Coloque o arquivo `game.py` na raiz do projeto (fora da pasta `models`).
4. Abra o terminal na pasta raiz e execute:

```bash
python game.py

```

## 🎮 Exemplo de Uso

```text
Informe o nível de dificuldade desejado [1 a 4]: 1
Informe o resultado para a seguinte operação: 
7 + 2 = ?
9
Resposta correta!
7 + 2 = 9
Você tem 1 ponto(s).

Deseja continuar? [S/N]: S

```

## 🧪 Testando a Lógica

Para verificar se a classe `Calcular` está instanciando corretamente sem iniciar o loop do jogo, execute o arquivo de teste:

```bash
python teste.py

```
