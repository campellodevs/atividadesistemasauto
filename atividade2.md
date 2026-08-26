# Sistema de Controle de Porta Automática

## 1. Objetivo

Este projeto apresenta a modelagem de um **sistema de controle de uma porta automática de acesso a um edifício**.

O sistema deve detectar a aproximação ou presença de uma pessoa, realizar o processamento dessa informação e controlar automaticamente a abertura e o fechamento da porta.

Além do funcionamento normal, o modelo considera **realimentação**, possíveis **falhas ou perturbações** e mecanismos de **segurança** para evitar acidentes.

---

## 2. Função do sistema

A principal função do sistema é:

> **Permitir a entrada e saída de pessoas de forma automática e segura, abrindo a porta quando uma pessoa for detectada e fechando-a quando a passagem estiver livre.**

O sistema funciona como um **sistema de controle em malha fechada**, pois utiliza sensores para verificar o estado da porta e as condições do ambiente antes de executar determinadas ações.

---

## 3. Entradas

As entradas representam as informações recebidas pelo sistema.

### Sensor de presença

Detecta uma pessoa se aproximando da porta.

**Entrada:** presença detectada ou não detectada.

### Sensor de obstáculo

Verifica se existe uma pessoa ou objeto no caminho da porta.

**Entrada:** caminho livre ou obstáculo detectado.

### Sensor de posição da porta

Informa ao controlador a posição atual da porta.

Exemplos:

- porta aberta;
- porta fechada;
- porta em movimento.

---

## 4. Processamento

As informações dos sensores são enviadas para uma **unidade de controle**, como um controlador eletrônico ou microcontrolador.

O controlador analisa as entradas e decide qual comando deve ser enviado ao motor.

A lógica básica pode ser representada da seguinte maneira:

```text
SE presença detectada
    abrir porta

SE porta estiver aberta
    manter aberta enquanto houver presença

SE não houver presença E caminho estiver livre
    fechar porta

SE obstáculo for detectado durante o fechamento
    interromper fechamento
    reabrir porta
```

---

## 5. Saídas

Depois do processamento, o controlador envia comandos para os dispositivos responsáveis pela ação física do sistema.

A principal saída é o comando enviado ao **motor elétrico da porta**.

Possíveis comandos:

```text
ABRIR
FECHAR
PARAR
```

O motor transforma o comando elétrico em movimento mecânico, movimentando a porta.

---

## 6. Fluxo principal do sistema

O funcionamento normal pode ser resumido como:

```text
Pessoa se aproxima
        ↓
Sensor de presença
        ↓
Controlador
        ↓
Motor recebe comando ABRIR
        ↓
Porta abre
        ↓
Sensor verifica a posição
        ↓
Pessoa passa
        ↓
Sensor deixa de detectar presença
        ↓
Controlador verifica se o caminho está livre
        ↓
Motor recebe comando FECHAR
        ↓
Porta fecha
```

---

## 7. Realimentação

O sistema possui **realimentação (feedback)**.

O sensor de posição informa continuamente ao controlador qual é o estado real da porta.

Por exemplo:

```text
Controlador
     ↓
Motor
     ↓
Porta
     ↓
Sensor de posição
     ↓
Controlador
```

Dessa maneira, o controlador não apenas envia o comando para abrir ou fechar. Ele também consegue verificar se a ação realmente aconteceu.

### Exemplo

O controlador envia:

```text
ABRIR PORTA
```

O sensor posteriormente informa:

```text
PORTA TOTALMENTE ABERTA
```

Essa informação retorna ao controlador e confirma que o comando foi executado corretamente.

---

## 8. Perturbação ou falha

Uma possível perturbação é a presença inesperada de uma pessoa ou objeto enquanto a porta está fechando.

Exemplo:

```text
Porta começa a fechar
        ↓
Pessoa entra no caminho
        ↓
Sensor de obstáculo detecta presença
        ↓
Controlador interrompe o fechamento
```

Outra possível falha seria o motor receber o comando para abrir a porta, mas a porta não atingir a posição esperada.

Nesse caso, o sensor de posição permite identificar que o comando não foi executado corretamente.

---

## 9. Comportamento seguro

A segurança deve possuir prioridade sobre o funcionamento normal do sistema.

Se um obstáculo for detectado durante o fechamento:

```text
Obstáculo detectado
        ↓
PARAR MOTOR
        ↓
REABRIR PORTA
        ↓
Manter aberta
        ↓
Esperar caminho ficar livre
```

Assim, o sistema evita que a porta continue fechando sobre uma pessoa ou objeto.

Em caso de falha crítica, o sistema deve evitar continuar movimentando a porta de maneira descontrolada.

---

## 10. Modelo geral do sistema

O diagrama principal pode ser estruturado desta forma:

```text
                     PERTURBAÇÃO
                  Pessoa/obstáculo
                         ↓
                         ↓
ENTRADA              PROCESSAMENTO                SAÍDA
┌─────────────┐     ┌─────────────────┐     ┌──────────────┐
│ Sensor de   │ ──→ │   Controlador   │ ──→ │    Motor     │
│ presença    │     │                 │     │   elétrico   │
└─────────────┘     └─────────────────┘     └──────┬───────┘
                           ↑                       │
                           │                       ↓
                           │                ┌──────────────┐
                           │                │    Porta     │
                           │                └──────┬───────┘
                           │                       │
                           │    REALIMENTAÇÃO      │
                           │                       ↓
                           └────────────── Sensor de posição
```

O **sensor de obstáculo** também envia informações ao controlador e pode interromper o funcionamento normal sempre que houver risco.

---

## 11. Resumo dos componentes

| Elemento | Função |
|---|---|
| Sensor de presença | Detectar aproximação de pessoas |
| Sensor de obstáculo | Detectar pessoas ou objetos no caminho |
| Controlador | Processar informações e tomar decisões |
| Motor elétrico | Movimentar a porta |
| Porta | Elemento físico controlado |
| Sensor de posição | Informar a posição real da porta |
| Realimentação | Retornar o estado da porta ao controlador |
| Perturbação | Obstáculo ou condição inesperada |
| Sistema de segurança | Parar/reabrir a porta em situação de risco |

---

## 12. Conclusão

A porta automática é um exemplo de **sistema de controle em malha fechada**.

Os sensores fornecem as entradas, o controlador processa as informações e o motor produz a ação necessária. O sensor de posição fornece realimentação sobre o resultado da ação.

Além disso, o sensor de obstáculo permite que o sistema responda a situações inesperadas, garantindo que a porta seja interrompida ou reaberta quando existir risco para uma pessoa.

Portanto, o sistema combina **entrada, processamento, saída, realimentação, tratamento de perturbações e comportamento seguro** para realizar o controle automático da porta.
