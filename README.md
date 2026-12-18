# Respostas de IA com Áudio

**Categoria:** Python · IA generativa · Síntese de voz
**Status:** Protótipo de estudo

## Visão geral

Exemplo de aplicação de terminal que recebe uma pergunta, consulta um modelo de linguagem e transforma a resposta em fala usando Google Text-to-Speech (gTTS). O código arquivado salva o resultado como arquivo MP3.

## Recursos demonstrados

- Entrada de perguntas pelo terminal.
- Consulta a um modelo Llama por API.
- Conversão de texto em áudio em português.
- Áudio opcional via Google gTTS em pasta temporária exclusiva. Feche o reprodutor antes de confirmar a remoção.

## Tecnologias

- Python
- SDK `openai`
- gTTS
- NVIDIA NIM

## Material e execução

O exemplo revisado está em [MATERIAL-ORIGINAL.txt](./MATERIAL-ORIGINAL.txt). Para testar, instale `openai` e `gTTS`, configure a chave de API no ambiente local e execute o exemplo em um ambiente com suporte à reprodução de áudio. O nome histórico do repositório menciona MP4, mas o exemplo documentado gera MP3.
