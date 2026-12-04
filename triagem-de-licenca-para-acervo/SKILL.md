---
name: triagem-de-licenca-para-acervo
description: Ficha de triagem de licença (obra, detentor, licença declarada, evidência, faixa, permitido, data de verificação) e checklist de integração de item de terceiro — prospecção e catalogação de acervo alheio. Carregar ANTES de integrar qualquer item de terceiro ao acervo, ou antes de publicar uma cópia guardada no lugar do link original.
---

# Triagem de licença antes de integrar acervo de terceiros

Revisado em: 2026-11-29

Destilado das regras de prospecção de uma biblioteca digital de preservação, escritas depois de o catálogo tratar leitura gratuita como permissão de reuso e de listar acervo de termos não verificados com aparência de liberado. Origem em `_fontes/triagem-de-licenca-para-acervo/PROVENIENCIA.md`. Esta skill decide uma coisa só: **este item pode entrar no acervo, e em que faixa?** Curadoria temática, verificação de veracidade e replicação ficam fora. Ordem de carga: esta primeiro; `auditoria-de-ia-candidata` (veracidade) e `catalogacao-descentralizada` (descrição) vêm depois — esta decide se o item *pode* entrar, as outras se ele *deve* e *como* é descrito.

## 1. Use quando / Não use quando

- **Use quando** você encontrou item de terceiro (documento, imagem, conjunto de dados, coleção digitalizada) e cogita copiá-lo, citá-lo ou apontá-lo no acervo.
- **Use quando** é preciso decidir se uma cópia já guardada pode ser servida ao público.
- **Não use quando** o item é de autoria própria do acervo — aí não há licença a triar, só veracidade a checar.
- **Não use quando** a pergunta é se o conteúdo é verdadeiro, e não se ele pode ser usado — carregue `auditoria-de-ia-candidata` e volte a esta para a parte de uso.

## 2. Entradas / pré-requisitos

- O item, ou ao menos título e a página onde ele é publicado.
- A página de termos/licença do detentor, aberta hoje. Sem ela, a triagem começa em "incerta", nunca em "provável".
- Para cópia já guardada: o hash do arquivo e o motivo pelo qual a cópia existe.
- Se faltar a página de termos: registre "evidência não localizada" e siga como faixa C. Não deixe para "confirmar depois" — o item não entra enquanto a evidência não existir.

## 3. As três faixas, e a incerteza cai na terceira

- **Faixa A — reuso livre confirmado**: domínio público confirmado, CC0 ou licença explícita de reuso irrestrito. Integra, copia, redistribui. Domínio público só entra em A quando a instituição declarar isso, não quando a obra for antiga.
- **Faixa B — restritiva com atribuição**: CC BY-NC ou equivalente não-comercial com atribuição. Consulta, cita e guarda cópia para preservação; **não redistribui como se fosse A** — a condição viaja com o arquivo. Um acervo sem fins lucrativos não pode "soltar" a restrição de terceiro nem adotar a própria licença para ele.
- **Faixa C — proibida**: copyright reservado, reprodução proibida sem autorização expressa. Não integra; registra apenas como fonte de consulta e descoberta.
- **Licença incerta é faixa C até confirmação.** Ausência de aviso não é permissão: "o site não diz nada" e "o site não carregou para eu ler" são o mesmo caso.
- **Acesso gratuito não é licença.** Um acervo vaticano libera leitura sem cadastro e proíbe expressamente que texto ou imagem sejam reproduzidos sem autorização — leitura livre, integração proibida. Ficou registrado como fonte de consulta.
- **Site que devolve shell de JavaScript também é incerteza.** Um programa de digitalização de arquivos em risco não expôs termo de reuso em verificação automatizada; o catálogo não presumiu CC0 e marcou "confirmar item a item". A presunção teria colocado milhares de imagens alheias sob licença que ninguém leu.

## 4. O filtro roda antes de integrar, nunca depois

- **A triagem é porta de entrada, não auditoria posterior.** Depois que a cópia sai, ela não volta: replicação e cache de terceiros são irreversíveis. Retirar do catálogo não desfaz a redistribuição.
- **Erro de licença é o único sem conserto retroativo.** Erro de descrição corrige-se com edição; erro de licença já produziu uma cópia que não deveria existir.
- **Na dúvida entre duas faixas, escolha a mais restritiva e escreva a dúvida na ficha.** "Parecia aberto" não é evidência e não serve de justificativa.
- **Detentor nomeado é pré-requisito das faixas A e B.** Item sem autor ou instituição identificável não tem com quem confirmar licença — portanto é C.

