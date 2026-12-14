# Marina • Ficha técnica de produção

Conferida em 12/12/2026 com os registros de 10 a 12/12/2026. Os caminhos abaixo partem da pasta Marina.

## Para manter o mesmo rosto e a mesma voz

- **Rosto aprovado** — [Marina v4](Referencias/Oficial/marina_rosto_oficial.png), criado com Nano Banana Pro pela kie.ai, vertical 9:16 em 2K. Use esta foto como referência nas próximas cenas. O arquivo é idêntico à versão v4 de 10/12. O [registro original](Referencias/Oficial/marina_rosto_oficial.json) contém a descrição usada na geração.
- **Voz aprovada** — Amandoca, em português do Brasil, pela ElevenLabs direta. [Ouvir a fala do PS-05](Voz/afiliados-marina_ps05-voz-hook1-v2_20261212-071617.mp3) e [consultar os ajustes](Voz/afiliados-marina_ps05-voz-hook1-v2_20261212-071617.json). A voz Alice foi um teste inicial.
- **Corpo e perfil** — [rosto neutro](Referencias/Rascunhos/afiliados-marina_sheet-rosto-neutro-lite_20261212-080002.jpeg), [frente](Referencias/Rascunhos/afiliados-marina_sheet-corpo-frente-lite_20261212-075844.jpeg) e [lado](Referencias/Rascunhos/afiliados-marina_sheet-corpo-lado-lite_20261212-075927.jpeg) continuam como rascunhos. As três fotos foram geradas com Nano Banana 2 Lite pela kie.ai a partir do rosto oficial.

### Configuração da voz

| Campo | Valor usado em 11 e 12/12/2026 |
|---|---|
| Identificador da voz Amandoca | `r2fkFV8WAqXq2AqBpgJT` |
| Modelo no Maestro | `eleven-v4` |
| Modelo na ElevenLabs | `eleven_v4` |
| Estabilidade da fala | `stability = 0.5` |
| Semelhança com a voz escolhida | `similarity_boost = 0.75` |
| Intensidade de clonagem | `clone_strength = 0.0` |

## Como foi feito o vídeo do PS-05

O Maestro do ContextForge (`maestro-9abd21d61d81`) coordena as gerações. A edição final foi feita localmente.

| Etapa | Ferramenta | Material |
|---|---|---|
| Foto da Marina com o produto | Nano Banana 2 pela kie.ai, 2K, 9:16 | [Foto base](Referencias/Produto/afiliados-marina_marina-ps05-base_20261211-054209.jpg) |
| Fala | ElevenLabs com Amandoca e os ajustes acima | [Locução](Voz/afiliados-marina_ps05-voz-hook1-v2_20261212-071617.mp3) |
| Movimento do rosto e sincronização da boca com a fala | Kling AI Avatar Standard pela kie.ai | [Avatar falando](Videos/afiliados-marina_ps05-avatar-hook1_20261212-073059.mp4) |
| Demonstração do produto | Seedance 2.0 Fast pela kie.ai | [Rótulo corrigido](Videos/marina_ps05-rotulo-v2_20261211-045714.mp4) e [teste de aplicação](Videos/afiliados-marina_ps05-aplicacao-480p-v2_20261212-080059.mp4) |
| Cortes, áudio e legendas | FFmpeg local | [Legendas](Producao/ps05-hook1-legendas.ass) e [montagem de 12/12](Videos/afiliados-marina_ps05-final-hook1_20261212.mp4) |

**Pendência visual** — A aplicação ficou clara demais no primeiro teste e grossa demais no segundo. A próxima versão deve mostrar uma camada fina e pigmentada, com a textura da pele visível. Preservar a fala aprovada.

O [teste de apresentação de 10/12](Videos/marina_teste-apresentacao_20261210-211030.mp4) usou Seedance 2.0 Fast pela fal.ai. Era um teste sem fala.

## Registros

O [histórico de produção e custos](Producao/CUSTOS-KIE.md) registra os modelos e as datas. Os arquivos JSON ao lado das mídias guardam as instruções e os parâmetros de cada geração. Para novos vídeos, aprovar o roteiro com fala, tempos e textos de tela, começar pelo rascunho econômico e aguardar a autorização de Danilo para a cotação em dólares de cada execução.

## Voz Marina v1 (clone, 14/12/2026)
- A voz aprovada nos vídeos da extratora NÃO era a Amandoca: foi gerada embutida nos clipes pelo Caju, sem voice_id recuperável.
- Solução: clone instantâneo no ElevenLabs a partir da amostra extraída (marina-voz-primeira-edicao.mp3, 29s).
- **Voz: Marina v1 — voice_id `6RAAp6KYxQVwr2RyHa8S`** (pt-BR, female, young). Usar esta voz nos roteiros novos (Codex/Remotion/Caju).
- Amandoca (`r2fkFV8WAqXq2AqBpgJT`) segue como alternativa da ficha original.
- **Marina v2 (14/12/2026, preferida): voice_id `yUtBU0n5NlhCOgutrVrd`** — clone refeito só com falas limpas de abertura/encerramento (20s, sem ruído da extratora, sem remove-background-noise). A v1 soava mais aguda/contínua que a original. Na geração, usar velocidade levemente menor e pausas escritas no roteiro para reproduzir o ritmo espaçado da original.
