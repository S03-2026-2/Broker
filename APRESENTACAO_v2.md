# Broker (S03_Broker): Arquitetura MOM e Padrões de Projeto

Intermediário de mensagens do projeto Pokémon. Recebe uma informação de uma aplicação, entrega a quem tem interesse e informa se deu certo ou errado. Não autentica jogadores, não aplica regra de negócio e não acessa o banco de ninguém: o conteúdo das mensagens é opaco para ele.

> Como instalar e executar: veja o [README.md](README.md).

## 1. Arquitetura: MOM

**MOM (Message-Oriented Middleware)** é um intermediário que permite a aplicações independentes se comunicarem por mensagens, de forma assíncrona e desacoplada.

**Modelo adotado: publish/subscribe.** Quem tem uma novidade publica em um tópico, e quem tem interesse assina. Cada assinatura tem a sua própria fila.

```mermaid
flowchart LR
    P[Publicador] -- "POST /publicar" --> B[Broker]
    B --> T[Topico]
    T --> A[Assinatura + Fila]
    A -- "POST na URL (webhook)" --> S[Aplicacao assinante]
    A -. "esgotou as tentativas" .-> E[FilaDeErros]
```

**Por que MOM neste projeto**

- São aplicações independentes, de equipes diferentes: sem intermediário, cada uma teria de conhecer todas as outras.
- O enunciado é feito de eventos: jogador cadastrado, então distribuir cartas.
- Se uma aplicação está fora do ar, a mensagem espera na fila e é reentregue.
- Uma falha não se espalha, e uma aplicação nova só precisa assinar o tópico.

### 1.1 Por que não as outras arquiteturas

| Alternativa | O que é | Por que não neste projeto |
|---|---|---|
| REST ponto a ponto | Cada aplicação chama diretamente as outras por HTTP | Cada uma precisaria conhecer endereço e formato de todas as demais, e se uma cai, quem chamou falha ou trava. No Broker, o publicador só conhece o Broker. Usamos HTTP e JSON apenas como transporte e como interface do Broker, não como arquitetura de integração |
| SPA | Aplicação web de interface em que o navegador carrega uma página e atualiza o conteúdo sozinho | É uma arquitetura de front-end para aplicações com usuário final. O Broker é um serviço de back-end cujo papel é integrar aplicações. O painel é uma página única de acompanhamento, mas é um recurso auxiliar: a lógica fica no servidor, e a página só consulta a API e exibe |
| MVC | Separa modelo, visão e controlador em aplicações com interface | O Broker não tem visões: responde JSON. A organização é por responsabilidade (`comum`, `servidor`, `cliente`, `api`), e a API apenas traduz HTTP em chamadas ao núcleo |
| Pedido e resposta (RPC) pelo Broker | Quem pede espera a resposta de uma aplicação específica | Chegou a ser modelado e foi retirado após o retorno do professor. Prende o solicitante ao destino: se o destino está fora do ar, ele fica esperando |
| Banco de dados compartilhado | As aplicações trocam informação por uma base comum | Acopla todas as equipes ao mesmo esquema e fere a regra de que cada aplicação é dona dos seus dados |

A comparação com um broker pronto (RabbitMQ) está na seção 3.

### 1.2 Elementos do MOM no código

| Elemento do MOM | Classe | Papel |
|---|---|---|
| Produtor | `Publicador` | Cria a mensagem e entrega ao Broker |
| Broker | `Broker` | Valida, roteia, reentrega e informa o status |
| Canal (tópico) | `Topico` | Identificado pelo nome, gerencia suas assinaturas |
| Consumidor | `Assinante` | Recebe a mensagem e lança exceção se falhar |
| Inscrição | `Assinatura` | Liga tópico e assinante, conta as tentativas |
| Fila | `Fila` | Guarda as mensagens pendentes de cada assinatura |
| Dead letter queue | `FilaDeErros` | Guarda o que esgotou as tentativas, com o motivo |
| Transporte | API HTTP e `AssinanteWebhook` | Recebe publicações e entrega por POST |

### 1.3 Fluxo, garantias e limites

1. A aplicação publica e recebe **202** com o id da mensagem.
2. O Broker valida o envelope e localiza o tópico.
3. Tenta entregar a cada assinante, por POST na URL cadastrada.
4. Se o assinante responde 2xx, concluído. Se não, a mensagem fica na fila da assinatura.
5. A reentrega repete a tentativa (3 por padrão) e, esgotadas, envia para a fila de erros.

