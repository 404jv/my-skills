## Pergunta 1
Qual deve ser o nome local dessa skill?

A) `youtube-script-improver`

B) `melhorar-roteiros-youtube`

C) `roteirista-youtube`

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: C

## Pergunta 2
Onde a skill local deve ficar dentro do projeto?

A) `.opencode/skills/melhorar-roteiros-youtube/`

B) `.opencode/skill/roteiros-youtube/`

C) `skills/melhorar-roteiros-youtube/`

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: C

## Pergunta 3
Qual idioma principal dos roteiros que serão melhorados?

A) Português do Brasil

B) Inglês

C) Espanhol

D) Varia por roteiro, detectar automaticamente

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 4
Qual é o principal tipo de melhoria que você espera usar com mais frequência?

A) Corrigir gramática sem alterar sentido

B) Melhorar storytelling mantendo todos os fatos

C) Melhorar clareza, ritmo e retenção sem mudar estilo

D) Adaptar roteiro para ficar mais natural no teleprompter

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 5
Quando você pedir apenas correção gramatical, qual nível de intervenção deve ser permitido?

A) Corrigir só erros claros de gramática, ortografia e pontuação

B) Corrigir gramática e fluidez mínima, sem trocar palavras características

C) Corrigir gramática e melhorar frases truncadas, mantendo sentido literal

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 6
Quando você pedir melhoria forte de storytelling, qual limite deve ser obrigatório?

A) Reordenar trechos, mas não remover fatos nem inventar nada

B) Reescrever bastante, mas preservar todos os fatos e intenções

C) Sugerir mudanças estruturais antes de reescrever o roteiro

D) Gerar primeiro perguntas se houver qualquer ambiguidade de objetivo

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: D

## Pergunta 7
Como a skill deve lidar com fatos presentes no roteiro original?

A) Preservar todos, sem checar fontes, salvo pedido explícito

B) Preservar todos e avisar quando algo parecer duvidoso

C) Preservar todos e pesquisar fatos sensíveis mesmo sem pedido

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 8
Quando você pedir para adicionar conteúdo novo ao roteiro, qual fluxo deve ser obrigatório?

A) Pesquisar primeiro, confirmar fatos, depois escrever versão final com fontes numeradas

B) Perguntar quais fontes usar antes de pesquisar

C) Gerar perguntas de escopo antes de pesquisar

D) Pesquisar, listar fatos encontrados, pedir aprovação, depois escrever

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: D

## Pergunta 9
Quais tipos de fonte a skill deve priorizar ao pesquisar fatos novos?

A) Fontes primárias, estudos, documentos oficiais e entrevistas originais

B) Sites jornalísticos confiáveis e livros

C) Wikipedia só como ponto de partida, nunca como fonte final

D) Qualquer fonte confiável disponível rapidamente

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: D

## Pergunta 10
Como as fontes devem aparecer no roteiro final quando houver pesquisa?

A) Marcação numérica no texto, como `[1]`, e lista de fontes no final

B) Marcação numérica no texto, como `(1)`, e lista de fontes no final

C) Sem marcação no texto principal, só lista de fontes por fato no final

D) Fontes em seção separada, com bullets e URLs

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 11
Qual formato você quer para o roteiro principal final?

A) Markdown apenas com parágrafos, sem títulos nem bullets

B) Markdown com parágrafos e separadores simples entre blocos

C) Texto puro, só parágrafos

D) Manter o formato original sempre que possível

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 12
Como a skill deve tratar títulos, subtítulos e marcações existentes no roteiro original?

A) Remover do conteúdo principal para facilitar teleprompter

B) Preservar se já existirem no original

C) Transformar em notas fora do roteiro principal

D) Perguntar antes quando existirem

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 13
Qual deve ser o tratamento para o seu estilo pessoal de fala?

A) Preservar o máximo possível, mudando só o necessário

B) Melhorar naturalidade, mas manter vocabulário e ritmo parecidos

C) Criar uma seção fixa para exemplos do meu estilo e frases proibidas

D) Sempre pedir exemplos de estilo quando não houver contexto suficiente

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 14
Onde você quer registrar frases, palavras e vícios que a IA deve evitar?

