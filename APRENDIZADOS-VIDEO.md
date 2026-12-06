# Aprendizados do vídeo "Modelei esse Canal Dark Viral em 10 Minutos no Claude + Skill Grátis"

Fonte: vídeo do canal **The Tyrons** (youtu.be/d_Mj1F9MbWk, 7min28s). Analisado pelos quadros da tela. O áudio não foi transcrito, porque o ambiente não tem modelo de transcrição. Por isso, o que está aqui vem do que aparece escrito na tela.

---

## 1. O que o vídeo mostra

**Canal modelado:** *Paper Billions*. É um "canal dark" (sem rosto) de minidocumentários em **animação 2D simples**: personagens cartunescos, traço limpo e cores chapadas. Os temas são escândalos de dinheiro, como "$2 Billion of Chips", "One Zipper. -$2 Trillion" e "Nvidia -$400B". Um vídeo de 10 dias tinha **3,1 milhões de views**, com o canal tendo só **17,6 mil inscritos**. Segundo o vídeo, o nicho ainda é **pouco explorado em 2026**.

**Ferramenta:** uma skill do Claude chamada `documentario-2d-skill`, distribuída grátis pelo Telegram do autor. Toda a produção é feita **dentro de uma conversa com o Claude**, em 3 passos:

### Passo 1: Escolher a história
1. O Claude pesquisa e devolve **duas listas**:
   - **Lista 1: assuntos em alta.** Notícias quentes, que trazem pico de views.
   - **Lista 2: perenes.** "Conteúdo perene = rende por meses."
2. Você escolhe o tema. Em seguida, o Claude troca o **título genérico** por um **título que desperta curiosidade**:
   - Genérico: *"O Caso Banco Master Explicado"*
   - Com curiosidade: *"Por Que o Banco Master Ainda Assusta Brasília"*
3. Você escolhe **duração** e **ritmo**:

| Duração | Palavras (aprox.) |
|---|---|
| 1 min | 145 |
| 3 min | 435 |
| 5 min | 725 |
| 10 min | 1.450 |
| 12 min | 1.740 |

| Ritmo | Cortes | Câmera |
|---|---|---|
| **Rápido** (padrão) | 1 corte a cada **2 s** | movimentos curtos e *whip-pans*; ~155 palavras/min |
| Padrão | 1 corte a cada 3 s | mistura de movimentos flutuantes e cortes |
| Calmo | 1 corte a cada 4–5 s | movimentos longos |

4. **Roteiro com marcações.** O roteiro sai com tags que viram elementos visuais:
   - `[STAMP: NOV 2025]` é o carimbo de data/lugar na tela.
   - `[TITLE]` é o título do vídeo aparecendo depois do gancho.
   - `[CARD] texto` é a frase de impacto em cartão na tela.
   - Um **esquete curto** em diálogo seco, por exemplo:
     "— O banco quebrou? / — Quebrou. / — E o dono? / — Tinha amigos."
   - **Uma metáfora visual** que vira o "objeto-herói". No exemplo: *"uma barraca que vende vales de limonada. Muitos vales. Só que não tem limão."*
   - No final vêm a **contagem de palavras** e a **checagem de fatos com fontes**. O vídeo pergunta: "as informações estão certas?"
5. Você pede ajustes no chat (por exemplo, "quero mudar o hook") e depois **aprova o roteiro**.

### Passo 2: Narração (ElevenLabs)
- O Claude entrega **instruções de leitura**: tom ágil, seco e analítico, a ~155 palavras/min. As falas do esquete são mais planas e lentas, com uma pausa antes da frase final. Há meio segundo de respiro antes de cada `[CARD]`. Números são lidos por extenso.
- No ElevenLabs, a configuração é: voz em português do Brasil, **modelo multilíngue (v2)** e **estabilidade média**, "para soar natural e sem exagero".
- **Apague as tags** (`[TITLE]`, `[STAMP]`, `[CARD]`) antes de gerar, senão a voz lê as tags em voz alta.
- Gere **duas versões** da fala, escute as duas e fique com a melhor.
- **Detalhe importante:** para **monetizar** no YouTube, o áudio precisa vir de um **plano pago** do ElevenLabs.