- Entrega **"pelo menos uma vez"**: o receptor deve ignorar ids repetidos.
- O ACK significa **"aceito"**, não "processado".
- Desacopla identidade e tempo, mas não o **contrato** (nomes de tópicos e formato dos dados).
- Tudo em memória, sem garantia de ordem, chave de API única e opcional.

## 2. Padrões de projeto

| Padrão | Categoria | Problema que resolve | Onde está no código |
|---|---|---|---|
| Observer | Comportamental | Notificar vários interessados sem que o Broker os conheça | `Assinante`, `Topico`, `Broker.publicar` |
| Adapter | Estrutural | O núcleo fala em objetos Python, e o assinante remoto fala HTTP | `AssinanteWebhook` |
| Facade | Estrutural | Esconder um subsistema com várias classes atrás de poucas operações | `Broker` |
| Proxy remoto | Estrutural | Usar um Broker em outro processo como se fosse local | `ClienteHttpBroker` |
| Factory | Criacional | Centralizar a criação de objetos e esconder detalhes de construção | `Mensagem.criar` e a fábrica de assinantes da API |

```mermaid
classDiagram
    class Assinante {
        <<interface>>
        +receber(mensagem)
    }
    class AssinanteWebhook {
        +receber(mensagem)
    }
    class Assinatura {
        +tentar(mensagem)
    }
    class Topico {
        +adicionar_assinatura()
        +remover_assinatura()
    }
    class Broker {
        +publicar(mensagem)
        +assinar(topico, assinante)
        +listar_topicos()
    }
    class ServicoDePublicacao {
        <<interface>>
        +publicar(mensagem)
    }
    class ClienteHttpBroker {
        +publicar(mensagem)
    }
    class Publicador {
        +publicar(topico, dados)
    }
    Assinante <|.. AssinanteWebhook : Adapter
    Assinatura --> Assinante : Observer
    Topico "1" *-- "0..*" Assinatura
    Broker "1" *-- "0..*" Topico : Facade
    ServicoDePublicacao <|.. Broker
    ServicoDePublicacao <|.. ClienteHttpBroker : Proxy remoto
    Publicador --> ServicoDePublicacao
```

### 2.1 Observer (comportamental)

**Problema.** Quando uma mensagem é publicada, um número variável de aplicações precisa ser avisado. O Broker não pode conhecer cada uma delas.

**Solução.** `Assinante` é a interface do observador, com um único método, `receber`. O `Topico` guarda e gerencia as assinaturas (`adicionar_assinatura`, `remover_assinatura`), e o `Broker.publicar` percorre as assinaturas do tópico e notifica cada uma.

```python
# Broker.publicar (trecho)
for assinatura in assinaturas:
    self._entregar(assinatura, mensagem)   # cada observador é notificado
```

**Benefício.** Um novo observador entra sem alterar nada do núcleo (aberto/fechado). A camada HTTP foi acrescentada assim: o `AssinanteWebhook` implementa `Assinante`, e `Topico`, `Assinatura` e `Fila` não mudaram.

**Observação.** Em relação ao GoF, a notificação é feita pelo `Broker` (e não pelo próprio `Topico`), com o tópico como registro dos observadores. É o Observer distribuído, o publish/subscribe, com um intermediário entre quem publica e quem recebe.

### 2.2 Adapter (estrutural)

**Problema.** O núcleo trabalha com o contrato `Assinante.receber(mensagem)`: recebe um objeto `Mensagem` e sinaliza falha por exceção. Já o assinante remoto é uma aplicação que só entende HTTP: recebe JSON em um POST e responde com um código de status. As duas interfaces são incompatíveis.

**Solução.** O `AssinanteWebhook` implementa o contrato esperado pelo núcleo e o traduz para a interface HTTP, **nas duas direções**:

```python
class AssinanteWebhook(Assinante):            # Adapter: cumpre o contrato do núcleo
    def receber(self, mensagem):
        corpo = {"id": mensagem.id, "topico": mensagem.topico,
                 "dados": mensagem.dados,
                 "data_criacao": mensagem.data_criacao.isoformat()}   # objeto -> JSON
        resposta = self._cliente.post(self._url, json=corpo)          # adaptado: cliente HTTP
        if not resposta.is_success:                                   # status HTTP -> exceção
            raise ErroDeComunicacaoError(f"{self._url} respondeu {resposta.status_code}")
```

