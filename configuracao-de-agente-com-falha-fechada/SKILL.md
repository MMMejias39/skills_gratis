---
name: configuracao-de-agente-com-falha-fechada
description: Método de configuração fail-closed para framework de agente — validação no import, schema com campos obrigatórios, sandbox e allowlist de tools, segredos fora do versionamento e erro explícito no lugar de degradação silenciosa. Carregar ANTES de rodar um entry point de agente numa máquina ou ambiente novo, ou antes de publicar o config de exemplo que outras pessoas vão copiar.
---

# Configuração de agente com falha fechada

Revisado em: 2026-11-30

Estas regras vêm da leitura de um framework de agente em Python cujo guia de instalação mandava copiar um config de exemplo que **não** tinha uma seção exigida pelo schema: o processo morria no import, antes de qualquer chamada ao modelo, com um `ValidationError` cuja causa estava a três passos de distância. No mesmo framework, a conexão de tools remotas falhava, era logada e engolida — o agente seguia sem elas e ninguém percebia até ler o resultado. **O tema comum é sempre o mesmo: um default que decide pelo operador.** Esta skill inverte a decisão: o que não foi explicitamente permitido não roda, e o que falta derruba o processo com o nome do que falta.

**Escopo negativo:** esta skill cobre a superfície de configuração (schema, defaults, sandbox, allowlist, segredos, modo de falha). Não cobre prompt, arquitetura de tools, qualidade de resposta nem orçamento de tempo — para o enquadramento da sessão, carregue `sessao-autonoma-com-guardrails` junto; para o texto que o agente recebe, `briefing-de-agente`.

## 1. Use quando / Não use quando

- **Use quando** for colocar um framework de agente para rodar pela primeira vez numa máquina, container ou CI novo.
- **Use quando** for publicar ou alterar o config de exemplo que serve de ponto de partida para outras pessoas.
- **Use quando** o agente "responde menos do que deveria" e você suspeita que alguma tool não carregou.
- **Não use quando** o problema for de comportamento do modelo (prompt, temperatura, escolha de tool) — é `briefing-de-agente`.
- **Não use quando** a tarefa for configurar um serviço comum sem tools de execução; o custo do fail-closed não se paga.

## 2. Entradas / pré-requisitos

- O entry point real (`main`, CLI, servidor) e o módulo que carrega o config — o alvo da validação é o **import desse módulo**, não o comando final.
- O schema ou o validador que o framework já usa, e a lista de campos que ele considera obrigatórios.
- Um segundo ambiente limpo (container ou venv recém-criada) para provar que a instalação documentada funciona sem estado herdado.
- A allowlist de tools decidida antes do boot. Se ela não existe, escreva-a primeiro: sem allowlist não há como distinguir tool ausente de tool proibida.

## 3. Falhe no import, não na primeira chamada

- **Valide o config ao carregar o módulo.** Erro de config que só aparece na primeira chamada de modelo queima a rodada inteira e o erro chega longe da causa. Validar no import custa segundos e localiza o problema.
- **Um example canônico, testado, e nenhum outro.** O incidente de origem foi exatamente isso: o example citado no guia não tinha a seção obrigatória, enquanto um segundo example (o único completo) existia no repositório. Dois examples = duas verdades, e a errada é a que a documentação aponta.
- **Campo obrigatório não tem default; campo opcional tem default explícito e documentado.** Obrigatório que ganha default silencioso é a porta de entrada da degradação.
- **Placeholder não é valor.** `"YOUR_API_KEY"` passa na validação de tipo e falha na primeira requisição. Recuse string vazia e padrões de placeholder (`YOUR_`, `changeme`, `TODO`) no carregamento.
- **Mensagem de erro nomeia arquivo, campo e o que fazer.** `KeyError: '<secao>'` não é diagnóstico; "config `<arquivo>`: seção `[<secao>]` ausente — copie `<example>`" é.

## 4. Sandbox: default desligado é default perigoso

