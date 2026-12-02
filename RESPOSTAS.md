# Respostas da aula guiada

Equipe

Integrantes:
Augusto Reis,
Elton Gonçalves,
Erick Andrade,
Marlon Santos,
Thiago Soares,
Vinicius Souza,
Yago Santana.

Repositório: mk5988/CI-CD

Endereço publicado: [https://mk5988.github.io/CI-CD/](https://mk5988.github.io/CI-CD/)

Responda Q01 a Q22 em equipe. Cada integrante deve registrar suas respostas próprias a Q23 e Q24. Registre previsões antes de executar e use a linha Observação após o resultado.

## Etapa 01 Preparação do projeto e das contas

### Q01

Se queremos automatizar os testes e disponibilizar o site por um endereço, qual responsabilidade cabe ao GitHub Actions e qual cabe ao GitHub Pages?

Resposta: O GitHub Actions é responsável por automatizar a execução dos testes, verificando se o código está funcionando corretamente. Já o GitHub Pages é responsável por hospedar e disponibilizar o site por meio de um endereço público na internet.

Observação após a execução

### Q02

Que problema operacional pode ocorrer se cada integrante publicar uma cópia diferente do código sem registrar a versão utilizada?

Resposta: Pode ocorrer divergência entre as versões do código

Observação após a execução: A atividade foi realizada com o código versionado no GitHub, permitindo identificar a versão utilizada por meio dos commits.

Evidência:Repositório: https://github.com/mk5988/CI-CD

Branch: main

Anote no arquivo de respostas o link do repositório e o nome da branch.

## Etapa 02 Código inicial e primeiro commit

### Q03

Que informação o commit registra para que outra pessoa consiga localizar esta entrega depois?

Resposta: O commit registra uma identificação única (hash), a mensagem que descreve a alteração, o autor, a data e as modificações realizadas no código.

Observação após a execução: Ao realizar o commit no GitHub, a alteração ficou registrada no histórico do repositório, permitindo consultar a mensagem, a data e o código modificado.

### Q04

O que pode acontecer com nosso pipeline se site/index.html ficar dentro de projeto_inicial/site/index.html no repositório?

Resposta:O pipeline pode falhar porque o arquivo index.html está em um caminho diferente.Se o workflow estiver configurado para encontrar site/index.html na raiz do repositório, ele não encontrará o arquivo dentro de projeto_inicial/site/index.html

Observação após a execução:A estrutura de pastas do projeto deve estar de acordo com o caminho configurado no workflow do GitHub Actions

Evidência: 6a693cf Rename index.html to site/index.html

Copie a mensagem e o identificador curto do commit. Para consultar, use o histórico de commits da aba Code ou History em um arquivo.

## Etapa 03 Mudança identificável e histórico

### Q05

Se uma execução futura apresentar um erro, por que devemos anotar o identificador do commit associado a ela?

Resposta: Devemos anotar o identificador do commit para saber exatamente qual versão do código foi utilizada naquela execução. Isso facilita identificar alterações que causaram o erro

Observação após a execução: O identificador do commit permite rastrear a versão do código associada à execução do pipeline, facilitando a análise e a correção de possíveis falhas.

### Q06

A mudança do título já iniciou algum teste automático neste momento? O que ainda precisamos configurar?

Resposta:A alteração do título, por si só, não inicia necessariamente um teste automático. Para isso, precisamos configurar o GitHub Actions para executar o workflow quando houver um push para a branch utilizada.

Observação após a execução: A alteração do título deve ser registrada em um novo commit. Após enviar o commit para o GitHub, podemos verificar na aba Actions se o pipeline foi iniciado automaticamente.

Evidência: Identificador do commit: bd08ab5

Mensagem: Altera titulo da pagina

Diferença entre as versões: A versão anterior possuía o título antigo da página, enquanto a nova versão apresenta o título atualizado.

Registre o identificador do novo commit e descreva em uma frase a diferença entre as duas versões.

## Etapa 04 Regra de negócio que será protegida

### Q07

Por que executar testes sobre a mesma função utilizada pela interface ajuda a verificar a versão que vamos publicar?

Resposta: Executar testes sobre a mesma função utilizada pela interface ajuda a verificar se a lógica principal do sistema está funcionando corretamente. Assim, conseguimos identificar erros antes da publicação.

Observação após a execução: Os testes automatizados verificam o comportamento da função utilizada pela interface, permitindo detectar possíveis falhas antes que a versão seja publicada

### Q08

Defina o resultado esperado para três acertos e para nenhuma resposta marcada. Qual regra sustenta sua previsão?

Resposta: Para três acertos, o resultado esperado é 3 pontos. Para nenhuma resposta marcada, o resultado esperado é 0 pontos.

A regra que sustenta essa previsão é que a função inicia a variável pontos com 0 e acrescenta 1 ponto somente quando a resposta não é null nem undefined e é igual ao gabarito correspondente.

Observação após a execução: A função calcularPontuacao foi analisada para prever os resultados nos cenários de três acertos e nenhuma resposta marcada. A pontuação depende da comparação entre as respostas e o gabarito.

Evidência: Resultados previstos:
- Três acertos: 3 pontos.
- Nenhuma resposta marcada: 0 pontos.

Caminho da função: site/pontuacao.js

Função: calcularPontuacao(respostas, gabarito)

Escreva no arquivo de respostas os dois resultados previstos e o caminho da função.

## Etapa 05 Testes automatizados e comando do projeto

### Q09

Qual é a sequência entre npm test, package.json e os arquivos de teste?

Resposta: O comando npm test consulta o arquivo package.json, que contém o script de teste configurado. Esse script executa o programa de testes, que localiza e executa os arquivos de teste para verificar se as funções apresentam os resultados esperados.

Observação após a execução

### Q10

Se o runner executar zero testes e terminar sem erro, isso é evidência suficiente para liberar a versão? O que você conferiria?

Resposta: Não. Se o runner executar zero testes e terminar sem erro, isso não é evidência suficiente para liberar a versão

Observação após a execução: O resultado de zero testes pode indicar que o runner não encontrou os arquivos de teste ou que a configuração está incorreta. Antes de liberar a versão, é necessário confirmar que os testes foram identificados e executados, e que passaram sem falhas.

Evidência:Arquivo de teste: tests/pontuacao.test.js

Arquivo de configuração: package.json

Comando definido para os testes: node --test

Comando para executar: npm test

Registre os caminhos do arquivo de teste e do package.json e o comando definido para os testes.

## Etapa 06 Primeiro workflow de integração contínua

### Q11

Preveja se o commit que cria esse YAML na main inicia o pipeline. Qual evento e qual filtro do arquivo justificam sua resposta?

Resposta

Observação após a execução

### Q12

Qual é a vantagem de registrar o workflow no mesmo histórico do código da aplicação?

Resposta

Observação após a execução

Evidência

Registre o caminho do YAML e o identificador do commit que o criou.

## Etapa 07 Execução no Actions e leitura dos logs

### Q13

Por que configuramos a versão do Node.js no runner? No trecho, o que significam v7 e 24?

Resposta

Observação após a execução

### Q14

Que dados do log você registraria para comprovar que esta revisão foi verificada? Indique também a diferença entre uses e run.

Resposta

Observação após a execução

Evidência

Cole os links da execução automática e da manual e o resumo real dos testes. Identifique o evento observado em cada uma.

## Etapa 08 Falha controlada e correção

### Q15

Antes de executar, quais dos cinco casos você prevê que falharão ao dobrar o ponto por acerto? Justifique.

Resposta

Observação após a execução

### Q16

Por que reexecutar a execução defeituosa não substitui fazer o commit da correção? Use os identificadores das execuções na explicação.

Resposta

Observação após a execução

Evidência

Registre links das execuções com erro e corrigida. Copie esperado e recebido de pelo menos um teste reprovado.

## Etapa 09 Publicação condicionada e configuração do Pages

### Q17

O que needs: testes exige antes de permitir o job publicar neste workflow? Por que o nome usado é testes?

Resposta

Observação após a execução

### Q18

Como a publicação automática deste exercício caracteriza implantação contínua? Como seria uma liberação com decisão humana após os testes?

Resposta

Observação após a execução

Evidência

Registre o commit que alterou o workflow e copie a linha que conecta os jobs.

## Etapa 10 Artefato publicado e mudança visível

### Q19

O que o path ./site seleciona para o artefato de publicação? Por que precisamos conferir esse caminho?

Resposta

Observação após a execução

### Q20

Que evidências ligam a alteração do título à versão que está no endereço publicado?

Resposta

Observação após a execução

Evidência

Registre o endereço do site, o commit do novo título e o link da execução que publicou essa mudança.

## Etapa 11 Bloqueio de uma versão com defeito

### Q21

A execução com falha retirou o site do ar? Explique o que você observou no endereço publicado e no job publicar.

Resposta

Observação após a execução

### Q22

Como a mesma evidência demonstra integração contínua e controle da implantação? Identifique cada parte do processo.

Resposta

Observação após a execução

Evidência

Registre o link da execução com testes reprovados e publicar skipped e o link da recuperação com ambos aprovados.

## Etapa 12 Novo teste e explicação individual do pipeline

### Q23

Integrante

Se alguém remover needs: testes do job publicar, a falha de testes ainda garante o bloqueio? Qual configuração você restauraria e como comprovaria a correção?

Resposta

Observação após a execução

### Q24

Integrante

Escolha um comportamento de uma aplicação que seu grupo poderia construir. Proponha um teste com entrada e resultado esperado e explique em que momento do pipeline ele deve executar.

Resposta

Observação após a execução

Evidência

Registre o link da execução final com seis testes e complete as duas respostas individuais com identificação de cada integrante.