| Papel | Quem é |
|---|---|
| Target (interface esperada) | `Assinante` |
| Adapter | `AssinanteWebhook` |
| Adaptee (interface incompatível) | Cliente HTTP e o endpoint do assinante |
| Client | `Assinatura`, que chama `receber` sem saber que é HTTP |

**Por que é um Adapter de fato.** Ele não apenas repassa dados: converte a representação (objeto `Mensagem` em JSON) e o modo de sinalizar o resultado (código de status HTTP em exceção ou ausência dela). Sem ele, o núcleo precisaria conhecer HTTP.

### 2.3 Facade (estrutural)

**Problema.** Por trás de uma publicação há vários objetos e regras: tópicos, assinaturas, filas, contagem de tentativas, fila de erros e registro de eventos. Quem usa o Broker não deveria conhecer nada disso.

**Solução.** O `Broker` expõe uma interface pequena e esconde o subsistema:

```python
broker.assinar("jogador.criado", assinante)   # cria tópico, assinatura e fila
broker.publicar(mensagem)                     # valida, roteia, reentrega, registra
broker.listar_topicos()                       # consulta
```

**Benefício.** As classes internas (`Topico`, `Assinatura`, `Fila`, `FilaDeErros`) não conhecem o `Broker`, e podem mudar sem afetar quem o usa. A API HTTP apenas expõe essa fachada pela rede.

### 2.4 Proxy remoto (estrutural)

**Problema.** Uma aplicação em outro processo ou máquina quer publicar como se o Broker fosse um objeto local.

**Solução.** O `ClienteHttpBroker` **mantém a mesma interface** do `Broker` (`ServicoDePublicacao`) e encaminha cada chamada por HTTP:

```python
class ClienteHttpBroker(ServicoDePublicacao, ServicoDeInspecao):
    def publicar(self, mensagem):                       # mesma assinatura do Broker local
        return self._chamar("POST", "/publicar", json=...)["id"]
```

**Benefício.** O `Publicador` funciona com o Broker local ou com o remoto sem nenhuma alteração.

### 2.5 Factory (criacional)

**Problema.** A criação de uma mensagem envolve gerar id e data e copiar os dados. Espalhar isso pelo código duplica lógica e permite criar mensagens incoerentes.

**Solução.** O método de fábrica `Mensagem.criar` concentra a criação:

```python
@classmethod
def criar(cls, topico, dados):
    return cls(topico=topico, dados=dict(dados))   # id e data são gerados aqui
```

Além disso, a API recebe uma **função fábrica de assinantes** (`fabrica_assinante`). Ela cria o `AssinanteWebhook` a partir de uma URL, e a API depende só da abstração `Assinante`. Nos testes, essa fábrica é trocada por uma versão que não usa a rede.

**Observação.** É uma fábrica simples (método de fábrica estático e função fábrica), e não o Factory Method clássico do GoF, que usa uma hierarquia de criadores.

### 2.6 Como distinguir padrões parecidos

| | Muda a interface? | Intenção | No Broker |
|---|---|---|---|
| Adapter | Sim: converte uma interface em outra | Compatibilizar o incompatível | `AssinanteWebhook` converte HTTP no contrato `Assinante` |
| Proxy | Não: mesma interface do objeto real | Representar um objeto em outro lugar | `ClienteHttpBroker` representa o Broker remoto |
| Facade | Cria uma interface nova e mais simples | Esconder a complexidade de um subsistema | `Broker` esconde tópicos, filas e tentativas |

| | Quem conhece quem | No projeto |
|---|---|---|
| Observer | O sujeito conhece seus observadores | `Topico` guarda as assinaturas |
| Publish/subscribe | Publicador e assinante não se conhecem, há um intermediário | O Broker como um todo (a arquitetura MOM) |

### 2.7 Padrões que não adotamos, e por quê

