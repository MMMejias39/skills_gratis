---
name: preservacao-3-2-1
description: Registro de espelhos (tabela obra → três cópias → mídia → jurisdição → data de verificação → estado) com checklist de verificação semestral — preservação 3-2-1 de acervo digital próprio. Carregar ANTES de publicar uma obra no acervo, ou antes de declarar que uma obra está preservada.
---

# Preservação 3-2-1 verificável

Revisado em: 2026-11-29

Extraído de um protocolo de preservação de biblioteca digital comunitária, escrito depois de a lição de 2024–2026 mostrar que até bibliotecas grandes perdem litígio e que os espelhos declarados não eram três. Esta skill entrega o registro de espelhos e o checklist de verificação; o motivo histórico de cada regra fica no protocolo, aqui vai só a regra acionável. Escopo negativo: não cobre fonte nem licença — carregue antes `triagem-de-licenca-para-acervo` e `catalogacao-descentralizada`; o hash do manifesto é conferido aqui, mas a ficha que diz de quem é a obra vem daquelas duas.

## 1. Use quando / Não use quando

- **Use quando** for publicar uma obra, receber um lote novo ou responder "isto está preservado?".
- **Use quando** o acervo depender de um único serviço (conta, hospedagem, repositório) e for preciso medir o risco antes de perder.
- **Não use quando** o material for de terceiros com licença incerta: a decisão é de catalogação (fonte, licença, data), e a guarda só entra depois dela.
- **Não use quando** o objetivo for recuperar arquivo apagado por engano — isso é backup, não preservação (ver anti-padrão 2).

## 2. Entradas / pré-requisitos

- O manifesto de hashes do acervo (`manifesto.sha256`), uma linha por arquivo.
- A lista de obras essenciais: só obra listada nela recebe as três cópias.
- Acesso de escrita a dois destinos remotos independentes — dois provedores, não duas pastas do mesmo provedor.
- Se faltar o manifesto, gere-o antes da primeira cópia: propagar sem hash é propagar sem saber o que se propagou.

## 3. Regra 3-2-1: três cópias, dois tipos de mídia, uma fora de casa

- **Toda obra essencial tem três cópias, em dois tipos de mídia, com uma fora de casa; cópia única nunca.** — o protocolo nasceu quando um litígio contra uma biblioteca digital grande mostrou que a plataforma guardiã pode desaparecer por decisão judicial, sem que o acervo tenha voz.
- **Cópia no mesmo disco não conta como segundo tipo de mídia.** — no levantamento real, "três cópias" eram disco local, repositório remoto e um bundle num diretório pessoal; duas das três caíam junto com o disco, e o registro as apresentava como suficientes.
- **Registre a mídia, não o apelido do espelho.** — "nuvem", "repositório", "bundle" não dizem se a cópia sobrevive à queda do disco, da conta ou do provedor; a coluna de mídia é o que permite contar.
- **Conte cópias por obra, não por repositório.** — um repositório com dez pastas é uma cópia; a contagem é sempre obra → cópia.
- **Toda cópia entra no registro com hash conferido e data.** — cópia que ninguém verificou não se distingue, no papel, de cópia que não existe.
- **Todo espelho novo entra como versão nova do registro, citando a versão anterior.** — o encadeamento de versões é o que permite auditar quando e por que uma cópia deixou de existir.

## 4. Formatos abertos como condição de permanência

- **Documento paginado sai em PDF/A, livro em EPUB, página web em WARC, catálogo em Markdown/JSON puro, coleção offline em `.zim`.** — cada um é legível por mais de um aplicativo, então a permanência não fica presa a quem converteu o arquivo.
- **Formato proprietário só entra com conversor documentado e já executado uma vez.** — "depois a gente converte" não é cópia: sem conversor, a permanência depende de um aplicativo que pode sumir do mercado.
- **O núcleo do acervo é texto puro UTF-8, sem compressão.** — texto sobrevive a arquivo danificado, a terminal sem fonte e a impressão em papel; compressão impede ler o que restou depois do dano.
- **Metadados no topo do arquivo: versão, data, hash, fonte e licença.** — ao ser recopiada, a obra perde tudo o que não estiver dentro do arquivo.

## 5. Espelho em jurisdição diferente da principal

- **Pelo menos um espelho fica em jurisdição diferente da principal, e a jurisdição aparece na linha do registro.** — espelho público único sob jurisdição estrangeira é o desenho que a lição de 2024–2026 mostrou frágil: remoção e bloqueio decididos fora do alcance do acervo.
- **Nenhum espelho é dono: o serviço que hoje recebe o push automático é um espelho entre vários.** — com o push apontando para um só, um bloqueio deixa o acervo com o que estiver em disco; migre o push assim que existir o segundo destino.
- **IPFS, `.zim` offline e papel contam como "sem jurisdição" — mas só com algo que os sustente.** — CID sem nó fixando o conteúdo e `.zim` sem aparelho que o abra não são cópia; o registro precisa dizer o que sustenta cada uma.
- **Papel é a cópia de última instância.** — não depende de energia, rede nem formato, e por isso não pode ser trocada por mais uma nuvem.
- **Serviço público de arquivo é espelho, não cofre.** — manter a única cópia fora de casa terceiriza a decisão sobre o acervo para quem não responde a você.

