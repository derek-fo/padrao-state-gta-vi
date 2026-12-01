# Padrão State: as estrelas de procurado em Vice City

Trabalho de Padrões de Projeto: o padrão **State** contado por meio de uma analogia com o sistema de procurado da série GTA, ambientada no GTA VI.

**Integrante:** Derek Formentin de Oliveira

**Slides:** [`slides.pdf`](slides.pdf)

---

## A história

Em Vice City, a polícia tem uma rotina simples: patrulhar. Enquanto ninguém faz nada de errado, ela só circula.

Até que Jason e Lucia assaltam uma loja. Acende **uma estrela**, e um policial a pé tenta abordá-los. Eles fogem, e acende a **segunda**: agora são viaturas na perseguição. Com **três**, entra o helicóptero. Com **quatro**, a polícia passa a atirar. Com **cinco**, chega a SWAT com blindados. Com **seis**, a cidade vira um caos total. É a mesma polícia, agindo de um jeito completamente diferente a cada nível.

A primeira solução foi a mais óbvia: a central de polícia ganhou um manual gigante. Cada ação (perseguir, atirar, bloquear, desistir da busca) virou uma lista de regras: "se for 1 estrela, faz isto; se forem 3, faz aquilo; se forem 6...". Isso funcionou enquanto havia poucos níveis. Quando criaram a sexta estrela, foi preciso abrir **todas** as ações e acrescentar mais um caso. Alguém esqueceu de colocar a regra no "desistir da busca", e a polícia nunca parava de procurar, mesmo com os dois escondidos havia horas. Além disso, nada impedia um salto absurdo, como um assalto pequeno levar direto às seis estrelas.

A virada foi parar de espalhar as regras pelas ações e juntá-las por nível. Cada nível de estrela virou um **protocolo** completo, que sabe como perseguir, quem mandar, quando atirar e para qual nível pode subir ou descer. A central apenas guarda qual é o protocolo atual e, a cada situação, pergunta a ele: "o que eu faço agora?". Quando o nível muda, ela só troca o protocolo por outro.

E o nível muda nos dois sentidos. Um crime novo faz o protocolo atual passar para o de cima. Mas quando Jason e Lucia trocam de roupa e se misturam ao público de uma balada, a polícia perde a descrição dos dois, e o nível desce.

Depois criaram um estado novo, a **busca**: as estrelas ficam piscando enquanto a polícia procura sem ver ninguém. Se ela avistar os dois de novo, as estrelas voltam. Se o tempo passar sem ninguém ser encontrado, tudo volta à patrulha. Para isso, bastou criar mais um protocolo. Nenhum dos outros precisou ser tocado.

Isso é o padrão **State**: um objeto que muda de comportamento quando seu estado interno muda, como se tivesse trocado de classe.

---

## Roteiro dos slides

| Slide | Momento | O que aparece | Palavra | O que é contado |
|---|---|---|---|---|
| 1 | Situação | Vice City à noite vista de cima, com um helicóptero | — | A polícia de Vice City tem uma rotina simples: patrulhar. Enquanto ninguém faz nada de errado, ela só circula. |
| 2 | Problema | Jason e Lucia assaltando uma loja + 1 estrela | — | Acende a primeira estrela. Um policial a pé tenta abordá-los. |
| 3 | Problema | Jason apontando a arma para uma viatura parada na rua + 2 estrelas | — | Eles fogem, e acende a segunda. Agora são viaturas na perseguição. |
| 4 | Problema | Fuga de moto com helicóptero e viatura atrás + 3 estrelas | — | Com três estrelas, entra o helicóptero. |
| 5 | Problema | Lucia atirando de dentro do carro + 4 estrelas | — | Com quatro, a polícia passa a atirar. |
| 6 | Problema | Blindado da polícia avançando + 5 estrelas | — | Com cinco, chega a SWAT com blindados. |
| 7 | Problema | Jason e Lucia diante de um incêndio + 6 estrelas | 6 | Com seis, a cidade vira um caos total. É a mesma polícia, agindo de um jeito completamente diferente a cada nível. |
| 8 | Tentativa ingênua | Um quadro de detetive, com fotos e papéis ligados por linhas vermelhas para todo lado | if | A central ganha um manual gigante, em que tudo está ligado com tudo. Cada ação (perseguir, atirar, bloquear, desistir) vira uma lista: "se 1 estrela, faz isto; se 3, aquilo; se 6...". |
| 9 | Tentativa ingênua | Jason e Lucia escondidos, com as luzes da polícia na janela | — | Quando criaram a 6ª estrela, foi preciso mexer em todas as ações. Esqueceram a regra do "desistir da busca", e a polícia nunca parava de procurar. E nada impedia um assalto pequeno de levar direto às 6 estrelas. Não se sustenta. |
| 10 | Virada | Seis pastas, cada uma com o seu número de estrelas, e o meme do homem apontando para a cabeça | Protocolos | Cada nível vira um protocolo completo: sabe perseguir, quem mandar, quando atirar e para onde subir ou descer. A central só pergunta ao protocolo atual: "o que eu faço agora?" |
| 11 | Virada | A fileira de estrelas, com uma nova acendendo | — | Um crime novo faz o protocolo atual passar para o de cima. Quem decide é o próprio nível: de 2 estrelas se vai para 3, nunca direto para 6. |
| 12 | Virada | Jason e Lucia com outra roupa, numa balada | — | A polícia perde a descrição dos dois, e o nível desce. O estado vai e volta. |
| 13 | Virada | Estrelas piscando | — | Criaram um estado novo, a busca: as estrelas piscam enquanto a polícia procura sem ver ninguém. Se avistar de novo, volta às estrelas. Se o tempo passar, volta à patrulha. Bastou criar mais um protocolo, e nenhum outro foi tocado. |
| 14 | Revelação | Jason e Lucia em destaque, com as seis estrelas acesas | State | Isso é o padrão State. Cada elemento da história é ligado ao padrão (tabela abaixo). |
| 15 | Moral | Botão com um carregamento girando | — | Em React, o botão "Enviar" age diferente em `idle`, `loading`, `success` e `error`. A mesma ideia aparece no `useReducer` e no XState. |
| 16 | Moral | Balança: de um lado, as seis estrelas; do outro, um interruptor de luz | Quando? | Vale usar com muitos estados e transições com regras. Para algo de dois estados, como um interruptor (liga/desliga), é exagero: um `if` resolve. |
| 17 | Créditos | — | (livre) | Nome do integrante e link do repositório. |

