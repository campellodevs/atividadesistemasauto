# Sistemas Automatizados

Repositório destinado ao armazenamento e documentação das atividades desenvolvidas na disciplina de **Sistemas Automatizados**.

Aqui estão reunidos diagramas, códigos, simulações, documentações e evidências práticas produzidas ao longo da disciplina.

---

## 📚 Atividades

### 🔹 Atividade 1 — Fundamentos dos Sistemas Automatizados

Modelagem funcional de um sistema automatizado utilizando **diagrams.net**.

A atividade teve como objetivo representar o funcionamento de uma **porta automática de acesso**, identificando os principais elementos presentes em um sistema automatizado.

Foram trabalhados conceitos como:

- Entradas, processamento e saídas
- Sensores e atuadores
- Realimentação
- Perturbações
- Falhas
- Comportamento seguro
- Malha aberta e malha fechada

O projeto foi desenvolvido através de um diagrama funcional, representando o fluxo de informações e ações do sistema.

---

### 🔹 Atividade 2 — Sistemas Automatizados

Continuação dos estudos e aplicação prática dos conceitos apresentados na disciplina.

A atividade está documentada no arquivo:

📄 `atividade2.md`

A respectiva evidência visual também está disponível no repositório:

🖼️ `imagematividade2.png`

---

### 🔹 Atividade 3 — Estação de Monitoramento

Desenvolvimento de um protótipo simulado utilizando **Arduino Uno e Wokwi**, integrando sensores digitais, entrada analógica, medição de temperatura e sinalização.

#### Componentes utilizados

- Arduino Uno
- Pushbutton
- LED
- Resistor
- Potenciômetro
- DHT22

#### Funcionamento

O **pushbutton** funciona como uma entrada digital e controla diretamente o LED.

O botão utiliza `INPUT_PULLUP`:

- `HIGH` → botão liberado → LED apagado
- `LOW` → botão pressionado → LED aceso

O **potenciômetro** representa uma variável analógica e está conectado à entrada `A0`.

| Valor | Estado |
|---:|---|
| 0–399 | NORMAL |
| 400–749 | ATENÇÃO |
| 750–1023 | ALARME |

O **DHT22** realiza a leitura simulada da temperatura:

| Temperatura | Estado |
|---|---|
| < 30 °C | NORMAL |
| 30 °C a < 40 °C | ATENÇÃO |
| ≥ 40 °C | ALARME |
| Leitura inválida | FALHA DE SENSOR |

A decisão integrada utiliza a seguinte prioridade:

`FALHA > ALARME > ATENÇÃO > NORMAL`

Os valores dos sensores e o estado atual do sistema podem ser acompanhados através do **Monitor Serial**.


<img width="708" height="599" alt="image" src="https://github.com/user-attachments/assets/f686c0ca-9ee8-4387-aad8-b9641301bf5a" />

---

## 🛠️ Tecnologias e Ferramentas

- Arduino Uno
- C/C++ para Arduino
- Wokwi
- diagrams.net
- Git
- GitHub

---

## 📁 Organização

Este repositório será atualizado durante o andamento da disciplina.

Cada nova atividade poderá incluir:

- Código-fonte
- Diagramas
- Simulações
- Imagens de evidência
- Documentação
- Casos de teste

A proposta é manter todas as atividades da disciplina centralizadas e documentadas neste repositório.

---

## 👨‍💻 Autor

**Lucca Campello**  
Engenharia de Software

