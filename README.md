# Luna

> Assistente pessoal de voz que roda no seu computador: ouve a palavra "Luna", entende o pedido com um LLM local e executa ações no sistema.

![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![LLM](https://img.shields.io/badge/LLM-Qwen%202.5%201.5B%20(Ollama)-purple) ![STT](https://img.shields.io/badge/STT-Faster--Whisper-teal) ![Plataforma](https://img.shields.io/badge/plataforma-Linux%20%7C%20Windows-lightgrey)

## Sumário

- [Sobre](#sobre) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Requisitos](#requisitos)
- [Instalação](#instalação) · [Uso](#uso) · [Configuração](#configuração) · [Testes](#testes)
- [Estrutura do projeto](#estrutura-do-projeto) · [Licença](#licença)

## Sobre

A Luna fica ouvindo o microfone até escutar a palavra de ativação. Então transcreve a fala com o
Faster-Whisper, consulta a memória de longo prazo, pede a resposta a um modelo de linguagem leve
rodando no Ollama e, conforme a intenção, executa uma ação no sistema e responde em voz.
Transcrição e LLM rodam localmente; a voz de resposta usa o Edge-TTS.

## Funcionalidades

- Ativa por voz com a palavra "Luna" e calibra o microfone na primeira execução.
- Transcreve localmente com Faster-Whisper.
- Responde com Qwen 2.5 1.5B via Ollama (respostas curtas, ~1 s).
- Lembra preferências e conversas em um vault Obsidian com busca vetorial (ChromaDB).
- Reconhece rostos e descreve a câmera (opcional, modelo `moondream`).
- Fala em português com a voz neural `pt-BR-ThalitaMultilingualNeural`.
- Executa ações no sistema:

| Categoria | Ações | Exemplo falado |
| :--- | :--- | :--- |
| Web | Abrir sites, pesquisar | "Luna, pesquisa no Google sobre WebRTC" |
| Aplicativos | Abrir e fechar programas | "Abre o Spotify" / "Mata o processo do Chrome" |
| Sistema | Volume, brilho, captura de tela, energia | "Aumenta o volume" / "Tira um screenshot" |
| Automação | Área de transferência, timer, rede | "Timer de 10 minutos" / "Qual meu IP?" |
| Terminal | Comandos autorizados | "Roda git status no terminal" |

## Arquitetura

```mermaid
flowchart TD
    MIC[Microfone] --> WW["Wake word: 'Luna'"]
    WW --> STT["Faster-Whisper (local)"]
    STT --> ORQ[Orquestrador]
    ORQ <--> MEM["Memória<br/>Obsidian + ChromaDB"]
    ORQ <--> LLM["Qwen 2.5 1.5B<br/>Ollama"]
    ORQ --> ACT[Executor de ações]
    ORQ --> TTS[Edge-TTS]
    ACT --> SO[Sistema operacional]
    TTS --> SPK[Alto-falante]
```

## Requisitos

- Python 3.10 ou superior.
- [Ollama](https://ollama.com/) com o modelo `qwen2.5:1.5b` (o `install_ollama.sh` instala).
- Internet para a voz de resposta (Edge-TTS).
- **Linux:** `xdotool`, `xclip`, `alsa-utils` (`amixer`).
- **Windows:** suporte a `pyautogui` (API Win32).
- Opcional: webcam, para o módulo de visão.

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/VituColombo0/Luna.git
   ```

2. Rode o instalador (Linux):

   ```bash
   cd Luna && chmod +x install.sh && ./install.sh
   ```

   No Windows, rode `install.bat`.

O instalador cria o ambiente virtual, instala as dependências, prepara o modelo no Ollama e gera
`config/config.yaml` com o seu perfil.

Para instalar só uma parte, use os arquivos separados: `requirements-core.txt`,
`requirements-memory.txt`, `requirements-vision.txt` ou `requirements-full.txt`.

## Uso

```bash
./start.sh
```

Em segundo plano, sem terminal visível:

```bash
./start.sh --headless
```

No Windows, use `start.bat`.

| Atalho | Ação |
| :--- | :--- |
| `Ctrl+Shift+L` | Mostra/esconde o terminal da Luna |
| `Ctrl+Shift+Q` | Encerra a Luna |

## Configuração

O arquivo é `config/config.yaml` (modelo em [config/config.example.yaml](config/config.example.yaml)).

| Opção | Padrão | Descrição |
| :--- | :--- | :--- |
| `user.name` / `user.nickname` / `user.bio` | — | Como a Luna te chama e o que sabe sobre você |
| `llm.model` | `qwen2.5:1.5b` | Modelo de conversa no Ollama |
| `llm.vision_model` | `moondream` | Modelo de visão |
| `llm.temperature` | `0.7` | Criatividade da resposta |
| `voice.wake_word` | `luna` | Palavra de ativação |
| `voice.stt_model` | `base` | Tamanho do modelo Whisper |
| `voice.tts_voice` | `pt-BR-ThalitaMultilingualNeural` | Voz da resposta |
| `vision.enabled` | `true` | Liga a câmera e o reconhecimento de rosto |
| `memory.vault_path` | `data/obsidian` | Pasta do vault de memória |
| `actions.allow_system_commands` | `true` | Permite comandos de sistema |
| `actions.allowed_paths` | `~`, `~/Documents`… | Pastas em que a Luna pode mexer |

> [!WARNING]
> Com `allow_system_commands: true` a Luna executa comandos de terminal por voz. Deixe
> `allowed_paths` restrito ao necessário.

## Testes

Teste o hardware antes de iniciar a assistente completa:

```bash
python test_mic.py
```

```bash
python test_wake_word.py
```

```bash
python test_whisper.py
```

Mostram, respectivamente, o nível do microfone, se a palavra "Luna" é detectada e o tempo e a
qualidade da transcrição.

## Estrutura do projeto

```text
Luna/
├── luna/
│   ├── __main__.py      # ponto de entrada
│   ├── core/            # orquestrador e atalhos globais
│   ├── brain/           # cliente do Ollama
│   ├── voice/           # wake word, STT, TTS, calibração
│   ├── actions/         # ações no sistema operacional
│   ├── memory/          # memória Obsidian + ChromaDB
│   ├── vision/          # câmera e reconhecimento de rosto
│   ├── ui/              # exibição de status
│   └── utils/           # configuração e logs
├── config/              # config.example.yaml
├── data/                # rostos e memória (locais)
├── install.sh / install.bat / install_ollama.sh
├── start.sh / start.bat
└── test_mic.py, test_wake_word.py, test_whisper.py
```

## Equipe

Desenvolvido por Victor Colombo.

## Licença

Todos os direitos reservados (o repositório ainda não tem arquivo de licença).