A) Dentro do arquivo da skill, em seção `Evitar`

B) Em arquivo separado, como `.opencode/roteiros/evitar.md`

C) No próprio pedido de cada roteiro

D) Em arquivo separado junto com exemplos do meu estilo

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 15
Como a skill deve reagir se detectar tom genérico ou com cara de IA?

A) Reescrever automaticamente para soar mais humano e natural

B) Apontar trechos problemáticos e pedir confirmação antes de reescrever

C) Evitar frases genéricas por regra, sem listar cada ocorrência

D) Manter conteúdo factual, mas trocar construções artificiais

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 16
Se o pedido do roteiro tiver muitos objetivos ao mesmo tempo, o que a skill deve fazer?

A) Gerar um arquivo `.md` com perguntas e parar até receber respostas

B) Fazer perguntas diretamente na conversa e parar até receber respostas

C) Priorizar objetivo mais importante e explicar decisão

D) Dividir em etapas e pedir aprovação antes de cada etapa

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 17
Onde o arquivo de perguntas gerado pela skill deve ser salvo quando houver ambiguidade?

A) Na raiz do projeto

B) Em `.opencode/roteiros/perguntas/`

C) Na mesma pasta do roteiro enviado, se houver arquivo

D) Não salvar arquivo; apenas responder na conversa

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 18
Qual padrão as perguntas de esclarecimento da skill devem seguir?

A) Exatamente o padrão deste questionário, em Português

B) Mesmo padrão, mas com menos opções por pergunta

C) Mesmo padrão, porém só para perguntas críticas

D) Perguntas numeradas simples, sem múltipla escolha

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 19
Como a skill deve comparar versão original e versão melhorada?

A) Entregar só versão final

B) Entregar versão final e resumo curto das mudanças

C) Entregar versão final, resumo das mudanças e alertas de sentido preservado

D) Entregar antes/depois por trecho

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 20
Como a skill deve lidar com cortes de conteúdo?

A) Nunca remover fatos ou argumentos sem autorização explícita

B) Pode cortar repetições claras sem alterar sentido

C) Deve sugerir cortes separadamente, sem aplicar direto

D) Pode condensar, mas precisa listar o que foi removido

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 21
Como a skill deve lidar com ordem e estrutura do roteiro?

A) Manter ordem original salvo pedido explícito

B) Pode reordenar para melhorar retenção quando pedido storytelling

C) Sempre sugerir nova estrutura antes de reescrever

D) Reordenar apenas após confirmar objetivo do vídeo

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: X - gerar um arquivo novo de perguntas confirmando as partes para reordenar ou remover

## Pergunta 22
Qual nível de informalidade deve ser padrão?

A) Conversa natural e direta, como fala de YouTube

B) Informal, mas sem gírias fortes

C) Mais sério e documental

D) Depende do roteiro, detectar pelo original

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 23
Como a skill deve tratar palavrões, humor e ironia?

A) Preservar se existirem no original

B) Reduzir para evitar distração

C) Melhorar timing de humor sem adicionar piadas novas

D) Perguntar antes de adicionar ou remover

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 24
Qual métrica ou objetivo de YouTube deve guiar melhorias de storytelling?

A) Retenção e clareza

B) Gancho inicial e curiosidade

C) Ritmo para narração em teleprompter

D) Conversão para like, comentário ou inscrição

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 25
Como a skill deve lidar com ganchos e introduções?

A) Melhorar apenas se o pedido mencionar storytelling ou retenção

B) Sempre sugerir uma versão alternativa de abertura

C) Reescrever abertura quando estiver fraca, mantendo fatos

D) Perguntar antes de alterar abertura

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 26
Como a skill deve lidar com chamadas para ação?

A) Não adicionar CTA se não existir no roteiro

B) Melhorar CTA existente sem mudar intenção

C) Sugerir CTA separado, fora do roteiro principal

D) Perguntar antes de adicionar CTA

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 27
Qual tamanho de resposta a skill deve preferir?

A) Roteiro completo final, sem explicações longas

B) Roteiro completo e notas curtas no final

C) Primeiro diagnóstico curto, depois roteiro final

