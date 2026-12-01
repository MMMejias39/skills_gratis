---
name: orquestracao-multiagente-com-evidencia
description: Contrato de extração com evidência literal, papéis com poder de bloqueio e score aberto para um fluxo multiagente que decide com consequência — evita decisão plausível sem prova. Carregar ANTES de projetar um sistema multiagente que prioriza, classifica ou recomenda algo com efeito real, ou antes de revisar um fluxo de agentes que já está tomando decisão.
---

# Orquestração multiagente com evidência

Revisado em: 2026-11-30

Estas regras vêm de um protótipo de orquestração multiagente que priorizava casos com consequência; o registro de origem está na proveniência desta skill. Vários agentes conversando produzem texto plausível, não decisão confiável. O que separa um do outro não é o prompt: é o **contrato** — o que o agente pode afirmar, o que ele é obrigado a declarar como desconhecido, e quem tem poder de barrar.

**Escopo negativo:** esta skill trata da *arquitetura de decisão*. Ela não escolhe modelo, não define prompt e não substitui o responsável técnico pela decisão.

## 1. Use quando / Não use quando

- **Use quando** o fluxo vai priorizar, classificar ou recomendar algo cujo erro tem consequência (risco, segurança, dinheiro, conformidade).
- **Use quando** já existe um agente e a saída dele está boa demais para ser verdade — sinal de que falta evidência.
- **Não use quando** for geração de conteúdo sem consequência (resumo, rascunho, brainstorming).
- **Não use quando** o fluxo é de um agente só: o custo de orquestração não se paga.

## 2. Entradas / pré-requisitos

- O **texto de origem** que o sistema pode ler — e a garantia de que ele é **somente leitura**.
- As **disciplinas** que precisam opinar, e quem é o especialista humano de cada uma.
- A regra de decisão de negócio: o que faz um caso subir de prioridade.
- Quem decide, quem assina e quem responde pelo resultado.
- **Se faltar uma entrada, o caso não entra no conselho:** peça a fonte, registre a pendência e mantenha o caso bloqueado — preencher por inferência é o que G6 proíbe.

## 3. O pipeline

```
relatos → normalização e extração → verificação de evidência
  → conselho de especialistas → prospecção → crítica
  → priorização → distribuição → decisão humana → registro
```

Cada etapa existe para impedir um erro específico: a extração impede a interpretação solta; a verificação impede a citação inventada; o conselho impede o viés de uma disciplina; o crítico impede a ação precipitada; a decisão humana impede o agente de fechar o caso.

## 4. Papéis — e o que cada um **não** pode

| Papel | Faz | Não pode |
|---|---|---|
| **Conselheiros** (um por disciplina) | votar severidade, **abster-se** | votar fora da sua disciplina |
| **Prospector** | ler recorrência e exposição | votar severidade, prever evento |
| **Crítico** | apontar fragilidade, **bloquear aprovação** | aprovar, encerrar caso |
| **Crítico de melhorias** | criticar a ação e devolver ajuste | aprovar, encerrar caso |
| **Especialista humano** | validar, corrigir, pedir evidência, treinar | assinar a decisão final no lugar da pessoa responsável |
| **Pessoa responsável** | decidir, assinar, responder | delegar o encerramento ao sistema |

**Regra que vale para todos: nenhum agente encerra caso.** Fechamento é ato de pessoa física, com verificação de eficácia.

## 5. Os dez guardrails contra alucinação

| # | Guardrail | Falha que motivou | Como se manifesta |
|---|---|---|---|
| **G1** | Evidência literal obrigatória | citação inventada passava como prova | cada asserção aponta trecho do texto; o que não localiza, bloqueia |
| **G2** | Abstenção permitida | conselheiro opinava fora da disciplina para não ficar de fora | o agente pode dizer "não é minha disciplina", e isso fica registrado |
| **G3** | Elevação assimétrica | rebaixamento apagava o parecer mais grave | o conselho pode subir a severidade; **nunca reduzir** |
| **G4** | Divergência vai para humano | divergência era resolvida por média | diferença ≥ 2 pontos **entre conselheiros** exige decisão explícita de pessoa |
| **G5** | Nenhum agente encerra caso | sistema assinava o que não podia assinar | fechamento só por pessoa, com verificação |
| **G6** | Lacuna declarada | campo vazio era preenchido por inferência | campo "desconhecido" preenchido, em vez de inferência |
| **G7** | Número exige fonte | medição sem origem virava fato na decisão | medição sem origem vira pendência de coleta |
| **G8** | Log imutável | parecer contrário sumia do registro | autor, hora, motivo e parecer contrário no registro |
| **G9** | Dado individual minimizado | dado individual sensível aparecia na saída | exposição agregada; nunca nome, diagnóstico ou dado sensível |
| **G10** | Somente leitura na origem | escrita no sistema de onde o dado veio | nenhuma escrita no sistema oficial de onde o dado veio |

