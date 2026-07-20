# Canal Dark — Pipeline Automático de Vídeos para YouTube

Automação em [n8n](https://n8n.io) que gera, monta e publica vídeos narrados no YouTube de forma 100% automática, uma vez por dia, sem edição manual. O canal é de histórias sombrias/mistérios não solucionados, narradas em capítulos (partes 1, 2, 3...) para manter o espectador voltando.

> Este repositório documenta a automação como estudo de caso: arquitetura, decisões de design, métricas reais de execução e os problemas encontrados (e ainda em aberto) ao longo do desenvolvimento. O workflow completo (sanitizado) está em [`workflow.json`](./workflow.json) e pode ser importado direto no n8n.

## Visão geral

Todo dia, no horário agendado, o pipeline:

1. Verifica numa planilha se existe uma história em andamento (série multi-partes) pendente de continuação.
2. Se não existir, pede pra uma IA (Claude Haiku) criar um tema novo, verificando contra os temas já usados no canal pra não repetir.
3. Gera o roteiro completo da parte do dia: título, descrição, tags, prompt de thumbnail e as cenas (narração + prompt de imagem por cena).
4. Manda esse roteiro pra um microsserviço de render próprio, que sintetiza a narração em áudio (TTS), gera as imagens de cada cena (via [Pollinations.ai](https://pollinations.ai), gratuito) e monta o vídeo final.
5. Baixa o vídeo pronto, gera a thumbnail, publica no YouTube e atualiza a planilha com o resultado (e o resumo da história, pra continuar amanhã).
6. Qualquer falha em qualquer etapa é capturada, registrada numa aba separada de erros na planilha, e a execução é interrompida de forma visível — nunca falha silenciosamente.

**Custo estimado por vídeo**: poucos centavos de API de IA (Claude Haiku para roteiro) + custo do microsserviço de render (voz TTS) + imagens gratuitas. Zero intervenção manual quando está tudo saudável.

## Arquitetura

```mermaid
flowchart TD
    A[Agendamento Diário 08:00] --> B[Config: nicho, voz, resolução...]
    B --> C[Ler Calendário de Conteúdo]
    C --> D{Tem tema pendente?}
    D -- sim, história em série --> F[Unir Tema]
    D -- não --> E1[Buscar Temas Já Usados]
    E1 --> E2[Montar Prompt do Tema]
    E2 --> E3[Claude: Gerar Tema Novo]
    E3 --> F
    F --> G[Montar Prompt do Roteiro]
    G --> H[Claude: Gerar Roteiro + Cenas]
    H --> I[Montar Payload do Vídeo]
    I --> J[Microsserviço de Render: TTS + Imagens + Montagem]
    J --> K[YouTube: Upload do Vídeo]
    K --> L[Baixar + Subir Thumbnail]
    L --> M[Registrar Publicação na Planilha]

    H -.erro.-> X[Preparar Erro]
    J -.erro.-> X
    K -.erro.-> X
    X --> Y[Registrar Erro na Planilha]
    Y --> Z[Falhar Execução — erro visível no n8n]
```

| Camada | Tecnologia |
|---|---|
| Orquestração | n8n (self-hosted) |
| Geração de texto (tema + roteiro) | Claude Haiku 4.5 (Anthropic API) |
| Geração de imagem | Pollinations.ai (gratuito) |
| Narração (TTS) + montagem de vídeo | Microsserviço de render próprio (self-hosted) |
| Publicação | YouTube Data API v3 |
| Persistência de estado | Google Sheets (calendário de conteúdo + log de erros) |

## Por que série em capítulos, não vídeos avulsos

Decisão de design central do pipeline: em vez de gerar um vídeo independente por dia, cada tema vira uma história dividida em 3 a 7 partes (decidido pela própria IA, de acordo com a complexidade do tema), publicadas uma por dia. O node `Selecionar Tema Pendente` sempre prioriza continuar uma história em andamento antes de começar uma nova — isso é o que sustenta o hábito de retorno do espectador ("o que aconteceu na parte 2?"), em vez de depender só do algoritmo de recomendação a cada vídeo novo.

## Tratamento de erros

Todo ponto de falha possível (geração de roteiro, render do vídeo, upload no YouTube) tem uma saída de erro dedicada que:

1. Recupera o contexto disponível até aquele ponto (tema, nicho, etapa) mesmo que a etapa que falhou não tenha retornado nada útil.
2. Registra a falha numa aba separada da planilha (`status=error`, mensagem original do erro).
3. Interrompe a execução com `Falhar Execução` — o erro fica visível no histórico do n8n, não é engolido.

Isso foi deliberado: numa automação que roda sozinha uma vez por dia, o pior cenário não é falhar — é falhar em silêncio e ninguém perceber que o canal parou de publicar. O próximo passo natural (ainda não implementado) é conectar um Error Workflow do n8n a um alerta (Telegram/e-mail) pra não depender de olhar o painel manualmente.

## Métricas operacionais (dados reais das execuções)

Extraído diretamente do histórico de execução do n8n desta automação (todas as execuções registradas até o momento, não é amostra):

| Métrica | Valor |
|---|---|
| Total de execuções registradas | 16 |
| Execuções com sucesso | 2 (12,5%) |
| Execuções com erro | 13 (81,25%) |
| Execuções canceladas manualmente | 1 (6,25%) |
| Execuções automáticas (gatilho diário) | 3 — **todas falharam até agora** |
| Execuções manuais de teste | 13 — 2 com sucesso |
| Tempo médio de execução (sucesso) | ~6min25s |
| Nós no workflow | 24 (21 funcionais + 3 notas explicativas) |

**Leitura honesta desses números**: esta automação ainda está em fase de estabilização. A taxa de sucesso baixa (12,5%) reflete um problema real e específico já diagnosticado — rate limit (HTTP 429) da API gratuita de geração de imagem (Pollinations.ai) sendo atingido durante a criação das cenas, sem retry/backoff configurado para esse caso. Isso derruba a execução inteira mesmo quando todo o resto (roteiro, render, upload) funcionaria normalmente. Nenhuma execução automática (gatilho diário) teve sucesso ainda — os 2 sucessos registrados foram execuções manuais de teste.

## Case study: UX do processo de automação

Esta seção documenta decisões de design pensando em quem opera/mantém o pipeline (não em usuário final — é uma automação de backend sem interface).

- **Erro visível > erro silencioso.** A escolha de sempre interromper a execução com uma mensagem de erro explícita (em vez de "engolir" o erro e seguir) prioriza confiabilidade operacional sobre "sempre publicar alguma coisa". Um vídeo mal formado no ar é pior do que nenhum vídeo naquele dia.
- **Estado persistido fora do n8n.** Todo o progresso de uma história em série (quantas partes, resumo do que já aconteceu) vive na planilha, não em memória do workflow. Isso significa que o pipeline pode falhar, ser corrigido e retomado no dia seguinte exatamente de onde parou, sem perder o fio da história.
- **Diagnóstico feito via histórico de execução, não logs soltos.** Cada nó de erro carrega consigo contexto suficiente (tema, nicho, etapa) pra que, ao olhar a planilha de erros, dê pra entender o que aconteceu sem precisar abrir o n8n — mas o histórico completo (com stack trace) continua disponível no n8n pra debug profundo.
- **O que aprendemos construindo isso**: a causa raiz da maior fatia de falhas (rate limit numa API gratuita de terceiros) só ficou clara depois de comparar várias execuções com erro lado a lado — reforça que "taxa de sucesso" sozinha não basta como métrica; é preciso conseguir descer ao nível de execução individual pra achar padrões.

## Limitações conhecidas / próximos passos

- [ ] Adicionar retry com backoff exponencial (ou trocar de provedor de imagem) para mitigar o rate limit 429 do Pollinations.ai — causa raiz confirmada da maioria das falhas recentes.
- [ ] Conectar um Error Workflow a um canal de alerta (Telegram/e-mail), em vez de depender de checagem manual do painel do n8n.
- [ ] Diagnosticar individualmente as falhas ainda não investigadas (nem todas as 13 execuções com erro foram auditadas — só uma amostra).
- [ ] Confirmar uma execução automática (gatilho diário) bem-sucedida de ponta a ponta — ainda não aconteceu.

## Como usar

1. Importe [`workflow.json`](./workflow.json) no seu n8n.
2. Crie as credenciais necessárias: **Anthropic API**, **Google Sheets OAuth2**, **YouTube OAuth2**, e uma **Header Auth** apontando pro seu próprio microsserviço de render (não incluído neste repositório).
3. Crie uma planilha Google Sheets com as colunas `topic, niche, status, total_parts, current_part, summary_so_far, title, video_url, published_at, error_message` (mais uma aba `Erro` com `topic, niche, status, error_message`).
4. Ajuste o node `Config` (nicho do canal, voz, contagem de cenas, resolução).
5. Rode manualmente uma vez com a publicação do YouTube como `private` antes de confiar no pipeline e trocar para `public`.

## Licença

MIT — use, adapte, publique o que quiser a partir deste workflow.
