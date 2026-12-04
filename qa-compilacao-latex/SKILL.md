---
name: qa-compilacao-latex
description: Checklist de QA para qualquer documento LaTeX — compilação em passes suficientes, leitura correta do log, baseline de overfull, inspeção visual das páginas alteradas com pdftoppm e auditoria do PDF como artefato (texto extraído, metadados, outline) — mais a verificação exaustiva do artefato entregue, em qualquer formato. Carregar ANTES de declarar pronta uma mudança em qualquer arquivo .tex, ou antes de entregar a terceiros um PDF gerado por LaTeX.
---

# QA de compilação LaTeX com inspeção visual

Revisado em: 2026-11-30

Estas regras vêm de um projeto de documentação técnica em LaTeX — livro/coleção com implementações de referência em código — onde o defeito só aparecia no render. Compilação limpa, log sem warnings e PDF gerado não são a mesma coisa. **O log limpo não garante que a página renderiza bem** — colisão com cabeçalho, eixo de figura cortado, tabela estourando a margem, texto ilegível em figura densa: nada disso gera erro ou warning de compilação. Só aparece na inspeção visual do PDF renderizado. Esta skill transforma isso em rotina verificável.

**Escopo negativo:** esta skill cobre *verificação* de um documento LaTeX. Ela não define convenções de redação, numeração ou bibliografia — para isso, carregue `redacao-tecnica` junto. Não substitui revisão de conteúdo.

## 1. Use quando / Não use quando

- **Use quando** for declarar pronta uma mudança em `.tex`, entregar um PDF a terceiros, ou revisar um PDF gerado por LaTeX.
- **Use quando** desconfiar de um PDF que "compila mas está estranho".
- **Não use quando** o problema for de prosa, citação ou numeração de equações — é `redacao-tecnica`.
- **Não use quando** a saída não for PDF (HTML, EPUB): o núcleo aqui é o par log × render.

## 2. Entradas / pré-requisitos

- O `.tex` que compila e um comando de compilação conhecido (`latexmk -pdf` ou `pdflatex`).
- `pdftoppm` e `pdftotext` (pacote **poppler-utils**); opcional `mutool` ou `pdftk` para o outline.
- **O baseline do documento.** Se não existe, crie na primeira execução (seções 4 e 10) — sem baseline não há como distinguir regressão de estado inicial.

## 3. Compilação

- **Compile passes suficientes.** `latexmk -pdf` resolve sozinho o número de passes; com `pdflatex` direto, **3 passes**. Referências cruzadas, sumário e bibliografia podem levar 3 até estabilizar.
- **Critério de pronto:** 0 erros, 0 `Reference ... undefined`, 0 `Label ... multiply defined`. Verifique no log, não na tela.
- **Se a busca no log não acha o que você vê na tela, suspeite da codificação.** Logs de TeX podem sair em Latin-1, e um `grep` com padrão UTF-8 falha **em silêncio** ao procurar acento — `grep -a` não resolve: `-a` só força o modo texto, o byte do acento continua diferente. Decida a leitura por `file -i <arquivo>.log`: se não indicar `utf-8`, converta com `iconv -f latin1 -t utf8 <arquivo>.log | grep -a <padrão>`; se indicar, use `grep -a <padrão> <arquivo>.log`. Converter um log que já é UTF-8 também dá falso negativo — a conversão segue o `file -i`, não o palpite. Silêncio do grep não é ausência do problema.
- **Com bibliografia** (`biblatex`/`bibtex`), rode o passe da bibliografia entre as compilações e confira 0 `Citation ... undefined` — sem esse passe, toda `\cite` nova sai indefinida e o log acusa o que não é erro de fonte.
- **Registre o baseline** no repositório (seção 10). Número redescoberto a cada sessão é número perdido.

## 4. Baseline de overfull/underfull

- **Meça antes de mexer:** quantos overfull hbox existem hoje e qual a pior magnitude (pt). `grep -a "Overfull \\\\hbox" <arquivo>.log`.
- **Qualquer overfull novo além do baseline é regressão até provado o contrário.** Não é aceitável "só um pouco pior". Cada novo tem causa identificável — texto longo numa célula, palavra sem ponto de hifenização, `\texttt` sem quebra — e deve ser corrigido na hora, não acumulado.
- **Documente o baseline no projeto** (seção 10), para a próxima sessão comparar sem redescobrir.

## 5. Inspeção visual — a etapa que o log nunca substitui

- **Renderize toda página alterada:** `pdftoppm -png -r 150 -f <pág-inicial> -l <pág-final> <arquivo>.pdf <prefixo>` e abra as imagens.
- **"Página alterada" inclui as que mudaram de lugar.** Editar prosa empurra tabela para uma quebra ruim e faz texto colidir com cabeçalho — o `.tex` editado não avisa.
- **Vale em dobro para figura gerada por script.** A geometria pode estar correta nos dados e renderizar mal: eixo com escala errada, legenda sobrepondo curva, fonte pequena demais.
- **Confira os dois lados da margem.** Overfull corta à direita; underfull abre buraco no meio. Os dois aparecem no render, não no log.

## 6. Auditar o PDF como artefato

