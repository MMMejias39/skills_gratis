---
name: asset-de-sistema-com-reversao
description: Ficha de troca e checklist para substituir um asset de sistema (som, tema, fonte) com backup datado, hash antes/depois, dono e permissão, override de autostart, reversão exercitada e prova de que a troca funciona sem depender de logout. Carregar ANTES de sobrescrever qualquer arquivo em diretório de sistema, ou antes de declarar instalado e ativo um asset novo.
---

# Troca de asset de sistema com backup, hash e reversão

Revisado em: 2026-11-30

Regras extraídas de sessões que trocaram um asset de som de desktop num tema de sistema: a cópia estava correta, o hash batia, e o evento continuou silencioso. A causa não era o arquivo, era o elo de disparo — e o teste usado para "provar" a instalação não passava por esse elo. Cada regra abaixo existe por causa de uma falha desse tipo, reescrita sem o caso concreto.

**Escopo negativo:** esta skill cobre a troca e a prova de um asset que já existe. Ela não decide qual asset usar, não detalha licenciamento e não substitui a receita publicada — para escrever a documentação de instalar e diagnosticar, carregue `readme-de-ferramenta`; para o registro formal de uma operação irreversível, carregue `registro-de-execucao`.

## 1. Use quando / Não use quando

- **Use quando** for sobrescrever, adicionar ou remover um arquivo em diretório de sistema: som de evento, ícone ou tema, família de fonte, splash, configuração de serviço de desktop.
- **Use quando** precisar provar que a troca pegou num ambiente que você não pode reiniciar (sessão remota, sem logout disponível, contêiner).
- **Não use quando** o asset for de aplicação com instalador ou gerenciador próprio (extensão, plugin, pacote de app): o gerenciador é o contrato, não a cópia de arquivo.
- **Não use quando** o problema for o conteúdo do asset (áudio ruim, fonte ilegível): aqui o assunto é o caminho até o consumidor, não a qualidade.

## 2. Entradas / pré-requisitos

- O **destino exato** e o **consumidor** do asset: qual evento, hook, chave de configuração ou cache referencia aquele arquivo.
- Leitura do destino e do hook (`ls -l`, `stat` e o arquivo de configuração que dispara). Sem o consumidor identificado, o hash não diz nada.
- Acesso root para escrever em diretório de sistema. **O agente não escala sozinho:** entrega os comandos e espera a execução.
- O arquivo novo já validado no formato da família do diretório: mesmo contêiner, codec e taxa para áudio; mesmo tipo para fonte.
- Se faltar o consumidor, **pare antes de copiar** — sem ele não existe prova de que a troca funciona.
- Onde o **manifesto de hash** do destino vai morar, gravado logo depois da instalação (seção 8): sem ele não há detector de reposição para arquivo adicionado nem para conffile.

## 3. Inventário antes de tocar

- **Registre o hash e o dono:modo do vigente antes de qualquer cópia:** `sha256sum <destino>` e `stat -c '%U:%G %a' <destino>`. Hash medido depois da troca não é prova do estado anterior.
- **Backup datado com hora, não com sufixo fixo:** `cp -a <destino> <destino>.backup-$(date +%F-%H%M%S)`. Duas tentativas com um único nome de backup deixam um arquivo só, e ninguém sabe a qual estado ele volta.
- **Use `cp -a`.** Cópia simples de arquivo que pertence ao root pode sair ilegível ou sem o modo original, e o defeito só aparece na hora de reverter.
- **Confira o hash do backup recém-criado contra o hash do original.** Backup truncado por falta de espaço tem nome correto e conteúdo errado.
- **Anote tudo na ficha (seção 9) no momento.** Número redescoberto depois é número perdido.

## 4. Instalar — hash, dono e formato

