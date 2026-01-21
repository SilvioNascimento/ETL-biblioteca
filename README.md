# ETL-biblioteca

## Sobre o projeto

Este repositório é destinado ao cumprimento do desafio da DIO, desenvolvendo uma pipeline de ETL com Python e IA generativa.

Foi utilizado um arquivo fictício de .csv, pois não tenho uma API disponível, que lista os usuários cadastrados em uma biblioteca, onde mostra o id de cada usuário, seu nome, categoria de livros em que mais gosta de ler e a quantidade de vezes em que leu os livros da categoria favorita.

O intuito deste pipeline consiste na IA de gerar uma mensagem para cada usuário de acordo com a quantidade de vezes que leram o livro. Se essa quantidade for menor do que foi informado como constante, ela lança uma mensagem de apelo, pedindo para continuar lendo. Se for igual a quantidade na constante, o parabeniza e incentiva a continuar com este desempenho. E se a quantidade for maior, lançe uma mensagem de comemoração.

## Estrutura de Pastas

```text
/doc        # Documentação auxiliar do README.md
/files      # Armazena arquivos que, no momento, se comportam como extração e armazenamento de dados
/icon       # Armazena ícones utilizados na aplicação
/images     # Guarda imagens para a documentação deste projeto
/src        # Código-fonte principal da pipeline
```

## Tecnologias Utilizadas

- Linguagem de Programação: Python 3.12.2;
- Ambiente/Orquestração: Jupyter Notebooks;
- Inteligência Artificial: Open AI (Substituindo pela Gemini)
- Manipulação de Dados: Pandas
- Desenvolvimento de Gráfico: Matplotlib

## Rodando Localmente

- clonar o repositório:

    ```bash
    git clone https://github.com/SilvioNascimento/ETL-biblioteca.git
    ```

- Instalar o ambiente virtual e executar:

    1. [Acesse por este link](doc/README_VENV.md) para verificar passo a passo de como configurar o ambiente virtual do python e criar uma kernel;
    2. [Acesse por este link](doc/README_ENV.md) para configurar a chave da IA da Gemini;
    3. Após ler e realizar os passos informados nos documentos disponibilizados por link acima, vá na pasta `src` e abra o _main.ipynb_ para executar;

## Funcionalidade

- A pipeline realiza o processo de integração de dados (ETL) que extrai os dados no arquivo .csv, limpa estes dados e depois o armazena no arquivo final, além de exibir um gráfico com os dados tratados e carregados.
