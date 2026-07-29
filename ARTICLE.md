# Do Prompt ao Produto: 7 práticas para usar IA no desenvolvimento sem terceirizar o raciocínio

![Capa: pessoa desenvolvedora colaborando com inteligência artificial](./images/capa-do-prompt-ao-produto.png)

Modelos generativos conseguem explicar código, sugerir testes, encontrar hipóteses para um bug e acelerar tarefas repetitivas. O problema começa quando velocidade é confundida com qualidade.

Código produzido rapidamente ainda pode conter uma regra de negócio errada, uma dependência inexistente ou uma falha de segurança. A IA gera possibilidades; quem desenvolve continua responsável por entender o problema, validar a solução e decidir o que será entregue.

Este artigo apresenta sete práticas para usar IA como parceira de desenvolvimento sem transformar o próprio raciocínio em uma etapa opcional.

## 1. Comece pelo problema, não pela ferramenta

“Crie um sistema completo” parece um pedido objetivo, mas esconde quase todas as decisões importantes. Quem utilizará o sistema? Qual comportamento é indispensável? Quais restrições existem? Como saberemos que a tarefa terminou?

Antes de abrir o chat, escreva uma frase de problema:

> Pessoas usuárias precisam consultar o status de um pedido usando seu código, sem acessar dados de outros clientes.

Depois, converta essa frase em critérios observáveis:

- aceitar apenas códigos no formato esperado;
- devolver `404` quando o pedido não existir;
- impedir acesso a pedidos de outra conta;
- registrar falhas sem armazenar dados sensíveis;
- cobrir os cenários principais com testes.

Com isso, a IA deixa de tentar adivinhar o produto e passa a trabalhar sobre um contrato verificável.

## 2. Entregue contexto em camadas

Um bom prompt técnico não precisa ser enorme. Precisa conter o contexto que altera a resposta.

Uma estrutura simples funciona bem:

```text
Objetivo: implementar a consulta de pedidos.
Stack: Node.js, Express e PostgreSQL.
Contexto: a autenticação já adiciona userId à requisição.
Restrições: não adicionar novas dependências.
Critérios: validar o código, verificar o proprietário e incluir testes.
Saída esperada: plano curto antes do código.
```

Comece com o objetivo e as restrições. Acrescente arquivos, erros ou exemplos somente quando eles forem necessários. Contexto em camadas reduz ruído e facilita perceber quando uma premissa está errada.

Evite enviar segredos, tokens, dados pessoais ou informações internas que não sejam indispensáveis. Se um exemplo real contiver dados sensíveis, substitua-os por valores fictícios antes de utilizá-lo.

## 3. Peça um plano antes da implementação

Quando a tarefa possui várias decisões, solicitar código imediatamente dificulta a revisão. Peça primeiro:

1. interpretação do problema;
2. arquivos que provavelmente serão alterados;
3. riscos e dúvidas;
4. sequência de implementação;
5. estratégia de validação.

Esse pequeno intervalo cria um ponto de controle. É mais barato corrigir uma premissa no plano do que reescrever uma solução inteira.

Se o plano incluir uma biblioteca desnecessária, ignorar uma regra de negócio ou alterar uma área fora do escopo, ajuste a direção antes de gerar código.

## 4. Divida tarefas grandes em ciclos curtos

![Fluxo de colaboração entre pessoa desenvolvedora e IA](./images/fluxo-humano-ia.png)

Trabalhar em ciclos curtos torna o resultado mais previsível:

```text
contexto → proposta → mudança pequena → teste → revisão → próxima mudança
```

Em vez de pedir uma aplicação inteira, divida o trabalho:

- definir o contrato do endpoint;
- implementar a validação da entrada;
- consultar o banco;
- aplicar a regra de autorização;
- adicionar testes;
- revisar erros e logs;
- atualizar a documentação.

Cada etapa produz evidência para a próxima. Quando algo falha, o espaço de investigação é menor e a correção fica mais simples.

## 5. Valide em três níveis

Uma resposta convincente não é prova de que a solução funciona. Valide o resultado em três níveis.

### Validação automática

Execute os mecanismos do projeto:

- testes;
- lint;
- verificação de tipos;
- build;
- análise de dependências.

### Validação de comportamento

Simule o uso real:

- caminho feliz;
- entradas vazias ou inválidas;
- recurso inexistente;
- falta de permissão;
- indisponibilidade de um serviço externo.

### Validação humana

Leia o que mudou e responda:

- eu consigo explicar esta solução?
- as regras de negócio estão representadas?
- a alteração ficou restrita ao escopo?
- há dados sensíveis em código, logs ou commits?
- a manutenção ficou mais fácil ou mais difícil?

Se você não consegue explicar uma parte importante, ela ainda não está pronta para ser entregue.

## 6. Transforme a IA em revisora, não em autoridade

Depois da implementação, mude o papel do modelo. Em vez de pedir aprovação, peça contestação:

```text
Revise esta alteração como uma pessoa mantenedora crítica.
Procure falhas de lógica, segurança, tratamento de erros,
testes ausentes e complexidade desnecessária.
Classifique os achados por impacto e explique como reproduzi-los.
Não proponha mudanças cosméticas.
```

Essa abordagem ajuda a encontrar pontos cegos, mas os achados também precisam ser verificados. A IA pode levantar uma hipótese incorreta com a mesma confiança usada para descrever um problema real.

Use documentação oficial, testes reproduzíveis e o comportamento do sistema como fontes de verdade.

## 7. Registre decisões e aprendizados

O maior ganho não é apenas gerar código mais rápido. É construir um processo que possa ser repetido.

Ao final da tarefa, registre:

- objetivo;
- decisões importantes;
- alternativas descartadas;
- testes executados;
- limitações conhecidas;
- próximos passos.

Também vale pedir uma explicação curta da solução e reescrevê-la com suas próprias palavras. Esse exercício revela lacunas de entendimento e transforma a interação em aprendizado ativo.

Prompts úteis podem ser versionados junto ao projeto, principalmente quando representam um processo recorrente de planejamento, revisão ou documentação.

## Um checklist antes do commit

Use esta lista como último ponto de controle:

- [ ] O problema e os critérios de aceitação estão claros?
- [ ] Nenhum segredo ou dado sensível foi compartilhado ou versionado?
- [ ] Eu revisei todas as alterações?
- [ ] Testes, lint, tipos e build aplicáveis foram executados?
- [ ] Cenários de erro e autorização foram verificados?
- [ ] Dependências e APIs sugeridas realmente existem?
- [ ] Consigo explicar o código sem consultar a resposta da IA?
- [ ] A documentação foi atualizada?

## A melhor automação preserva a autoria

Usar IA com responsabilidade não significa fazer tudo manualmente. Significa automatizar a parte mecânica e manter julgamento humano onde existe impacto.

Defina o problema, forneça contexto, trabalhe em ciclos pequenos e cobre evidências. Assim, a IA deixa de ser uma máquina de respostas e se torna uma ferramenta de engenharia.

## Agora é com você

Escolha uma tarefa pequena do seu projeto e aplique o ciclo:

**contexto → plano → implementação → teste → revisão → documentação**.

Depois, compare o resultado com uma tentativa baseada apenas em “gere o código”. Se este método ajudou, compartilhe o aprendizado e o repositório com outra pessoa desenvolvedora.

---

*Artigo criado com apoio de IA generativa, revisão e curadoria de Caio Dal Ré. Os prompts e o processo completo estão disponíveis em [PROMPTS.md](./PROMPTS.md).*