### Passo 3: Cenas e animação
1. Você manda o mp3 para o Claude.
2. O Claude **sincroniza pelas pausas da voz**: localiza onde cada frase começa e termina.
3. O Claude gera a **ficha de personagens** numa única imagem com:
   - o protagonista em **frente, 3/4, perfil e costas**;
   - **expressões** (neutro, feliz, surpreso, preocupado, seco, pânico);
   - **poses** (falando, apontando, segurando objeto, andando, dando de ombros);
   - o **elenco de apoio** genérico, sem semelhança com pessoas reais;
   - o **objeto-herói** (a barraca de limonada);
   - a **paleta de cores** em amostras.
4. O Claude monta o **storyboard** (uma grade de quadros) e **renderiza o vídeo final**. A skill usa Three.js e Remotion para cenários com "câmera flutuante". Na nuvem, renderizar fica lento acima de uns 3 minutos de vídeo. A recomendação do vídeo é renderizar no próprio computador.
5. Resultado: cenas 2D como pista de aeroporto com jatinho, sala da PF com caixas "CASO MASTER", barraca LIMONADA, fachada do banco "FECHADO" com contador "INVESTIDORES 762.329" e prédio do Banco Central.

### Fechamento do vídeo
Checklist "como você viu": **Tema → História → Narração → Animação**. Depois vêm o CTA para baixar a skill e o pedido de comentário.

---

## 2. O que aplicar no **Podcast Jesus vs. Diabo**

| Lição do vídeo | Como usar aqui |
|---|---|
| **Duas listas de temas** (em alta + perenes) | Manter uma pauta perene (ansiedade, perdão, dinheiro, solidão, vícios, sentido da vida) e encaixar temas quentes da semana (polêmicas, datas como Natal e Páscoa, notícias). |
| **Título que desperta curiosidade** | Não usar "Jesus fala sobre ansiedade". Usar algo como "O Diabo Achou Que Tinha Vencido Essa Discussão". |
| **Duração por palavras** | O EP01 tem alvo de ~4–5 min, então o texto deve ter **~600–725 palavras** de fala a ~150 palavras/min. Contar antes de gravar. |
| **Ritmo de cortes definido antes** | Debate pede ritmo **Padrão** (1 corte a cada 3 s). Usar ritmo **Rápido** (2 s) nos momentos de tensão do Diabo. Já está previsto nos planos de `CENAS.md`. |
| **Tags no roteiro** | Adotar `[TITLE]`, `[CARD]` e `[STAMP]` no `ROTEIRO-EP01.md`. `[CARD]` serve para versículos na tela (ex.: Mt 11:28) e para frases de efeito de Jesus. |
| **Esquete seco** | Inserir trocas curtas e rápidas entre os dois, no estilo "— Ensaiou? / — Não. / — Dá pra ver.", para quebrar os blocos longos. |
| **Metáfora visual / objeto-herói** | Cada episódio ganha **um objeto** que resume a mensagem. No EP01, o **pirulito sem recheio** ou o **anestésico** do Diabo contra a **porta aberta** do Pai. |
| **Checagem de fatos** | Conferir **todas as citações bíblicas** (livro, capítulo, versículo e tradução) antes de gravar. |
| **Instruções de leitura por voz** | Escrever para cada personagem: Jesus fala calmo, grave e com pausas. O Diabo fala rápido, teatral e sarcástico. No ElevenLabs, usar duas vozes PT-BR bem diferentes, modelo multilíngue e estabilidade média. Apagar as tags antes de gerar. |
| **Plano pago para monetizar** | Se a voz for do ElevenLabs, assinar plano pago antes de publicar com monetização. |
| **Ficha de personagens completa** | Ampliar `PERSONAGENS.md` e as imagens com **frente / 3/4 / perfil / costas**, **6 expressões** e **5 poses** de cada um, para manter a consistência entre planos. |
| **Sincronia pelas pausas** | Gravar a voz **primeiro**. Depois cortar os planos de `CENAS.md` no tempo das frases. |
| **CTA + comentário fixado** | Fechar cada episódio com uma pergunta ("De que lado você ficou?") e fixar um comentário com o link da próxima parte. |

### Diferença de estilo
O vídeo usa **2D simples**, que é barato, rápido e escalável. Este projeto mira **3D cinematográfico**. Uma opção prática: manter o 3D nos planos-chave (abertura, plano duplo, clímax da luz) e usar o fluxo do vídeo (roteiro → voz → sincronia → cortes por ritmo) para produzir mais episódios com consistência.
