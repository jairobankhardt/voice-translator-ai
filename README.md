# 🎤 Tradutor de Voz com IA (Português ↔ Inglês)

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)]()
[![OpenAI](https://img.shields.io/badge/OpenAI-Whisper-green.svg)]()

Este projeto implementa um **tradutor de voz baseado em Inteligência Artificial**, capaz de converter **fala em português para inglês e vice-versa**.

A solução combina tecnologias modernas de IA como **Whisper**, **ChatGPT** e **Text-to-Speech**, formando um pipeline completo de **Voice AI**.

---

# 🚀 Funcionalidades

✔ Gravação de voz diretamente pelo navegador

✔ Conversão de fala para texto usando **Whisper**

✔ **Detecção automática de idioma**

✔ **Tradução bidirecional (Português ↔ Inglês)**

✔ Tradução utilizando **ChatGPT (OpenAI)**

✔ Conversão de texto traduzido para áudio usando **Google Text-to-Speech**

✔ Pipeline completo de interação por voz

---

# 🧠 Arquitetura do Sistema

```id="arch1"
🎤 Entrada de voz
      ↓
Gravação de áudio (navegador)
      ↓
Whisper (Speech-to-Text)
      ↓
Detecção de idioma
      ↓
ChatGPT (Tradução PT ↔ EN)
      ↓
Google Text-to-Speech
      ↓
🔊 Saída em áudio
```

Este fluxo demonstra uma **arquitetura de IA multimodal**, integrando reconhecimento de fala, processamento de linguagem natural e síntese de voz.

---

# 🛠 Tecnologias Utilizadas

* **Python**
* **OpenAI Whisper** – Reconhecimento de fala
* **ChatGPT API (OpenAI)** – Tradução de linguagem
* **Google Text-to-Speech (gTTS)** – Síntese de voz
* **Google Colab** – Ambiente de desenvolvimento

---

# ▶️ Como Executar

A forma mais simples de executar este projeto é utilizando **Google Colab**.

Passos:

1. Abra o notebook no **Google Colab**
2. Insira sua **OpenAI API Key**
3. Execute todas as células do notebook
4. Fale no microfone quando solicitado

O sistema irá:

1. Gravar o áudio
2. Transcrever a fala
3. Detectar o idioma
4. Traduzir a frase
5. Gerar o áudio traduzido

---

# 💡 Exemplo

### Entrada (Português)

```id="ex1"
Onde fica o banheiro?
```

### Saída (Inglês)

```id="ex2"
Where is the bathroom?
```

---

# 🔑 Configuração da API Key

É necessário inserir sua **OpenAI API Key** no notebook:

```id="cmd3"
os.environ["OPENAI_API_KEY"] = "SUA_API_KEY"
```

Você pode gerar uma chave em:

https://platform.openai.com/api-keys

---

# 📊 Conceitos de IA Demonstrados

Este projeto demonstra diversos conceitos importantes de Inteligência Artificial:

* **Reconhecimento automático de fala (ASR)**
* **Detecção de idioma**
* **Tradução automática neural**
* **Modelos de linguagem (LLM)**
* **Text-to-Speech (TTS)**
* **Sistemas de IA multimodais**

---

# 🔮 Melhorias Futuras

Possíveis evoluções do projeto:

* Tradução em **tempo real**
* Suporte para **múltiplos idiomas**
* Interface web interativa
* Modo de **conversa contínua**
* Integração com aplicativos móveis

---

# 👨‍💻 Autor

Desenvolvido por **Jairo Bankhardt**

---