## 6. Score aberto e refazível

```
base   = 100 × (wS·severidade + wP·probabilidade + wE·exposição)
risco  = base × fBarreira × fConfiança
prio   = min(100, risco × (1 + envelhecimento))
```

- **Pesos são política, não verdade.** Declare-os, versione-os com motivo e permita que qualquer pessoa refaça a conta e discorde com argumento.
- **Entradas do score têm fonte:** `severidade` vem de cada conselheiro; `probabilidade` e `exposição` vêm do bloco do prospector; número sem fonte vira pendência de coleta (G7) e o score não fecha.
- **Fatores com faixa declarada:** `fBarreira` ∈ [0,8; 1,2] (barreira testada reduz, ausente eleva); `fConfiança` ∈ [0,5; 1,0] = média das `confianca` dos blocos que votaram, abstenção fora; `envelhecimento` ∈ [0; 0,5] = dias sem verificação ÷ prazo da faixa. Fora da faixa é bloqueio, nunca ajuste silencioso.
- **Faixas com prazo**: P1 ≥ 60 (24 h) · P2 ≥ 50 (72 h) · P3 ≥ 42 (7 dias) · P4 < 42 (30 dias).
- **Prazo e risco são dimensões diferentes.** Prazo regulatório sobe a faixa, mas não transforma risco baixo em prioridade máxima.
- **Score caixa-preta não se audita** — e decisão que não se audita não se defende.

## 7. O ciclo de validação permanente

O agente não é oráculo: é especialista digital que **conversa com o especialista humano da área**.

| Evento | Gatilho | Efeito |
|---|---|---|
| `valida` | agente e especialista concordam | confiança sobe; vira exemplo positivo |
| `corrige` | especialista reclassifica | caso devolvido; vira exemplo de correção |
| `pede evidência` | dado crítico ausente | confiança cai até a evidência chegar |
| `treina` | caso vira par de calibração | entra no conjunto de treino |

- **Pesos versionados com motivo, com vigência e rollback.** Publicar nova versão recalcula a fila; compare posição a posição e registre quantos casos mudaram de ordem — sem histórico de versão não se sabe qual política julgou o caso.
- **Mesa multidisciplinar:** caso com **≥ 2 disciplinas** convoca os especialistas correspondentes — e **todos os envolvidos são informados**; fechar sem informar quem opinou é decisão sem contraditório.
- **A fila é recalculada, não editada à mão** — ajuste manual some na próxima publicação de pesos.

## 8. Limites — o que o sistema não faz

- **Não prevê eventos**: o prospector lê recorrência e exposição nos campos do caso.
- **Não substitui** responsável técnico nem autoridade de parada.
- **Não escreve** no sistema oficial — só lê.
- **Não usa** dado individual sensível.
- **Não promete ganho** sem medição de campo; declarar o conjunto sintético é parte do contrato.

## 9. Template — contrato de extração por disciplina

O orquestrador não conhece o modelo: conhece o **formato**. Trocar o modelo não pode mudar o contrato — quem preenche os campos muda, o formato não. Preencha um bloco por disciplina, antes de agregar; o prospector preenche o bloco numérico do score.

