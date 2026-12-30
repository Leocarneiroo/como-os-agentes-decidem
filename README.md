# Como os agentes decidem?

**[Abrir o quadro interativo](https://leocarneiroo.github.io/como-os-agentes-decidem/)** · [O projeto de Lauren no Grok Build](https://x.com/poteto/status/2137749795133354178) · [As três skills de decisão](https://x.com/poteto/status/2137630422595231887)

Um agente encontra uma forma de abrir uma loja virtual duas vezes mais rápido. Durante o teste, dois clientes veem o preço antigo de um produto. Ele deve seguir com a mudança?

A resposta depende de três coisas. **O que a equipe considera inegociável? Como ela mede sucesso? Que teste revelaria uma decisão errada?** Essas perguntas ajudam a entender os dois posts de Lauren ([@poteto](https://x.com/poteto)).

Este guia em português explica o projeto descrito no primeiro post e os critérios de decisão do segundo. A loja é um exemplo fictício criado para praticar. Os números do projeto são os que Lauren publicou nos slides.

## 1. Quem define o rumo e quem executa

Lauren continua participando das pesquisas e das decisões sobre o produto. Outras quatro pessoas colaboram nos mesmos espaços do Grok Build. O trabalho se divide entre três **Projects**, espaços compartilhados que podem mobilizar vários agentes.

| Projeto | Responsabilidade | Exemplo de pergunta |
| --- | --- | --- |
| Coordenador | Define prioridades com a equipe, distribui tarefas e conduz auditorias. | Qual problema merece atenção primeiro? |
| Feature Engine | Implementa funcionalidades e corrige defeitos. | Como garantir que uma mudança de preço apareça na loja? |
| Performance Engine, apelidado de *Perf Demon* | Otimiza a compilação e a execução do software. | Quanto tempo a consulta de preços acrescenta à abertura da página? |

Essa divisão permite investigar desempenho e correção em paralelo. O coordenador precisa de critérios para resolver conflitos entre as duas frentes. É aí que entram as skills do segundo post.

## 2. Como interpretar os sete dias de trabalho

Nos slides, Lauren apresenta a atividade de 22 a 28 de dezembro de 2026. No quadro, abra **Números** e alterne entre commits e agentes. O pico de commits ocorreu no dia 24. O de agentes iniciados veio dois dias depois.

| Dado relatado | O que significa |
| --- | --- |
| 67.223 agentes iniciados | Total de inicializações durante a semana. O pico diário foi de 14.121. A quantidade simultânea é desconhecida. |
| 4.654 commits na `main` | Mudanças registradas no ramo principal. Uma tarefa pode exigir vários commits. O pico diário foi de 1.058. |
| 1.232 *issues* encerradas | Itens de trabalho concluídos segundo a equipe. Eles podem ter tamanhos e dificuldades diferentes. |
| 227 defeitos barrados | Problemas que a fila detectou antes da integração. Esse dado mostra o trabalho preventivo das verificações. |
| 3.218 commits com testes | Cerca de 69% dos commits incluíam testes. Essa proporção não mede a cobertura do código nem a eficácia dos testes. |
| Uma reversão | Um commit foi desfeito. Isso é compatível com os 99,98% de integrações sem reversão indicados no slide. Outros erros podem ter sido corrigidos em commits posteriores. |

### O que ficou mais rápido?

Contar mudanças ajuda a entender o volume de trabalho. Para saber o efeito no software, vale olhar as medições de antes e depois.

| Medição publicada | Antes | Depois | Efeito observado |
| --- | ---: | ---: | --- |
| Carregamento a frio | 15,81 s | 1,55 s | A primeira abertura levou cerca de 90% menos tempo. |
| Varredura de dependências | 1,40 s | 0,70 s | A verificação passou a levar metade do tempo. |
| Auditoria completa | 70,80 s | 46,89 s | A equipe passou a esperar quase 24 segundos a menos por execução. |
| Memória da etapa de verificação | 4,6 GiB | 1,5 GiB | A etapa consumiu cerca de 67% menos memória. |

**Limite da análise.** Os gráficos marcam uma reescrita do repositório durante a semana. Os posts não detalham o custo por tarefa, o impacto dessa reescrita nem o desempenho de uma equipe de comparação. Os resultados descrevem esse projeto. Não permitem calcular quanto cada skill contribuiu para os ganhos.

## 3. Como a revisão funciona sem pull requests

Um *pull request* (PR) reúne uma proposta de mudança e sua revisão antes da integração. Lauren relata que a equipe dispensou a abertura de PRs. Para entender a escolha, acompanhe o caminho de uma mudança até a `main`.

1. **Implementação independente.** O diagrama mostra dois agentes implementando a tarefa e dois revisando, com quatro modelos independentes. A separação reduz a chance de o autor simplesmente confirmar a própria solução.
2. **Revisão às cegas.** Os revisores procuram problemas reproduzíveis. Lauren propõe limitar a revisão a uma ou duas rodadas. Um relato como “ao atualizar o preço, a página ainda exibe o valor anterior” pode virar um teste.
3. **Fila única de integração.** Só a fila grava na `main`. Ela processa lotes de até três mudanças. Alterações no núcleo do sistema passam sozinhas para facilitar o diagnóstico.
4. **Verificação da versão exata.** A equipe testa o mesmo identificador de commit (SHA) em Linux, macOS e Windows. Se o código mudar depois da validação, o resultado anterior já não comprova que a nova versão funciona.
5. **Bloqueio e isolamento.** Se uma verificação obrigatória falhar ou deixar de executar, a integração para. A fila divide o lote e testa as partes para localizar a falha. As mudanças que passam podem seguir.
6. **Integração.** A fila grava o código aprovado na `main`. A publicação para usuários é outra etapa.

O motivo da fila fica claro quando dois agentes alteram o mesmo sistema. Um muda o formato de um preço. Outro escreve uma tela que ainda espera o formato antigo. Cada alteração pode funcionar isoladamente. Testar a combinação que vai entrar na `main` revela a incompatibilidade.

## 4. Shift left, ou como detectar erros mais cedo

*Shift left* significa antecipar uma verificação que normalmente aconteceria mais tarde. Nos slides, Lauren descreve cinco maneiras de fazer isso antes de integrar o código.

| Risco | Técnica | Como funciona |
| --- | --- | --- |
| Erro em um caso extremo | Prova formal verificada por máquina | A equipe define uma propriedade e verifica se ela vale para todas as entradas cobertas pelo modelo. A garantia depende do que foi especificado. |
| Teste que passa mesmo com um defeito | Injeção automática de falhas | Introduz-se um erro conhecido de propósito. Se os testes continuarem passando, a equipe descobriu uma falha nos próprios testes. |
| Falha que aparece só às vezes | Simulação determinística | O sistema controla a ordem de execução de tarefas concorrentes. Assim, consegue repetir a sequência que provocou o erro. |
| Piora silenciosa de velocidade ou memória | Medições intercaladas A–B–B–A | A é a versão atual e B é a candidata. Alternar a ordem ajuda a reduzir distorções causadas pelo aquecimento da máquina e por mudanças de carga. |
| Verificação ausente ou incompleta | Bloqueio por padrão, ou *fail closed* | Se o teste obrigatório no Windows não rodou, dois resultados positivos nos outros sistemas ainda deixam a verificação incompleta. |

Um exemplo da diferença entre **orientar** e **verificar** aparece na loja. A orientação “preserve a confiança do cliente” exige julgamento. Já a condição “o preço cobrado coincide com o preço confirmado pelo cliente” pode virar uma comparação automática.

## 5. As três skills que orientam decisões

Uma *skill* é um conjunto de instruções reutilizáveis que o agente consulta ao executar uma tarefa. Lauren mantém arquivos curtos em `.agents/skills/`. Ela reserva esse espaço para escolhas que exigem julgamento. Tipos, testes e outras verificações automáticas cuidam das condições que o sistema consegue conferir sozinho.

No segundo post, ela destaca três skills. Cada uma responde a uma pergunta diferente sobre a mesma decisão.

### `/design-principles` — o que preservar?

Princípios de projeto registram prioridades duradouras. Eles ajudam o agente quando duas soluções parecem boas por motivos diferentes. Aqui, *design* inclui o comportamento do sistema e as escolhas de engenharia.

Na loja, um princípio poderia ser **preservar o preço correto, mesmo que a página demore um pouco mais**. Com esse critério, o agente sabe que uma melhoria de velocidade não compensa exibir valores antigos.

Um bom teste para um princípio é perguntar qual opção ele ajudaria a descartar. Se a instrução “entregue qualidade” servir para defender qualquer alternativa, ainda falta definir a prioridade.

### `/project-goals` — como reconhecer sucesso?

Metas transformam uma intenção em um resultado mensurável. Lauren sugere definir tanto o objetivo geral do projeto quanto os objetivos de cada subsistema.

| Escopo do exemplo | Critério de aceitação |
| --- | --- |
| Loja | Pelo menos 95 de cada 100 páginas abrem em até 2 segundos. |
| Serviço de preços | Pelo menos 95 de cada 100 consultas terminam em até 300 milissegundos. |
| Correção dos preços | Nenhum preço incorreto nos casos testados. |

A meta da loja mede a experiência de quem compra. A do serviço ajuda a identificar um problema que pode ficar escondido quando o restante da página é rápido.

### `/empirical-research` — que evidência mudaria a decisão?

A pesquisa empírica confronta uma ideia com fontes primárias, medições e experimentos. O agente deve procurar uma situação que revele se a hipótese está errada.

Imagine a proposta de guardar preços em *cache*, uma cópia temporária usada para evitar consultas repetidas.

1. Consulte a documentação e o código que atualizam os preços. Descubra quando uma cópia perde a validade.
2. Registre o tempo da versão atual para ter uma referência.
3. Crie um protótipo com cache e repita a mesma carga de trabalho.
4. Altere um preço enquanto a cópia ainda estiver válida. Confira o valor na página e no pagamento.
5. Compare os resultados com o princípio e as duas metas. Se um preço antigo aparecer, a hipótese de que essa estratégia é aceitável caiu.

A pesquisa produz evidência para uma decisão. O caso que revelou o defeito também pode virar um teste permanente.

## 6. Como a equipe avalia as próprias skills

As três skills acima orientam decisões. Os slides também mostram skills de **revisão de código**, **análise de desempenho** e **criação de skills**. Quando Lauren sugere que em 2027 talvez bastem as três básicas, ela está fazendo uma previsão.

Mudar uma instrução altera potencialmente todas as tarefas futuras. Por isso, Lauren descreve um ciclo de avaliação para cada edição.

1. **Identificar uma dificuldade recorrente.** Por exemplo, o agente costuma aprovar otimizações sem testar mudanças de preço.
2. **Preparar duas versões.** A versão A mantém a instrução atual. A versão B inclui uma orientação para procurar dados desatualizados.
3. **Avaliar às cegas.** Aplique as versões a tarefas comparáveis e esconda de quem avalia qual delas produziu cada resposta. Verifique quantos erros foram detectados e quantas soluções corretas foram rejeitadas.
4. **Adotar ou descartar.** Mantenha a edição se ela melhorar as decisões segundo os critérios definidos. Descarte regressões e remova instruções que não demonstram benefício.
5. **Auditar periodicamente.** Repita casos conhecidos e experimente retirar regras individuais para descobrir quais ainda fazem diferença.

O teste A/B desta seção compara **instruções e decisões**. As medições A–B–B–A da seção 4 comparam **o desempenho de duas versões do software**.

## 7. Exercício resolvido

Abra [o quadro](https://leocarneiroo.github.io/como-os-agentes-decidem/), selecione **Na prática** e escolha qual solução enviaria para revisão. Cada alternativa foi simulada com 100 acessos e 100 consultas.

<details>
<summary>Ver a resposta e o raciocínio</summary>

| Estratégia | Páginas em até 2 s | Consultas em até 300 ms | Preços incorretos | Decisão |
| --- | ---: | ---: | ---: | --- |
| A. Reutilizar preços por cinco minutos | 100 | 100 | 2 | Rejeitar |
| B. Atualizar a cópia a cada mudança de preço | 97 | 96 | 0 | Enviar para revisão |
| C. Consultar a origem em cada acesso | 96 | 82 | 0 | Investigar o serviço |

**A alternativa B** é a única que respeita os três critérios nessa amostra. A alternativa A ganha em velocidade, mas exibe dois preços errados. A alternativa C atende à meta geral da página e falha na meta específica do serviço.

A decisão aqui é avançar para revisão. Cem casos corretos ainda deixam outras situações em aberto. Por exemplo, o que acontece se a mensagem que atualiza a cópia chegar atrasada?

</details>

## 8. Como aplicar a ideia em um repositório menor

Uma maneira de começar é escolher uma decisão frequente e acompanhar o agente até entender onde ele erra.

- [ ] Escreva um princípio que resolva um conflito real do produto.
- [ ] Defina uma meta do produto e uma do componente mais importante para essa meta.
- [ ] Peça ao agente um experimento capaz de refutar a solução proposta.
- [ ] Transforme um erro reproduzível em teste obrigatório antes da integração.
- [ ] Separe autoria e revisão. Se a equipe já usa PRs, pode manter esse fluxo.
- [ ] Teste a combinação exata de mudanças que vai entrar na branch principal.
- [ ] Compare versões das instruções em casos novos antes de ampliar a autonomia.

No início, a pessoa acompanha as decisões e refina os princípios. Quando o agente aplica os critérios de forma consistente em casos novos, a equipe pode delegar mais decisões daquele tipo. Se surgir um conflito sem prioridade definida, vale devolver a escolha à pessoa responsável e registrar o critério que faltou.

## Como usar este repositório

O [quadro interativo](https://leocarneiroo.github.io/como-os-agentes-decidem/) tem quatro abas. Explore os ícones em **O fluxo**, compare os dias em **Números**, selecione cada instrução em **As 3 skills** e resolva o exercício em **Na prática**.

Para usar offline, baixe o arquivo [index.html](./index.html) e abra-o no navegador. O HTML inclui estilos, ilustrações e JavaScript. A publicação no GitHub Pages usa a raiz da branch `main`. Este repositório contém o guia didático. O código da infraestrutura de agentes descrita por Lauren não faz parte dele.

## Fontes

1. [Lauren (@poteto) — organização do projeto, resultados, revisão, testes e avaliação das skills](https://x.com/poteto/status/2137749795133354178). O primeiro post contém dez imagens e cita o segundo.
2. [Lauren (@poteto) — princípios de projeto, metas e pesquisa empírica](https://x.com/poteto/status/2137630422595231887). O segundo post explica os critérios e o papel humano no início da delegação.

As explicações são uma síntese em português. As perguntas da tabela de projetos, a loja e as sugestões de aplicação são exemplos didáticos deste guia.