- **Hash depois tem que bater com o hash da origem nova**, não apenas "existir". A divergência pega origem errada — copiar do diretório de trabalho em vez do artefato final.
- **Preserve dono e modo do arquivo que estava lá**, lendo o `stat` registrado na ficha (seção 3) e reaplicando com `chown`/`chmod` depois da cópia. Arquivo copiado como usuário herda o usuário, e em serviço de sistema o dono errado pode negar leitura no contexto do evento. Nada acusa o desvio depois: o `dpkg -V` só compara md5 e não olha dono nem modo (seção 8).
- **Nunca renomeie o destino** — o nome faz parte do contrato (seção 5).
- **Mantenha o formato da família do diretório.** Diretório heterogêneo aceita a cópia e o consumidor ignora o arquivo, sem erro algum. Confirme com o inspetor do tipo: `file`, `ffprobe` para áudio, `fc-scan` para fonte.
- **Escreva a instalação como um comando reproduzível**, não como cinco passos manuais: a reaplicação depois de atualização (seção 8) depende disso.

## 5. O contrato de disparo

- **O consumidor referencia o asset por nome ou chave, não por caminho livre.** Um hook que chama o reprodutor com `--id=<nome>` procura o arquivo por esse nome dentro do tema; renomear silencia, mesmo com hash correto.
- **Não edite o arquivo de hook que pertence ao pacote.** A atualização o repõe e a correção desaparece sem relação aparente com o sintoma. A correção é override no diretório de configuração do usuário.
- **Override gerado por `sed` sem âncora troca substring e falha calado.** Se o pacote mudar o valor (aspas, `=no`, linha ausente), o resultado sai igual ao original e ninguém vê. Use `^...$` e confirme o valor lido, não a existência do arquivo.
- **Override presente com valor desabilitado é pior que override ausente:** parece resolvido. O override se confere com `grep -c '^<chave>=<valor>$'` e tem que dar exatamente `1`; isso, porém, só prova que a linha existe. O valor efetivo é o que o consumidor lê (seção 6) — linha certa no override com consumidor ignorando o override continua mudo.
- **Tema e fonte têm cache próprio.** Arquivo no lugar com cache velho não produz efeito: reindexe (`fc-cache -f`) ou reinicie o componente que lê o asset, e confirme com o consumidor (`fc-match`).

## 6. Provar sem logout — o que cada teste prova

- **Tocar o arquivo com um reprodutor prova que ele decodifica. Nada mais.** O mesmo teste toca com o hook desabilitado — foi assim que uma instalação silenciosa passou por "testada".
- **Percorra a cadeia e verifique cada elo com observável:** (a) arquivo no caminho e nome exatos, hash igual; (b) leitura permitida ao usuário do evento, não só ao root; (c) hook habilitado com o valor efetivo lido no consumidor, não a linha do override; (d) comando do hook apontando o nome certo; (e) cache ou serviço do asset reconstruído.
- **Execute o comando do hook com o mesmo usuário e ambiente do evento** e observe o efeito. Rodar como root num shell de login diferente troca o ambiente e o teste deixa de valer.
- **Onde não der para observar o evento real, registre "não testado no evento" na ficha.** Teste indireto convertido em prova é a origem do retrabalho seguinte.
- **Leitura de configuração não prova escrita.** Em ambiente sem barramento de configuração gravável, a leitura responde o default e nenhuma mudança aconteceu — foi o que fez um ajuste "bem-sucedido" não mudar nada.

## 7. Reversão que funciona quando precisa

- **Descreva o que o backup devolve antes de precisar dele.** Ele pode ser idêntico a outro asset do próprio tema, não a um original distinto; compare o hash do backup com os vizinhos para saber o que volta.
- **Reverter é `cp` de volta, não `mv`.** `mv` restaura o destino e destrói o backup; a tentativa seguinte não tem de onde voltar.
- **Confirme a reversão pelo hash registrado na seção 3 e pelo dono:modo**, não pela aparência do arquivo.
- **Reverta também o elo de configuração** (override do hook, chave de tema). Só o arquivo de volta deixa o estado meio-trocado e o diagnóstico seguinte persegue a causa errada.
- **Exercite a reversão uma vez, em cópia de teste, antes de depender dela.** Reversão nunca rodada é hipótese.

## 8. Sobrevivência a atualização