O PDF é entregável, não subproduto. Ele tem defeitos próprios que nenhum `.tex` correto explica:

- **Texto extraído** — `pdftotext -layout <arquivo>.pdf -` e procure `??` (referência não resolvida) e `U+FFFD` (`�`, caractere de substituição). Também vale contar bytes de controle residuais.
- **Ressalva obrigatória:** a extração **fragmenta equações e tabelas** — linha vira coluna, fração vira duas linhas, expoente se desloca. Um achado da extração é **suspeita, não defeito**. Confirme no render, com `pdftoppm`. É por isso que esta seção vem depois da anterior, e não no lugar dela.
- **Metadados** — `pdftitle`, `pdfauthor`, `pdfsubject`, `pdfkeywords` preenchidos. Título com matemática precisa de `\texorpdfstring`, senão o bookmark sai com lixo e aparecem warnings.
- **Outline/bookmarks** — leia a árvore de verdade (`mutool show <arquivo>.pdf outline` ou `pdftk <arquivo>.pdf dump_data`). Confira **níveis irmãos**: capítulo pendurado como filho do volume errado não gera nenhum warning.
- **Arquivo recebido com extensão mentirosa** — antes de tentar ler um `.md`, `.txt` ou `.csv` que veio de fora, confira o tipo real (`file -i`, ou os primeiros bytes). Binário renomeado quebra o parser e gera diagnóstico errado.

## 7. Varreduras baratas de regressão

Rode sobre **o que mudou nesta sessão**, não no arquivo inteiro — varrer tudo gera ruído e esconde o achado novo.