- **Descubra qual é o default real e trate-o como decisão sua.** Em frameworks de agente o sandbox costuma vir desligado (`use_sandbox=false`), o que significa execução de shell e código com o usuário do processo, no host. Se a intenção é isolar, o default do seu config é ligado — não uma opção a lembrar.
- **Isolamento tem pré-requisito próprio.** Daemon de container ou provedor remoto com chave são requisitos separados, não consequência de ligar a flag. Detecte a ausência e **aborte**; nunca caia para "roda no host porque não tem container".
- **Dois caminhos de isolamento são dois envelopes de config.** Local e remoto têm requisitos, custo e limites diferentes. Não deixe um herdar defaults do outro; separe as seções e valide cada uma só quando ativa.
- **Teste o caminho sem sandbox como teste negativo:** com o isolamento exigido e indisponível, o processo tem que sair diferente de zero.

## 5. Allowlist de tools e dependências declaradas

- **Registre tools por lista explícita, não por descoberta de diretório.** O que não está na lista não roda; o que está precisa de dependência declarada. Descoberta automática transforma qualquer arquivo novo em superfície de execução.
- **Import de topo vence flag de feature.** Uma tool importada no topo do módulo carrega sua dependência mesmo com a flag desligada — desligar a flag não remove a dependência, só esconde o efeito. Dependência opcional se importa dentro do branch que a usa, com erro nomeando o extra.
- **O manifest de dependências é a única fonte.** Pin citado só no README, ou `pip install` avulso, não existe no rebuild limpo: a falha aparece na máquina de outra pessoa, em geral como `ModuleNotFoundError` no meio do traceback.
- **Tool remota que não conecta aborta o boot.** Falha de conexão logada e engolida faz o agente seguir com menos capacidade e o resultado sair como se a tool tivesse sido usada. Conte as tools efetivamente carregadas e compare com a allowlist: qualquer diferença é falha, não aviso.

## 6. Segredos: um lugar, ignorado de verdade, copiado sem sobrescrever

- **Um arquivo único de segredo, coberto por regra de ignore na própria pasta.** A regra é `*.toml`, que casa só ali, mais `!example.toml` para o example continuar versionado; `config/*.toml` escrito dentro de `config/` não casa arquivo nenhum. Ignore **não vale para arquivo já rastreado**: só `git rm --cached` tira do versionamento. Prove com `git check-ignore -v <config>` (regra que casa) e `git ls-files <config>` vazio.
- **Copie o example com `cp -n`.** Sobrescrever config existente apaga chave e ajuste local sem volta, e o próximo run falha por um motivo que já estava resolvido.
- **Permissão `600` e nada de eco em log.** Nem o carregador, nem o dump de config na inicialização, nem a mensagem de erro podem imprimir o valor.
- **Example nunca contém segredo real** — só placeholder que o validador recusa. Nada de commit de config sem pedido explícito.

## 7. Degradação silenciosa: onde o framework mente para você

- **Limite que encerra "com sucesso" é falha disfarçada.** Parada por número máximo de passos devolve uma mensagem de encerramento no output e exit code 0. Quem consome trata como conclusão. Exija código de saída diferente de zero ou um campo explícito de status incompleto.
- **Default do código e default do example divergem com o tempo.** Um campo numérico sensível (teto de tokens, timeout, passos) com valor diferente no código e no example faz o comportamento mudar conforme a chave é omitida — sem erro e sem aviso. Sincronize e teste a divergência.
- **Falha de subsistema opcional precisa ser contada.** Se relatório, gráfico, navegador ou MCP falham ao inicializar, registre isso num resumo de boot e recuse o run que depende deles.
- **"Não verificado" é um estado declarado.** Toda linha de configuração não exercitada nesta máquina entra no registro de operação como não verificada — não como funcionando.

## 8. Template — ficha de configuração fechada

```markdown
## Config fechado — <entry point> — <AAAA-MM-DD>
- Arquivo canônico: <caminho relativo> · permissão <600> · ignore: <regra que casa> · exceção: <example versionado>
- Example canônico: <um só, exercitado por CI> — nenhum outro copy-paste na documentação
- Validação: <lib/validador> no import de <módulo> · obrigatórios: <lista de campos/seções>
- Placeholders recusados: <vazio, YOUR_, changeme, TODO>
- Runtime: <versão> declarada em <manifest> · global = <versão> (não usar)
- Sandbox: <ligado por default | desligado + motivo> · requisito: <daemon | chave remota>
- Allowlist de tools: <N> → <lista>
- Tools carregadas no boot: <N> · diferença: <nenhuma | abortar>
- Dependências extra: <nenhuma | declaradas em <manifest> | falham nomeando o extra>
- Segredos: <arquivo único> · fora do versionamento · sem eco em log
- Falha explícita: limite → <exit ≠ 0 | status=incomplete> · tool ausente → <aborta>
- Divergência conhecida código × example: <nenhuma | campo: código=<> example=<>>
```