- **Identifique o pacote dono do destino:** `dpkg -S <caminho>` (ou o equivalente do seu gerenciador). Se não houver dono, o destino foi **adicionado**: não existe original do pacote para repor, e nenhuma ferramenta do gerenciador o detecta.
- **O detector padrão é o seu manifesto, não o banco do gerenciador:** depois de instalar, grave `sha256sum <destino> > <manifesto>`; `sha256sum -c <manifesto>` sai `OK` enquanto a troca está aplicada e acusa `FAILED` quando a atualização (ou qualquer outra coisa) repôs o original — esse é o gatilho de reaplicação. É o único detector que vale para arquivo adicionado, sem pacote dono.
- **`dpkg -V <pacote>` só cobre arquivo comum, listado no `.md5sums`, e só compara md5 — não vê dono nem modo.** Conffile, como `/etc/xdg/autostart/*.desktop`, fica fora dessa base: a troca aplicada **não** aparece na saída e o detector nunca dispara. Use `dpkg -V` como conferência extra, nunca como detector único.
- **Para conffile, a referência do pacote está em `${Conffiles}`:** `dpkg-query -W -f='${Conffiles}' <pacote>` devolve o md5 original; md5 igual ao do arquivo = o pacote repôs, diferente = a troca (ou outra edição) está aplicada.
- **Com o `.deb` em mãos, compare com o conteúdo publicado:** `dpkg-deb --fsys-tarfile <pacote>.deb` mostra o original mesmo quando o manifesto se perdeu.
- **Deixe a reaplicação num comando único**, com hash esperado e conferência do resultado. Receita manual de vários passos não é reaplicada; vira folclore.
- **Registre a licença em arquivo de texto versionado, não no asset.** Metadados do arquivo frequentemente não carregam autor nem licença; com asset de terceiro, a conformidade passa a depender de memória.

## 9. Template — ficha de troca de asset

```markdown
## Troca de asset — <nome do asset> · <AAAA-MM-DD HH:MM>
- Destino: <caminho no sistema>
- Consumidor: <evento/hook/chave que referencia o asset>
- Pacote dono: <pacote> (`dpkg -S <destino>`)
- Estado anterior: sha256 <...> · dono:modo <usuario:grupo 0644>
- Backup: <destino>.backup-<AAAA-MM-DD-HHMMSS> · sha256 <...> conferido: <sim|nao>
- Origem nova: <caminho> · sha256 <...> · formato: <codec/taxa/canais | tipo de fonte>
- Estado depois: sha256 <...> igual à origem: <sim|nao> · dono:modo <...> igual ao anterior: <sim|nao>
- Contrato: nome exigido <...> · hook: <arquivo> · override confere: <sim|nao> · valor efetivo lido no consumidor: <...>
- Cache/reindex: <comando | nao se aplica> · executado: <sim|nao>
- Provas: hash <ok> · leitura pelo usuário do evento <ok> · hook efetivo <ok> · evento real <nao observado>
- Reversão: <comando cp> · sha256 esperado <...> · exercitada em <AAAA-MM-DD>
- Detector de reposição: conffile <sim|nao> · manifesto <caminho> · `sha256sum -c` <OK|FAILED> · md5 de `${Conffiles}` confere: <sim|nao|n/a>
- Reaplicação após atualização: <comando único> · reaproveita o <detector>
- Não testado: <lista explícita>
```

## 10. Anti-padrões — o que já custou tempo