```ts
type Extracao = {
  disciplina: string;                  // <disciplina que opina — uma por bloco>
  severidade: 1 | 2 | 3 | 4 | 5;       // <por que este valor e não outro>
  evidencias: { trecho: string }[];    // <cópia literal do texto; substring, não paráfrase>
  desconhecidos: string[];             // <o que o texto não responde: declarar, não inferir>
  confianca: number;                   // 0..1 — <o que sustenta o número>
  prospeccao?: {                       // só o prospector preenche; conselheiro não vota nisso
    probabilidade: 1 | 2 | 3 | 4 | 5;   // <fonte: série, histórico ou campo do relato>
    exposicao: 1 | 2 | 3 | 4 | 5;       // <fonte: quantas pessoas ou áreas atingidas>
    fBarreira: number;                 // 0,8..1,2 — <barreira testada ou ausente, com fonte>
    fonte: {                           // <origem de cada número; sem fonte, o bloco não fecha>
      probabilidade: string;
      exposicao: string;
      fBarreira: string;
    };
  };
};
```

A verificação é de **substring**, não de sentido. Se o trecho não está no texto, a asserção não passa — e o caso fica bloqueado até alguém trazer a evidência. O harness rejeita, mesmo vindo do melhor modelo, um trecho como `"Contei 12 itens rompidos"` quando o relato diz 8.

Instância preenchida (sintética, só para mostrar a forma — cada `trecho` precisa existir no texto de entrada):

```ts
const extracao: Extracao = {
  disciplina: "segurança",             // uma disciplina por bloco
  severidade: 4,                       // 8 itens rompidos e nenhuma inspeção datada no relato
  evidencias: [{ trecho: "8 itens rompidos no relato" }],
  desconhecidos: ["data da última inspeção"],
  confianca: 0.7,                      // trecho literal localizado, mas um campo crítico segue desconhecido
  prospeccao: {
    probabilidade: 3, exposicao: 4, fBarreira: 1.1,
    fonte: { probabilidade: "histórico do ativo", exposicao: "áreas do relato", fBarreira: "inspeção não datada" },
  },
};
```

## 10. Anti-padrões — o que já custou tempo

1. **Agente que encerra caso.** O sistema passa a assinar o que não pode assinar.
2. **Score caixa-preta.** Ninguém refaz a conta; a prioridade vira decreto.
3. **Crítico sem poder de bloqueio.** Vira comentário decorativo no relatório.
4. **Prospector votando severidade.** Tendência tratada como voto distorce o conselho.
5. **Conselho sem abstenção.** O agente opina fora da disciplina para não ficar de fora — e o parecer perde a especialidade que o justificava.
6. **Correção do especialista descartada em silêncio.** O ciclo deixa de aprender.
7. **Peso editado sem motivo.** A fila muda e ninguém sabe por quê.
8. **Fila ajustada à mão.** A próxima publicação de pesos desfaz o ajuste sem aviso.
9. **Número sem fonte.** Medição sem origem vira fato na decisão de alguém.
10. **Prompt como única defesa.** "Não alucine" no prompt não substitui verificação de substring — a asserção inventada passa e o caso é aprovado sem prova.

## 11. Antes de declarar pronto

1. Abra o contrato de extração e confirme, em cada bloco, `evidencias`, `desconhecidos` e `confianca`, e no bloco do prospector, `probabilidade`, `exposicao`, `fBarreira` e `fonte`; campo ausente = contrato inválido.
2. Injete um trecho que não existe no texto: a saída tem de ser bloqueio, não aprovação — a checagem é substring, no harness.
3. Liste os papéis com o que cada um **não** pode: quem vota, quem prospecta, quem critica, quem decide.
4. Procure no código escrita no sistema de origem (`insert`, `update`, `delete`): qualquer uma é falha de escopo.
5. Injete um caso que o crítico rejeita: a aprovação deve travar até o parecer contrário ser registrado.
6. Refaça o score com os pesos publicados a partir de `severidade`, `prospeccao` e `confianca`; `fBarreira`, `fConfiança` e `envelhecimento` têm de cair nas faixas declaradas, e a fila priorizada tem de bater com o recálculo.
7. Force divergência de ≥ 2 pontos entre conselheiros: o caso tem de ir para decisão de pessoa, não para a fila.
8. Abra o log e confirme autor, hora, motivo e parecer contrário, sem campo editável.
9. Confirme que a origem é **somente leitura** e que nenhum dado individual sensível aparece na saída.
10. Leia os limites declarados e confirme que o que é sintético e o que o sistema **não** faz estão escritos.

> Skill irmã: `sessao-autonoma-com-guardrails` — quando o fluxo inclui agente executando sozinho; `registro-de-execucao` — quando a decisão vira ação irreversível.