D) Depende do tamanho do roteiro original

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: X - Depende do modo, se for criar para adicionar fatos o usuário precisa informar se não a IA deve perguntar. Caso seja correção de gramática apenas, deve ser manter algo parecido com o tamanho do roteiro original.

## Pergunta 28
Como a skill deve tratar roteiros muito longos?

A) Processar inteiro se couber no contexto

B) Dividir em partes e manter continuidade

C) Pedir para o usuário enviar por blocos

D) Gerar plano de edição antes de reescrever

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 29
Você quer que a skill crie arquivos de saída com versões melhoradas?

A) Sim, salvar versão final em `.md`

B) Não, responder apenas na conversa

C) Perguntar a cada vez

D) Salvar apenas quando o roteiro original vier de arquivo

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 30
Se a skill salvar arquivos, qual padrão de nome deve usar?

A) `nome-original.melhorado.md`

B) `nome-original.revisado.md`

C) `YYYY-MM-DD-nome-original.md`

D) Perguntar antes de salvar

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 31
Como a skill deve lidar com instruções conflitantes do usuário?

A) Parar e perguntar antes de editar

B) Priorizar preservação de fatos e sentido

C) Priorizar instrução mais recente

D) Explicar conflito e propor opções

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 32
Quais sinais devem obrigar a skill a fazer perguntas antes de prosseguir?

A) Pedido amplo demais, objetivo indefinido ou estilo não claro

B) Qualquer pedido de adicionar fatos novos

C) Roteiro sem contexto de público ou tema

D) Pedido com risco de alterar sentido ou remover fatos

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A e D

## Pergunta 33
Qual público-alvo típico dos seus vídeos?

A) Iniciantes no assunto

B) Público intermediário

C) Público avançado

D) Varia muito por vídeo

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 34
Qual tipo de canal ou nicho essa skill deve considerar como padrão?

A) Tecnologia

B) Educação ou explicações

C) Entretenimento ou opinião

D) Documentário ou análise

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 35
Você quer incluir exemplos do seu estilo de fala dentro da skill?

A) Sim, exemplos curtos dentro do arquivo da skill

B) Sim, arquivo separado só para exemplos

C) Não agora, usar apenas instruções gerais

D) Perguntar quando estilo estiver incerto

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: B

## Pergunta 36
Como a skill deve validar que não inventou fatos?

A) Fazer autocheck final e listar se adicionou algum fato novo

B) Marcar trechos novos e citar fontes quando houver pesquisa

C) Evitar qualquer fato novo sem fonte

D) Pedir confirmação quando uma afirmação não vier do original

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: X - se for adicionar fato novo, deve pesquisar primeiro por blogs, vídeos e conteúdos, pegar o fato e adicionar no conteúdo. Nunca o inverso, adicionar fato -> verificar se é verdade.

## Pergunta 37
Qual deve ser a ordem padrão da resposta final?

A) Roteiro final, depois fontes se houver, depois notas curtas

B) Notas curtas, depois roteiro final, depois fontes se houver

C) Roteiro final apenas, exceto quando houver fontes

D) Resumo das mudanças, roteiro final, fontes

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: X - Roteiro final e fontes, apenas (sem notas)

## Pergunta 38
Como a skill deve lidar com Markdown no roteiro principal para teleprompter?

A) Só parágrafos, sem bullets, sem títulos, sem listas

B) Parágrafos com quebras curtas para facilitar leitura

C) Manter ênfases simples, como negrito, se existirem

D) Remover toda formatação e deixar texto corrido

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: A

## Pergunta 39
Você quer que a skill tenha comandos ou gatilhos explícitos?

A) Sim: `corrigir`, `storytelling`, `pesquisar`, `teleprompter`

B) Sim, mas em Português natural

C) Não, interpretar pelo pedido do usuário

D) Perguntar quando o modo não estiver claro

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: D

## Pergunta 40
Qual regra deve ser mais importante em caso de dúvida?

A) Não alterar sentido

B) Não inventar fatos

C) Não soar como IA

D) Parar e perguntar antes de prosseguir

X) Outra (descreva após a tag [Resposta]: abaixo)

[Resposta]: D