- **Aspas retas em prosa**, se a convenção do projeto é tipográfica (`` ` `` / `'`): `grep -o '"' <arquivo>.tex | wc -l`. Cada `"` reto pode virar caractere ativo de pacote de idioma.
- **Referência cruzada escrita à mão** em vez de `\ref{}`/`\eqref{}`: `grep -noE "([Ff]igura|Tabela|Equação)[ ~]?[0-9]+\.[0-9]+" <arquivo>.tex` lista cada número fixo digitado na prosa, com espaço ou `~`. Sintoma de número que dessincroniza na próxima renumeração.
- **Labels duplicados ou órfãos:** cruze `\label{}` contra `\ref{}`/`\eqref{}`/`\cite{}` — label definido duas vezes resolve a referência para a definição que veio depois, e label órfão é sobra de figura removida que deixou um `\ref{}` apontando para nada. Nenhum dos dois para a compilação: o PDF sai com a referência no lugar errado.
- **Convenções do projeto** que a sessão possa ter quebrado: estilo de tabela, largura padrão de figura, marca de rascunho — quebra de convenção não gera warning; o PDF compila limpo e a divergência só aparece comparando com o padrão documentado.

## 8. Artefatos derivados

- **Artefato combinado é derivado e descartável** — edição completa que concatena volumes, PDF/A, versão para impressão. **Nunca edite o gerado à mão**: a próxima regeneração apaga a correção sem aviso.
- **Regenerar pelo script e recompilar 3×** sempre que qualquer fonte mudar — contadores de página e referências cruzadas só estabilizam depois dos passes da seção 3.
- **O outline do artefato combinado é o defeito mais comum:** conferir a árvore de bookmarks (seção 6) faz parte do QA dele, não só o texto.

## 9. Artefato entregue — verificação exaustiva (qualquer formato)

Regras derivadas de defeitos que passaram por compilação limpa, por checklist
cumprido e por inspeção parcial, e chegaram ao leitor assim mesmo. Valem para o
que é entregue — PDF, apresentação, página — e não só para o fonte que o gerou.

- **Verifique o artefato que será entregue, não a fonte que o gerou.** Auditar
  o `.tex` não audita o PDF; auditar o HTML de origem não audita o `.pptx`
  exportado. O renderizador de entrega aplica métricas próprias — posição da
  primeira linha de base, quebra de linha, substituição de fonte — e é nele que
  o defeito aparece. Meça a geometria **final**: se houver transformação entre
  fonte e entrega, reproduza-a na medição.
- **Exaustivo, nunca por amostra.** Inspecionar algumas páginas e concluir que
  as demais seguem o padrão é como o defeito sobrevive: cada página tem
  conteúdo próprio e falha por motivo próprio. Renderize e olhe **todas**.
- **Itere até zero.** Um achado corrigido com outros pendentes não é entrega.
  Cada correção pode introduzir outra — correção de posição desloca tudo,
  encurtar título muda a quebra —, então **reaudite por inteiro depois de cada
  rodada**, não só o que foi tocado.
- **Automatize o que é geométrico.** Sobreposição de caixas, texto maior que a
  própria caixa, invasão de margem e estouro de página são verificáveis por
  programa a partir das coordenadas e da largura real do texto. O olho erra e
  cansa; o teste não. Reserve a inspeção visual para o que ele não pega:
  hierarquia, ritmo, legibilidade.
- **Confira a fidelidade do texto, não só a geometria.** Compare o texto
  reconstruído no artefato com o da fonte, normalizando espaço e caixa. É assim
  que se pega marcação perdida na conversão — a quebra de linha que sumiu e
  colou duas frases é invisível para qualquer checagem de layout.
- **Subconjunto de fonte perde caractere sem avisar.** Fonte incorporada ou
  subsetada que não cobre todo o texto rende `▯` no lugar do glifo, sem erro de
  compilação. Sinal de menos (U+2212), travessão, símbolos e setas costumam
  ficar fora da faixa latina. Confira a cobertura contra o texto real.
- **Fonte do sistema desatualizada falseia o render.** Ao prever o resultado
  por um renderizador substituto, garanta que ele usa a **mesma versão** da
  fonte do artefato. Regenerar a fonte e não atualizar a instalada produz
  diagnóstico de um defeito que já não existe — ou esconde um que existe.

**Fronteira de permissão:** nenhum commit sem pedido explícito — consentimento de sessão anterior não vale.

## 10. Template — baseline do documento

```markdown
## Baseline de <documento> — atualizado em AAAA-MM-DD
- Compilação: <latexmk -pdf | N passes de pdflatex> · 0 erros · 0 refs indefinidas
- Overfull hbox: <N> ocorrências · pior caso <X,X> pt — <página/descrição>
- Underfull hbox: <N>
- Labels duplicados: 0
- Páginas com figura gerada por script: <lista>
- Artefatos derivados: <script que gera> → <arquivo>
```

## 11. Anti-padrões — o que já custou tempo

1. **Declarar pronto porque o log está limpo.** O defeito da capa passou por todas as versões com log limpo; só aparecia no render.
2. **Concluir "não há o acento no log" com `grep` puro — ou só com `grep -a`.** `-a` lê os bytes como texto, não converte codificação: log Latin-1 com padrão UTF-8 sai vazio do mesmo jeito. Só `iconv` depois do `file -i` resolve; sem isso o problema está lá e a busca é que não olhou.
3. **Aceitar "só mais um overfull".** Baseline sem dono vira permissão para piorar. Cada novo é regressão até prova contrária.
4. **Inspecionar só a página da figura nova.** A mudança de prosa que empurrou a tabela fica sem revisão.
5. **Editar o PDF ou o artefato combinado à mão.** A regeneração seguinte apaga, e ninguém descobre até a entrega.
6. **Julgar layout pelo `pdftotext`.** A extração fragmenta equação e produz falso positivo com aparência de achado técnico.
7. **Confiar na contagem de bookmarks sem olhar a árvore.** Nível irmão errado conta igual a nível certo.
8. **Rodar a varredura de regressão no arquivo inteiro.** Ruído esconde o que a sessão introduziu.

## 12. Antes de declarar pronto

1. `latexmk -pdf` (ou `pdflatex` 3×) — 0 erros, 0 refs indefinidas, 0 labels duplicados, conferido no `.log` com a leitura que o `file -i` indicar: `iconv -f latin1 -t utf8 <arquivo>.log | grep -a <padrão>` se não for UTF-8, `grep -a <padrão> <arquivo>.log` se for.
2. Rode `grep -aE 'Overfull|Underfull' <arquivo>.log`, compare com o baseline e **liste cada novo com magnitude em pt**.
3. `pdftoppm -png -r 150` em **cada** página alterada e abra as imagens — inclusive as que só mudaram de lugar.
4. `pdftotext -layout <arquivo>.pdf - | grep -n '??'` sai vazio, e não há `U+FFFD` no texto extraído.
5. `mutool show <arquivo>.pdf outline` — níveis irmãos corretos, nenhum capítulo pendurado.
6. Rode os `grep` da seção 7 restritos aos arquivos alterados na sessão (`git diff --name-only -- '*.tex'`), não no repositório inteiro.
7. Se há artefato derivado: regenerado pelo script e recompilado 3× — o gerado **não** foi editado à mão.
8. Baseline atualizado no arquivo do projeto (seção 10), com a data.
9. Verificação exaustiva do artefato entregue (seção 9): zero achados em **todas** as páginas, reauditada por inteiro depois de cada correção.

## 13. Exemplo aplicado — o template preenchido

```markdown
## Baseline de manual-de-operacao.tex — atualizado em 2026-11-30
- Compilação: latexmk -pdf · 0 erros · 0 refs indefinidas
- Overfull hbox: 3 ocorrências · pior caso 12,4 pt — tabela de parâmetros, p. 47
- Underfull hbox: 1
- Labels duplicados: 0
- Páginas com figura gerada por script: 12 e 23 (diagrama de fluxo)
- Artefatos derivados: scripts/monta_combinado.sh → manual-completo.pdf
```

Na sessão seguinte, esse bloco responde à primeira pergunta do QA — *piorou ou já era assim?* — sem recompilar: 12,4 pt na p. 47 é o estado inicial aceito; overfull novo em outra página é regressão até prova contrária. Sem o bloco, o número é redescoberto (e o "só mais um" volta a passar).

> Skills irmãs, em ordem: carregue `redacao-tecnica` **junto** (convenções de prosa, equações e referências) antes de corrigir o achado; para transformar o achado em item de trabalho, use `backlog-tecnico` **depois** do QA.