---

## Ligação entre a história e o padrão

| Na história | No padrão |
|---|---|
| A polícia (a central) | **Contexto**: guarda uma referência ao estado atual e delega a ele o comportamento |
| A ideia de "protocolo de atuação" (perseguir, atirar, bloquear, desistir, subir ou descer de nível) | **Interface State**: os métodos que todo estado precisa ter |
| Patrulha, 1 a 6 estrelas, busca | **Estados concretos**: cada um implementa o comportamento daquele estado |
| A central perguntar ao protocolo atual o que fazer | **Delegação**: o contexto chama o método do estado atual |
| Estrelas acendendo e apagando | **Transição de estado**: o contexto troca o objeto de estado, nos dois sentidos |
| Cometer um crime, trocar de roupa, ser avistado, o tempo passar | **Eventos** que disparam as transições |
| Cada nível saber para onde pode ir (de 1 estrela para 2, nunca direto para 6) | Os **próprios estados controlam as transições** |
| O estado de busca, criado sem mexer nos outros | **Princípio Aberto/Fechado**: aberto para extensão, fechado para modificação |
| O manual com uma lista de "se" em cada ação | **Condicionais (`if`/`switch`) espalhadas pelo código**: a solução sem o padrão |

---

## Onde aparece em software de verdade

- **Interfaces em React:** um botão de envio com os estados `idle → loading → success | error`. Sem o padrão, o componente acumula flags (`isLoading`, `isError`, `isSuccess`) que podem ficar verdadeiras ao mesmo tempo e gerar estados impossíveis. Com o padrão, existe um único status, e cada status define o que é mostrado e quais transições são aceitas. O `useReducer` e bibliotecas como o **XState** seguem essa ideia.
- **Inteligência artificial em jogos:** o próprio sistema de procurado, e inimigos que alternam entre patrulhar, desconfiar, perseguir e atacar, costumam ser implementados como máquinas de estado.
- **Pedidos em lojas virtuais:** aguardando pagamento, pago, enviado, entregue e cancelado. "Cancelar" funciona de um jeito diferente em cada fase.
- **Conexão TCP:** estabelecida, ouvindo e fechada. É o exemplo clássico do livro da GoF.

---

## Pontos fortes

- Elimina condicionais grandes repetidas em vários métodos.
- Cada estado fica em um lugar só (**Princípio da Responsabilidade Única**).
- É fácil adicionar estados novos sem alterar os existentes (**Princípio Aberto/Fechado**).
- As transições ficam explícitas e controladas, o que impede estados impossíveis.

## Pontos fracos

- É exagero quando há poucos estados ou quando eles quase não mudam o comportamento: um `if` resolve.
- Gera muitas classes pequenas.
- A lógica de transição fica distribuída entre os estados, o que dificulta enxergar o fluxo completo de uma vez.
- Os estados podem precisar acessar dados do contexto, o que cria acoplamento entre eles.

---

## Fontes das imagens

| Slide | Imagem | Fonte |
|---|---|---|
| 1 | Vice City à noite com helicóptero | [link] |
| 2 | Jason e Lucia assaltando uma loja | [link] |
| 3 | Jason diante de uma viatura | [link] |
| 4 | Fuga de moto com helicóptero | [link] |
| 5 | Lucia atirando do carro | [link] |
| 6 | Blindado da polícia | [link] |
| 7 | Jason e Lucia diante do incêndio | [link] |
| 8 | Quadro de detetive | [link] |
| 9 | Jason e Lucia escondidos, luzes da polícia na janela | [link] |
| 10 | Meme do homem apontando para a cabeça (pastas: ícones próprios) | [link] |
| 11 | Estrela acendendo (ícones próprios) | — |
| 12 | Jason e Lucia na balada, com outra roupa | [link] |
| 13 | Estrelas piscando (ícones próprios) | — |
| 14 | Jason e Lucia em destaque | [link] |
| 15 | Botão com carregamento (ícones próprios) | — |
| 16 | Balança e interruptor (ícones próprios) | — |

*Grand Theft Auto VI © Rockstar Games / Take-Two Interactive. Imagens usadas apenas para fins educacionais.*

---

## Referências

- REFACTORING GURU. *State*. Disponível em: https://refactoring.guru/pt-br/design-patterns/state
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- GUERRA, Eduardo. *Design Patterns com Java: projeto orientado a objetos guiado por padrões*. Casa do Código.
