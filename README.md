## Assistente Turístico de Voz Com Whisper e ChatGPT

### 🧾 Descrição:

Este é um projeto de um assistente de voz, para pessoas que desejam consultar as principais informações turísticas sobre um país de interesse. 
O programa é dividido em 6 etapas:
1. Interação com Usuário utilizando Python (Áudio e Texto) 🔊🧑
  <br>A etapa inicial consiste em uma interação através de um áudio e um texto.

2. Gravação de Áudio Com Python e JavaScript 🎤
  <br>A segunda etapa recebe o áudio do usuário sobre o país desejado e faz a gravação do mesmo.

3. Reconhecimento de Fala com Whisper (OpenAI) 🧠
  <br>A terceira etapa o áudio salvo é transcrito através da biblioteca Whisper.

4. Faz o Tratamento e Classificação do Input 📋
  <br>Na quarta etapa, o texto gerado é tratado e feito a verificação de uma lista. Essa lista (.txt) é de uma extração direta do github. 
  Nesse processo o input é analisado se é ou não um país.

5. Integração com a API da Gemini 💬
  <br>Na quinta etapa, o input é inserido em um contexto e enviado para a Gemini gerar a resposta e retorna o resultado.

6. Sintetizando a Resposta da Gemini Como Voz (gTTS) 🔊
  <br>A última etapa tranforma a resposta da IA em um áudio.

---
### 📚💻 Linguagem e API:

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

![Google Gemini](https://img.shields.io/badge/google%20gemini-8E75B2?style=for-the-badge&logo=google%20gemini&logoColor=white)

---
### 📋 Instrução de Uso:

Para a execução do projeto, devem ser instalados todas as bibliotecas e API.
Antes da execução da etapa 5, deve ser inserido a API KEY da Gemini.
Será necessário um microfone e uma saída de áudio para aproveitamento total do projeto.

---
### 🔗 Link do Projeto:

https://github.com/renanboaventuraduarte/python_assitente_de_voz
