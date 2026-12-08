# Yan-Studio
言 Yán Studio 2.0

Estúdio minimalista de estudos de idiomas projetado para ajudar você a organizar a rotina e colocar os conteúdos em dia, seguindo trilhas estruturadas de exames de proficiência (Mandarim HSK 3.0 — Níveis 1 e 2 e Japonês JLPT N5, com arquitetura modular para criar novas trilhas).

👉 Acesse e teste no navegador: https://bantunes-git.github.io/Yan-Studio/

Principais Funcionalidades

☀ Hoje & Plano ("Colocar em Dia")

Assistente de Recuperação: informe quantos dias ficaram acumulados e o plano redistribui a carga extra ao longo de 7 dias, equilibrando Revisão Prioritária, Conteúdo Novo e Prática Ativa.

Timer de Foco Silencioso: cronômetro integrado que registra minutos reais de estudo no seu histórico.

Lembrete Diário Visual: alerta configurável no horário escolhido caso você ainda não tenha estudado no dia.

📋 Aulas & Tarefas do Professor

Cadastre as listas de palavras passadas em aula com data limite — o app calcula automaticamente o ritmo diário recomendado até a próxima aula.

Preenchimento inteligente: estruture manualmente ou use o botão ✨ Preencher com IA para gerar Hanzi/Kanji, Pinyin/leitura, tradução, contagem de traços e 3 níveis de frases.

Integração automática com os Flashcards SRS e geração dinâmica de exercícios de Gramática e Leitura específicos para cada aula.

📖 Trilha Estruturada + Estúdio de Prática

Mandarim (HSK 3.0): 26 unidades cobrindo vocabulário essencial de HSK 1 e HSK 2.

Arquitetura Modular Multilíngue: já inclui trilha de Japonês (JLPT N5) e permite criar novas trilhas para qualquer idioma e exame (TOEFL, TOPIK, DELE, DELF, etc.).

Ao abrir qualquer unidade ou tarefa, você acessa 6 modos de treino focados naquele conteúdo:

Vocabulário: quiz interativo com áudio nativo normal (1.0x) e lento (0.7x).

Gramática: montagem de frases em blocos na ordem correta.

Leitura: diálogos e frases com opção de exibir/ocultar leitura e tradução + perguntas de compreensão.

Escrita (Caderno Físico): grade caligráfica Tian Zi Ge (田字格) com opção de ocultar o modelo para testar a memória no caderno real e rascunho digital opcional.

Pronúncia: seletor de microfone, medidor de volume ao vivo (VU Meter), gravador local para comparar sua voz com a referência nativa e checagem por reconhecimento de voz (Web Speech API).

Atividades + Tutor IA: produção escrita com feedback de naturalidade e gramática.

🗂 Flashcards SRS em 2 Etapas Independentes

Etapa 1 — Memória da Palavra (SM-2 real): avalia se você lembra leitura e significado do termo isolado, calculando automaticamente o próximo intervalo de revisão.

Etapa 2 — Uso em Contexto Adaptativo: avalia separadamente a compreensão da palavra dentro de uma frase (Simples, Intermediário ou Desafiador), simplificando ou elevando o nível da próxima frase conforme o seu desempenho.

📊 Progresso, Histórico & Portabilidade

Comparativo visual entre Memória de Palavras e Compreensão em Frases.

Heatmap de constância dos últimos 56 dias e histórico cronológico de sessões.

Backup em JSON: exporte e restaure todo o seu progresso facilmente no PC ou no celular.

▶ Modo Demo Automática (para Apresentações e Vídeos)

Tour interativo com câmera de zoom/pan suaves, cursor animado, digitação ao vivo e suporte aos formatos 16:9, 9:16 (Reels/TikTok) e Tela Cheia.

Roda em ambiente isolado (sandbox) e restaura 100% dos seus dados originais ao encerrar.

Como testar e usar no dia a dia

Sem cadastro e privado: o aplicativo roda 100% no navegador em um único arquivo (index.html). Todos os dados ficam salvos localmente no seu dispositivo (localStorage).

Usar no celular como app: abra o link no Chrome (Android) ou Safari (iOS) e toque em "Adicionar à tela inicial".

Áudio e microfone: ao testar a aba de Pronúncia, permita o acesso ao microfone no navegador. Caso o reconhecimento automático oscile em algum navegador, use o Gravador Local para ouvir e comparar sua pronúncia lado a lado com o áudio nativo.

Recursos com IA (✨ — opcional): o app funciona integralmente sem chave de API (usando preenchimento local). Para ativar geração de frases inéditas, preenchimento automático completo e Tutor IA, clique em ⚙ Configurações & API dentro do app e informe sua chave pessoal do Google AI Studio (ela fica salva apenas no seu navegador).

Como rodar localmente

Não há etapa de build ou dependências para instalar:

Baixe ou clone este repositório.

Abra o arquivo index.html diretamente no navegador (ou sirva localmente com qualquer servidor estático, como npx serve ., para usar microfone em localhost).

Tecnologias utilizadas

HTML5, CSS3 e JavaScript puro (arquivo único autossuficiente)

Tailwind CSS via CDN

Web Speech API (Síntese de voz nativa e Reconhecimento de fala)

MediaRecorder & Web Audio API (Gravador local e medidor VU)

Algoritmo de repetição espaçada SM-2 + persistência em localStorage

Integração opcional client-side com Google Gemini API
