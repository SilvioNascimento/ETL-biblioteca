# Guia de configuração: API IA Generativa

Este guia irá lhe mostrar passo a passo de como gerar uma chave de uma IA de sua escolha e informar na pipeline

## 1. Gerar Chave da API

1. Acesse o site: [Google AI Studio](https://aistudio.google.com/);

2. Faça login com sua conta Google;

3. No menu lateral esquerdo (ou no topo), clique no botão azul ou link escrito "Get API key";

4. Clique em "Create API key";

5. Selecione um projeto existente ou clique em "Create API key in new project";

6. Copie a chave gerada (ela começa com AIza...).

## 2. Criar o arquivo `.env`

1. Vá para o VS Code, na raiz do seu projeto (a pasta principal onde estão o `requirements.txt` e a pasta `.venv`).

2. Clique com o botão direito na área vazia do explorador de arquivos e selecione "**New File**" (Novo Arquivo).

3. Nomeie o arquivo exatamente como: `.env` (apenas ponto e env, sem nome antes).

4. Dentro dele, escreva o nome da variável (deve escrever o nome da variável igual o que está no exemplo) e cole sua nova chave:

    ```TOML
    GEMINI_API_KEY=ColeSuaChaveNovaAquiSemEspacos
    ```

    **OBS1:** Não use aspas, não use espaços antes ou depois do sinal de igual

    **OBS2:** O motivo de escrever a variável da mesma forma do exemplo é porque a pipeline o chama pelo mesmo nome, de acordo com a imagem abaixo:

    ![Imagem 2](../images/Imagem_02.png)

[Voltar para README.md](../README.md)