## 6. Verificação semestral: link vivo, conteúdo íntegro, 403 não é morto

- **Verifique a cada seis meses e registre a data da última verificação na própria entrada.** — "está no ar" sem data é afirmação sem prazo, e entrada sem data não entra no ciclo seguinte porque ninguém sabe o que já foi conferido.
- **Verifique o conteúdo, não o link.** — HTTP 200 numa página que mudou ou foi substituída passa no teste com a obra já perdida; o teste é baixar a cópia e comparar o hash com o manifesto.
- **HTTP 403 é bloqueio a bot, não link morto: confirme por via alternativa antes de registrar.** — no ciclo de 2026-10-02, 4 de 38 URLs responderam 403 por bloqueio a bots e foram confirmadas por via alternativa; tratá-las como mortas teria retirado do acervo obra viva.
- **Morto é ausência de conteúdo por qualquer via, e o registro diz qual via foi tentada e em que data.** — link morto sem data e sem método é indistinguível de "não verifiquei".
- **Licença e disponibilidade são conferidas no mesmo ciclo.** — licença que muda no meio do semestre transforma cópia legítima em redistribuição indevida; licença incerta passa a ser tratada como proibida até confirmação.

## 7. Cópia adormecida não é redistribuição

- **Enquanto o original estiver saudável, o alvo servido é o original; a cópia guardada fica adormecida.** — preservação é failsafe para o futuro, não concorrência com a fonte nem canal paralelo de distribuição.
- **A cópia só vai ao público se o original for danificado, sair do ar ou for censurado — com motivo, data e evidência registrados.** — exceção sem registro vira regra, e a regra passa a ser publicar a cópia.
- **Toda cópia adormecida carrega autor ou instituição, URL original e data de verificação, mesmo quando a licença não exige atribuição.** — link solto não é citação; a fonte continua identificada quando a cópia é servida.
- **Licença restritiva não vira livre por estar guardada em disco local.** — o que é aberto é a guarda; a redistribuição segue o que a licença permite.
- **Guarda não suspende proibição: obra com reprodução reservada fica fora, dano ao original ou não.** — guardar cópia de item proibido repete o erro da triagem de licença com um agravante: agora foi uma decisão consciente do acervo, registrada em disco.

## 8. Template — registro de espelhos

```markdown
# Registro de espelhos — <acervo>
Estado na verificação: <AAAA-MM-DD> · manifesto: <hash do manifesto conferido>
Jurisdição principal: <região do guardião>
Regra: ≥3 cópias por obra · ≥2 tipos de mídia · ≥1 jurisdição diferente da principal · nenhuma cópia única.

| obra | cópia | mídia | jurisdição | formato | data de verificação | estado |
|---|---|---|---|---|---|---|
| <obra> | 1 | <disco local \| repositório remoto \| tar.gz \| .zim \| papel> | <principal \| outra \| sem jurisdição> | <PDF/A \| EPUB \| WARC \| Markdown/JSON \| .zim \| texto puro> | <AAAA-MM-DD> | <viva \| 403 confirmado por via alternativa \| morta \| prevista — falta <o quê>> |
| <obra> | 2 | <mídia> | <jurisdição> | <formato> | <AAAA-MM-DD> | <estado> |
| <obra> | 3 | <mídia> | <jurisdição> | <formato> | <AAAA-MM-DD> | <estado> |

## Falhas abertas
- <obra> — falta <cópia em mídia X / jurisdição Y / conversão para formato aberto> — próximo comando: `<comando>`.

## Cópia adormecida (guardada, não servida)
| obra | autor/instituição | licença | URL original | data de verificação | motivo da guarda |
|---|---|---|---|---|---|
| <obra> | <autor> | <CC0 \| CC BY-NC \| domínio público \| incerta> | <url> | <AAAA-MM-DD> | <original danificado / fora do ar / censurado> |
```

## 9. Anti-padrões — o que já custou tempo

1. **"Tenho no GitHub, logo está preservado."** — repositório é uma conta sob jurisdição alheia, sujeita a remoção e bloqueio; com o push automático apontando só para ele, o acervo fica com uma cópia e acredita ter três.
2. **Chamar backup de espelho — e espelho de backup.** — backup no mesmo disco restaura o que você apagou, não o que a plataforma apagou; registrado como terceira cópia, ele esconde que só existem duas.
3. **Verificar o link e não o conteúdo.** — HTTP 200 com página trocada passa no teste com a obra já perdida; só o hash contra o manifesto prova que a cópia é da obra.
4. **Registrar 403 como link morto, ou morto como 403 sem confirmar.** — no ciclo de 2026-10-02 foram 4 de 38 URLs com 403 por bloqueio a bot, confirmadas por via alternativa; tratar como morto retira obra viva do acervo, e tratar como vivo sem confirmar mantém obra perdida no registro.
5. **Servir a cópia adormecida porque é mais prático que o link original.** — vira redistribuição sem autorização e retira da fonte a visita e a atribuição que a mantêm viva; a guarda existe para quando o original falhar.
6. **Aceitar formato proprietário com "depois converte".** — a conversão nunca executada deixa a obra presa a um aplicativo que pode desaparecer, e o registro mostra uma cópia que nenhum leitor livre abre.
7. **Espelho novo que não entra no registro como versão nova.** — sem encadeamento de versões, some a prova de quando a cópia existiu e a contagem de mídias deixa de ser auditável.