## 9. Exemplo aplicado

```markdown
## Config fechado — CLI de agente (execução local) — 2026-11-30
- Arquivo canônico: config/agent.toml · permissão 600 · ignore: config/.gitignore:1 → `*.toml` · exceção na linha 2: `!example.toml` mantém o example versionado
- Example canônico: config/example.toml — único apontado pelo guia de instalação
- Validação: pydantic v2 no import de app.config · obrigatórios: [llm], [sandbox], [tools]
- Placeholders recusados: vazio, YOUR_, changeme
- Runtime: 3.12 declarada em pyproject · global = 3.14 (não usar)
- Sandbox: ligado por default · requisito: daemon de container; ausência → aborta
- Allowlist de tools: 4 → shell, arquivo, busca, http
- Tools carregadas no boot: 4 · diferença: abortar
- Dependências extra: nenhuma fora do manifest; extra de sandbox falha nomeando o grupo
- Segredos: config/agent.toml · fora do versionamento · sem eco no log de boot
- Falha explícita: limite de passos → exit 2 com status=incomplete · tool ausente → aborta
- Divergência conhecida código × example: nenhuma (max_tokens 8192 nos dois)
```

## 10. Anti-padrões — o que já custou tempo

1. **Copiar o example que o guia indica sem confrontar com o schema.** Seção obrigatória ausente mata o import; o erro aparece longe da linha que o causou e o diagnóstico vira caça ao tesouro no código do framework.
2. **Deixar o sandbox no default do framework.** A tool de shell executa no host com o seu usuário; o primeiro run destrutivo é o teste de isolamento.
3. **Confiar em `git status` limpo como prova de que o segredo não vaza.** Ignore não se aplica a arquivo já rastreado: ele continua no índice e sobe no commit mesmo coberto pela regra. Só `git rm --cached` o retira — e o histórico anterior permanece.
4. **Tratar "tool não carregou" como aviso de log.** O agente segue, responde menos, e o resultado sai como se tivesse usado a tool — decisão tomada sobre capacidade que não existia.
5. **Instalar dependência extra por comando do README e não declarar no manifest.** O rebuild limpo quebra; a falha chega na mão de outra pessoa e vira `ModuleNotFoundError` sem dono.
6. **Aceitar limite de passos ou de tokens como conclusão.** Saída truncada e saída completa são indistinguíveis a olho; a conclusão é publicada sobre dado incompleto.
7. **Manter dois examples "por segurança".** Um deles fica sem a seção nova e se torna exatamente a armadilha do item 1.

## 11. Antes de declarar pronto

1. `python -c 'import <módulo_config>'` com o config ausente sai ≠ 0 e a mensagem nomeia o arquivo e o campo; com o config válido, sai 0.
2. `grep -rnE 'YOUR_|changeme|TODO' <pasta_de_config>` sai vazio.
3. `git check-ignore -v <config>` mostra a regra que casa e `git check-ignore -q <example>` sai 1; `git ls-files <config>` sai vazio.
4. `stat -c '%a' <config>` imprime `600`.
5. Boot com a allowlist completa: o número de tools carregadas é igual ao da allowlist; remova uma entrada e confirme que o boot falha.
6. Boot exigindo isolamento sem o daemon/chave: sai ≠ 0, sem fallback para host.
7. Run que atinge o limite: exit code ≠ 0 ou `status: incomplete` no output.
8. `diff` entre os defaults numéricos do código e os do example: vazio, ou divergência registrada na ficha.
9. Em ambiente limpo: a instalação documentada roda o entry point sem passo não documentado.

> Skill irmã: `sessao-autonoma-com-guardrails` (enquadramento da sessão e permissões). Para o texto que o agente recebe, `briefing-de-agente`. Nada de commit ou push sem pedido explícito.