1. **Provar a troca tocando o arquivo no reprodutor.** Prova decodificação, não disparo: a instalação foi declarada pronta e o evento continuou mudo.
2. **Backup com sufixo fixo, sobrescrito na segunda tentativa.** Sobrou um arquivo só, sem saber a qual estado ele volta — a reversão virou adivinhação.
3. **Editar o hook que pertence ao pacote.** A atualização seguinte apagou a correção, o sintoma voltou e a causa aparente passou a ser outra.
4. **Override gerado por `sed` sem âncora.** O arquivo existe e o valor não mudou; falha calada até alguém medir o valor efetivo.
5. **Renomear o destino "para ficar organizado".** Hash correto, evento silencioso: o nome era o contrato.
6. **Copiar asset de formato fora da família do diretório.** A cópia passa, a leitura não: nenhum erro, nenhum efeito.
7. **Declarar instalado sem o hash anterior registrado.** Sem estado anterior não há como provar a troca nem reverter de forma verificável.
8. **Tratar leitura de configuração como prova de escrita.** O ambiente respondeu o default e nada mudou; o status "configurado" era falso.
9. **Usar `dpkg -V` como detector universal da troca.** Conffile não entra no `.md5sums`: a troca aplicada não lista, o gatilho de reaplicação nunca dispara e dono/modo desviados seguem sem aviso.

## 11. Antes de declarar pronto

1. `sha256sum <destino>` retorna o hash da origem nova, e esse hash está na ficha.
2. `stat -c '%U:%G %a' <destino>` igual ao dono:modo registrado na ficha antes da troca — não ao de um vizinho.
3. `file <destino>` (ou `ffprobe` / `fc-scan`) confirma o formato esperado para a família do diretório.
4. `grep -c '^<chave>=<valor>$' <arquivo de override>` retorna `1`, e o valor efetivo foi observado no consumidor.
5. `sha256sum -c <manifesto>` sai `OK` para o destino; se ele for arquivo comum do pacote, `dpkg -V <pacote>` também o lista. Conffile não aparece em `dpkg -V` — isso não é falha.
6. `sha256sum <backup>` igual ao hash anterior registrado na ficha.
7. Reversão executada uma vez em cópia de teste: hash e dono:modo voltam aos valores da ficha.
8. Ficha preenchida, com a linha "Não testado" explícita — o que não foi observado está escrito, não subentendido.

## 12. Exemplo aplicado — a ficha preenchida

```
## Troca de asset — aviso sonoro de login do tema `tema-exemplo` · 2026-11-30 14:05
- Destino: /usr/share/sounds/tema-exemplo/aviso.oga
- Consumidor: evento de login que chama o reprodutor com `--id=aviso`
- Pacote dono: `tema-exemplo` (`dpkg -S /usr/share/sounds/tema-exemplo/aviso.oga`)
- Estado anterior: sha256 4f1c9a… · dono:modo root:root 0644
- Backup: aviso.oga.backup-2026-11-30-140512 · sha256 4f1c9a… conferido: sim
- Origem nova: ~/aviso-novo.oga · sha256 9a02be… · formato: ogg/vorbis, 44,1 kHz, estéreo
- Estado depois: sha256 9a02be… igual à origem: sim · dono:modo root:root 0644, igual ao anterior: sim
- Contrato: nome exigido `aviso.oga` · hook: `/etc/xdg/autostart/tema-exemplo.desktop` · override confere: sim · valor efetivo lido no consumidor: `--id=aviso`
- Cache/reindex: não se aplica (som lido direto do caminho) · executado: n/a
- Provas: hash ok · leitura pelo usuário do evento ok · hook efetivo ok · evento real não observado
- Reversão: `cp -a aviso.oga.backup-2026-11-30-140512 /usr/share/sounds/tema-exemplo/aviso.oga` · sha256 esperado 4f1c9a… · exercitada em 2026-11-30
- Detector de reposição: conffile não · manifesto `~/ficha/aviso.sha256` · `sha256sum -c` OK · md5 de `${Conffiles}` confere: n/a
- Reaplicação após atualização: `instala-aviso.sh` · reaproveita o manifesto
- Não testado: evento real de login (sessão remota, sem logout)
```

Se o destino fosse o próprio `/etc/xdg/autostart/*.desktop` (conffile), o `dpkg -V` não listaria esse caminho nem com a troca aplicada; a prova viria do manifesto e do md5 de `${Conffiles}`. Para arquivo adicionado, sem pacote dono, só o manifesto detecta a reposição.

> **Fronteira de permissão:** escrita em diretório de sistema exige root. O agente entrega o comando e a conferência; não eleva privilégio nem executa por conta própria.