## 10. Antes de declarar pronto

1. Nenhuma obra abaixo de três cópias: `awk -F'|' '/^\|/ && NF>7 {gsub(/ /,"",$2); if ($2!="obra" && $2!~/^-+$/) c[$2]++} END {for (o in c) if (c[o]<3) print "ABAIXO DE 3:", o, c[o]}' registro-espelhos.md` — saída vazia.
2. Nenhuma obra com um único tipo de mídia: `awk -F'|' '/^\|/ && NF>7 {gsub(/ /,"",$2); gsub(/ /,"",$4); m[$2"|"$4]=1; o[$2]=1} END {for (k in o) {n=0; for (x in m) if (index(x,k"|")==1) n++; if (n<2) print "MÍDIA ÚNICA:", k}}' registro-espelhos.md` — saída vazia.
3. Ao menos duas jurisdições distintas: `awk -F'|' '/^\|/ && NF>7 {gsub(/ /,"",$5); print $5}' registro-espelhos.md | sort -u | wc -l` — resultado ≥ 2.
4. Todo hash confere: `sha256sum -c manifesto.sha256 | grep -v ': OK$'` — saída vazia.
5. Cópia remota baixada bate com o manifesto: `curl -sSL <url-da-copia> -o /tmp/copia && sha256sum /tmp/copia` — hash igual ao da linha correspondente do manifesto.
6. Nenhum 403 registrado sem via alternativa: `grep '403' registro-espelhos.md | grep -vc 'via alternativa'` — resultado 0.
7. Nenhum formato proprietário sem conversor: `grep -nEi '\.(docx?|rar|psd|indd)\b' registro-espelhos.md` — saída vazia, ou cada linha apontando o conversor já executado.
8. Nenhuma verificação vencida: a menor data da coluna de verificação (`awk -F'|' '/^\|/ && NF>7 {print $7}' registro-espelhos.md | grep -E '^ *[0-9]{4}-[0-9]{2}-[0-9]{2} *$' | sort | head -1`) não pode ser anterior a `date -u -d '-6 months' +%F`.
9. Rodapé de estado presente: `head -3 registro-espelhos.md` mostra a data da última verificação e o hash do manifesto conferido.

## 11. Exemplo aplicado

```markdown
# Registro de espelhos — acervo comunitário
Estado na verificação: 2026-10-03 · manifesto: sha256 conferido em todas as cópias listadas
Jurisdição principal: principal
Regra: ≥3 cópias por obra · ≥2 tipos de mídia · ≥1 jurisdição diferente da principal · nenhuma cópia única.

| obra | cópia | mídia | jurisdição | formato | data de verificação | estado |
|---|---|---|---|---|---|---|
| acervo essencial (catálogo + obras) | 1 | disco local | principal | Markdown/JSON puro | 2026-10-03 | viva |
| acervo essencial (catálogo + obras) | 2 | repositório remoto público | EUA — risco jurídico | Markdown/JSON puro | 2026-10-03 | viva — espelho entre vários, não o único |
| acervo essencial (catálogo + obras) | 3 | bundle tar.gz em diretório pessoal | principal — mesmo disco | tar.gz | 2026-10-03 | insuficiente: não é segunda mídia |
| coleção offline | 1 | `.zim` em tablet comunitário | sem jurisdição (offline) | .zim | 2026-10-02 | viva |
| coleção offline | 2 | CID fixado em nó IPFS + gateway público | sem jurisdição | Markdown/JSON puro | 2026-10-02 | viva — CID registrado no carimbo |
| coleção offline | 3 | papel impresso e assinado | física | texto puro | 2026-10-02 | prevista — falta a impressão anual |

## Falhas abertas
- acervo essencial — 2 das 3 cópias no mesmo disco; falta espelho em jurisdição diferente (espelho na Alemanha ou na UE) — próximo comando: `git remote add <espelho> <endereço> && git push <espelho> main`.
- coleção offline — a terceira cópia existe só no papel previsto; enquanto a impressão anual não acontece, a obra tem duas cópias.

## Cópia adormecida (guardada, não servida)
| obra | autor/instituição | licença | URL original | data de verificação | motivo da guarda |
|---|---|---|---|---|---|
| obra consultada em acervo externo | <autor> | CC BY-NC | <url> | 2026-10-02 | original saudável — cópia não servida |
```

Conferência semestral de 2026-10-02: 38 de 38 URLs vivas, 0 mortas e 4 com HTTP 403 por bloqueio a bot, confirmadas por via alternativa.