| Padrão | Por que não |
|---|---|
| Strategy | A política de reentrega hoje é um parâmetro (número de tentativas e intervalo). O padrão só se justificaria com várias políticas intercambiáveis (sem reentrega, espera crescente). Fica como evolução |
| Singleton | O Broker é criado em um único ponto e injetado onde é usado. Evitamos estado global para manter os testes isolados |
| Decorator | Não há comportamentos opcionais a empilhar sobre um mesmo objeto. O retry e o registro de eventos fazem parte do fluxo do Broker |
| Command | As mensagens são dados (um envelope), e não operações a executar. A ação é do assinante |
| State | Uma assinatura só está ativa ou inativa (um valor booleano). Não há comportamento que mude por estado a ponto de justificar classes de estado |
| Builder | A `Mensagem` tem poucos campos e é criada por `Mensagem.criar`. Um construtor passo a passo só acrescentaria complexidade |

## 3. RabbitMQ × Broker do projeto

O RabbitMQ é um broker maduro, baseado em AMQP e usado em Python com a biblioteca `pika`. No exemplo da aula ele é o broker e o código é só cliente. No nosso projeto, o Broker é o produto desenvolvido.

**Mapeamento de conceitos**

| RabbitMQ | Broker do projeto |
|---|---|
| Exchange (roteamento por chave) | `Topico` (nome exato) |
| Queue | `Fila` (uma por assinatura) |
| Binding | `Assinatura` |
| Producer | `Publicador` |
| Consumer | `Assinante` |
| Dead letter exchange e queue | `FilaDeErros` |
| Ack do consumidor | Resposta HTTP 2xx |
| Nack e reenfileiramento | Falha, reentrega e nova tentativa |

**Principais diferenças**

| Aspecto | RabbitMQ | Broker do projeto |
|---|---|---|
| Protocolo | AMQP, binário | HTTP com JSON |
| Direção da conexão | O consumidor se conecta ao broker | O Broker chama o assinante (webhook) |
| Persistência | Mensagens e filas duráveis em disco | Tudo em memória |
| Confirmação | Ack explícito no protocolo | Resposta HTTP 2xx |
| Roteamento | Vários tipos de exchange, com curingas | Nome exato do tópico |
| Alta disponibilidade | Clusters e filas replicadas | Instância única |
| Segurança | Usuários, permissões e TLS | Chave de API única e opcional |
| O que a outra equipe precisa | Cliente AMQP (como o pika) | Qualquer coisa que fale HTTP |

**Por que construímos o nosso**

- O objetivo do projeto é construir o Broker e aplicar SOLID e padrões de projeto.
- HTTP é o denominador comum: a outra equipe só precisa de uma rota que aceite POST.
- Em um sistema real, a escolha seria o RabbitMQ, pela persistência e pela alta disponibilidade.

## 4. Perguntas prováveis

**Isso é mesmo um Adapter?** Sim. O núcleo espera `Assinante.receber(Mensagem)`, e o que existe do outro lado é um endpoint HTTP que recebe JSON e responde com um status. O `AssinanteWebhook` traduz nas duas direções (objeto em JSON, status em exceção). Sem ele, o núcleo teria de conhecer HTTP.

**Por que não SPA?** SPA é uma arquitetura de front-end para aplicações com interface de usuário. O Broker é um serviço de integração, sem usuário final. O painel é uma página única, mas auxiliar: só consulta a API e exibe.

**Por que não usar REST entre as aplicações?** Porque isso criaria dependência direta entre todas elas. Usamos REST (HTTP e JSON) como forma de falar com o Broker, e o Broker é quem desacopla as aplicações entre si.

**Qual a diferença entre Observer e publish/subscribe?** No Observer, o sujeito conhece seus observadores, dentro de um processo. No publish/subscribe há um intermediário e quem publica não conhece quem recebe. O `Topico` e o `Assinante` são o Observer, e o Broker, como um todo, é o publish/subscribe.

**Por que Facade, e não Mediator?** As classes internas (`Topico`, `Assinatura`, `Fila`) não conhecem o `Broker`, e ele apenas simplifica o acesso a elas, o que é característico do Facade. O papel de mediador entre as aplicações é da arquitetura, o MOM.

**Se o assinante falha?** O Broker registra a falha, mantém a mensagem na fila da assinatura e tenta de novo, até 3 vezes. Esgotadas as tentativas, ela vai para a fila de erros com o motivo, e pode ser reprocessada só para o assinante que falhou.

**A mensagem nunca se perde?** Enquanto o Broker está no ar, a entrega é "pelo menos uma vez". Se ele for reiniciado, o que está em memória se perde, e é por isso que, em um sistema real, usaríamos um broker com persistência.