## 5. Arquivo adormecido: a cópia que não se serve

- **Guarde a cópia, sirva o link original.** Para A e B, guarda-se a cópia verificada (hash + metadados) e aponta-se o original enquanto ele estiver saudável. O papel é failsafe, não concorrência com a fonte nem redistribuição ativa.
- **Só dano ao original justifica servir a cópia**: original fora do ar, danificado ou com acesso restringido/censurado. Registre qual dos três ocorreu e em que data foi constatado.
- **Original saudável com espelho servido é violação de B.** É o jeito mais fácil de rebaixar uma licença não-comercial sem alterar uma linha do termo: basta o público parar de chegar à fonte.
- **Para C a cópia nem deveria existir**, dano ao original ou não — arquivo adormecido não é porta dos fundos para item proibido, porque a triagem já decidiu que o item não entra.
- **Recheque o original antes de cada ativação.** "Estava fora do ar semana passada" não é estado atual.

## 6. Citação obrigatória: autor, URL original, data de verificação

- **Três campos sempre, inclusive em A.** Autor ou instituição, URL original e data de verificação. Link solto não é citação e não permite reauditar a licença depois.
- **A citação vale mesmo quando a licença não exige.** Um acervo internacional declara os itens "livres para usar e reusar" e apenas *pede* crédito, sem exigir legalmente — e o crédito foi mantido de todo modo. Crédito não é opcional por conveniência.
- **A data é a do dia em que você abriu a página, não a da publicação do item.** Licença muda; ficha sem data recente é ficha não verificada.
- **Cópia adormecida ativada continua citando a fonte.** Servir a cópia não transfere autoria nem dispensa atribuição.

## 7. Conhecimento de comunidade: consentimento antes, não depois

- **Antes de copiar conhecimento de comunidade, obtenha consentimento do detentor.** Conhecimento ancestral tem dono: a comunidade que o detém, não o site que o hospeda nem o curador que o encontrou.
- **Consentimento posterior não é consentimento.** Publicar e depois pedir desculpa repete o erro da faixa C com mais gente afetada — o pedido de retirada chega quando já houve replicação.
- **Propriedade do conhecimento, consentimento prévio informado e benefício comunitário são requisitos, não boas intenções.** Sem nome de quem consentiu e data na ficha, o item não está pronto.
- **Quem decide sobre conteúdo sensível de comunidade não é o curador nem o agente de IA.** O caso vai para decisão humana antes da integração.

## 8. Informação falsa e apropriação de autoria são dois erros

- **Informação falsa** erra pelo conteúdo, mesmo assinada por quem a publicou. Correção: verificar a veracidade **antes** de publicar.
- **Apropriação de autoria** erra pela relação com o dado, mesmo quando tudo que está escrito é verdadeiro. Correção: citar a fonte.
- **As correções não se substituem.** Citar fonte não torna o conteúdo verdadeiro; verificar o conteúdo não autoriza publicá-lo sem crédito. Tratar os dois como um erro único leva a "resolver" plágio com verificação e mentira com citação.
- **O que se preserva é a fonte, não a autoria de quem postou.** Se o conteúdo não é próprio, quem publica responde por ele e pela origem, e nunca pode apresentá-lo como seu.

## 9. Template

```markdown
## Ficha de triagem — <título do item>

- **Obra:** <tipo de documento, data de produção, extensão>
- **Detentor:** <autor ou instituição que responde pelo item>
- **Licença declarada:** <nome exato da licença, ou "incerta">
- **Evidência da licença:** <URL da página de termos + trecho literal curto; ou "não localizada (motivo)">
- **Faixa:** <A reuso livre confirmado | B restritiva com atribuição | C proibida>
- **Permitido:** <consultar / citar / integrar / guardar cópia / servir cópia>
- **Proibido:** <redistribuir como A / uso comercial / reproduzir sem autorização>
- **Data de verificação:** <AAAA-MM-DD, dia em que a página foi aberta>
- **Cópia adormecida:** <hash sha256 + onde está guardada; "não se aplica" para C>
- **Citação:** <autor/instituição> — <URL original> — verificado em <AAAA-MM-DD>
- **Próximo passo:** <integrar | registrar só como fonte de consulta | pedir autorização a <quem>>
```

## 10. Anti-padrões — o que já custou tempo

1. **Presumir permissão por omissão.** Termo ausente ou ilegível vira "deve ser aberto" e o item entra como faixa A. Consequência: redistribuição irreversível de obra alheia, e a ficha não tem nem a quem pedir retirada.
2. **Trocar o link original por espelho com o original saudável.** O espelho "funciona melhor" e a fonte perde o acesso. Consequência: redistribuição ativa de licença B e concorrência com quem criou o conteúdo.
3. **Citar autor sem data de verificação.** Link solto parece citação e não é. Consequência: ninguém refaz a triagem nem percebe que o termo mudou.
4. **Usar "acesso gratuito" como licença.** Leitura livre lida como reuso autorizado. Consequência: cópia de acervo cujo termo proíbe reprodução expressamente.
5. **Integrar conhecimento de comunidade e pedir consentimento depois.** Consequência: retirada pública com replicação já distribuída — a comunidade descobre o acervo pelo dano.
6. **Resolver apropriação de autoria com verificação de fatos**, ou o contrário. Consequência: o item continua sem crédito, agora com selo de verificado.

## 11. Antes de declarar pronto

1. `grep -n '\*\*Faixa:\*\*' <ficha>` retorna exatamente uma linha e ela diz `A `, `B ` ou `C ` — nunca "a confirmar".
2. `grep -n '\*\*Evidência da licença:\*\*' <ficha>` traz uma URL `http(s)` e um trecho literal; se trouxer "não localizada", a faixa tem de ser `C`.
3. `grep -nE 'incerta|não verificad|a confirmar' <ficha>` sai vazio em ficha marcada A ou B.
4. `curl -sI <url-original> | head -n 1` responde `HTTP/` com 200, 301 ou 302 antes de publicar; se não responder, a ficha diz qual dos três danos ocorreu e em que data.
5. `sha256sum <copia>` bate caractere a caractere com o campo "Cópia adormecida".
6. `date +%F` é igual ao campo "Data de verificação" — a ficha foi verificada hoje, não importada.
7. `grep -ni 'detentor:.*desconhecid' <ficha>` sai vazio.
8. Em item de comunidade, existe registro escrito com nome de quem consentiu e data anterior à publicação; sem isso o item não é publicado.
9. `git log --oneline -- <caminho-da-copia>` mostra a integração posterior à criação da ficha — nunca o contrário.

## 12. Exemplo aplicado

Gallica — restritiva com atribuição, faixa B:

```markdown
## Ficha de triagem — Gallica (Bibliothèque nationale de France)

- **Obra:** acervo de livros, manuscritos, mapas, partituras e fotografias digitalizados, majoritariamente domínio público, reunido de 300+ instituições parceiras.
- **Detentor:** Bibliothèque nationale de France (BnF).
- **Licença declarada:** reuso não-comercial livre com atribuição da fonte.
- **Evidência da licença:** termos da Gallica, https://gallica.bnf.fr — reuso não-comercial condicionado à atribuição.
- **Faixa:** B restritiva com atribuição.
- **Permitido:** consultar, citar, integrar para uso sem fins lucrativos, guardar cópia para preservação.
- **Proibido:** redistribuir como faixa A, soltar a condição de não-comercialidade, servir a cópia com o original saudável.
- **Data de verificação:** 2026-10-11
- **Cópia adormecida:** hash sha256 com metadados; servida só se o original sair do ar, for danificado ou censurado.
- **Citação:** Bibliothèque nationale de France — https://gallica.bnf.fr — verificado em 2026-10-11.
- **Próximo passo:** integrar mantendo atribuição e restrição não-comercial no próprio item, sem herdar a licença do acervo.
```

Programa de arquivos em risco (British Library / Arcadia Fund) — licença não verificada, faixa C até confirmar:

```markdown
- **Obra:** programa de digitalização de arquivos em risco, com cópias disponíveis no site do programa e no catálogo da instituição.
- **Detentor:** British Library / Arcadia Fund.
- **Licença declarada:** incerta — leitura gratuita documentada, termo de reuso em massa não lido.
- **Evidência da licença:** https://eap.bl.uk devolveu shell de JavaScript na verificação; nenhum termo de reuso encontrado.
- **Faixa:** C proibida até confirmação item a item.
- **Permitido:** consultar e apontar o original; nada de cópia.
- **Próximo passo:** confirmar a licença de um item específico antes de qualquer cópia.
```
