---
name: qa-compilacao-latex
description: Checklist de QA para qualquer documento LaTeX — compilação em passes suficientes, leitura correta do log, baseline de overfull, inspeção visual das páginas alteradas com pdftoppm e auditoria do PDF como artefato (texto extraído, metadados, outline). Carregar ANTES de declarar pronta uma mudança em qualquer arquivo .tex, ou antes de entregar a terceiros um PDF gerado por LaTeX.
---

# QA de compilação LaTeX com inspeção visual

Revisado em: 2026-11-29

Compilação limpa, log sem warnings e PDF gerado não são a mesma coisa. **O log limpo não garante que a página renderiza bem** — colisão com cabeçalho, eixo de figura cortado, tabela estourando a margem, texto ilegível em figura densa: nada disso gera erro ou warning de compilação. Só aparece na inspeção visual do PDF renderizado. Esta skill transforma isso em rotina verificável.

**Escopo negativo:** esta skill cobre *verificação* de um documento LaTeX. Ela não define convenções de redação, numeração ou bibliografia — para isso, carregue `redacao-tecnica` junto. Não substitui revisão de conteúdo.

## 1. Use quando / Não use quando

- **Use quando** for declarar pronta uma mudança em `.tex`, entregar um PDF a terceiros, ou revisar um PDF gerado por LaTeX.
- **Use quando** desconfiar de um PDF que "compila mas está estranho".
- **Não use quando** o problema for de prosa, citação ou numeração de equações — é `redacao-tecnica`.
- **Não use quando** a saída não for PDF (HTML, EPUB): o núcleo aqui é o par log × render.

## 2. Entradas / pré-requisitos

- O `.tex` que compila e um comando de compilação conhecido (`latexmk -pdf` ou `pdflatex`).
- `pdftoppm` e `pdftotext` (pacote **poppler-utils**); opcional `mutool` ou `pdftk` para o outline.
- **O baseline do documento.** Se não existe, crie na primeira execução (seção 3) — sem baseline não há como distinguir regressão de estado inicial.

## 3. Compilação

- **Compile passes suficientes.** `latexmk -pdf` resolve sozinho o número de passes; com `pdflatex` direto, **3 passes**. Referências cruzadas, sumário e bibliografia podem levar 3 até estabilizar.
- **Critério de pronto:** 0 erros, 0 `Reference ... undefined`, 0 `Label ... multiply defined`. Verifique no log, não na tela.
- **Se a busca no log não acha o que você vê na tela, suspeite da codificação.** Logs de TeX frequentemente saem em Latin-1, e um `grep` em UTF-8 falha **em silêncio** ao procurar acentos. Use `grep -a` (força modo texto) e confirme com `file -i <arquivo>.log`. Silêncio do grep não é ausência do problema.
- **Com bibliografia** (`biblatex`/`bibtex`), rode o passe da bibliografia entre as compilações e confira 0 `Citation ... undefined`.
- **Registre o baseline** no repositório (seção 9). Número redescoberto a cada sessão é número perdido.

## 4. Baseline de overfull/underfull

- **Meça antes de mexer:** quantos overfull hbox existem hoje e qual a pior magnitude (pt). `grep -a "Overfull \\\\hbox" <arquivo>.log`.
- **Qualquer overfull novo além do baseline é regressão até provado o contrário.** Não é aceitável "só um pouco pior". Cada novo tem causa identificável — texto longo numa célula, palavra sem ponto de hifenização, `\texttt` sem quebra — e deve ser corrigido na hora, não acumulado.
- **Documente o baseline no projeto** (seção 9), para a próxima sessão comparar sem redescobrir.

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
- **Referência cruzada escrita à mão** em vez de `\ref{}`/`\eqref{}`: `grep -noE "[Ff]igura~?[0-9]+\.[0-9]+"` e equivalentes. Sintoma de número que dessincroniza na próxima renumeração.
- **Labels duplicados ou órfãos:** cruze `\label{}` contra `\ref{}`/`\eqref{}`/`\cite{}`.
- **Convenções do projeto** que a sessão possa ter quebrado: estilo de tabela, largura padrão de figura, marca de rascunho.

## 8. Artefatos derivados

- **Artefato combinado é derivado e descartável** — edição completa que concatena volumes, PDF/A, versão para impressão. **Nunca edite o gerado à mão**: a próxima regeneração apaga a correção sem aviso.
- **Regenerar pelo script e recompilar 3×** sempre que qualquer fonte mudar.
- **O outline do artefato combinado é o defeito mais comum:** conferir a árvore de bookmarks (seção 6) faz parte do QA dele, não só o texto.

## 9. Template — baseline do documento

```markdown
## Baseline de <documento> — atualizado em AAAA-MM-DD
- Compilação: <latexmk -pdf | N passes de pdflatex> · 0 erros · 0 refs indefinidas
- Overfull hbox: <N> ocorrências · pior caso <X,X> pt — <página/descrição>
- Underfull hbox: <N>
- Labels duplicados: 0
- Páginas com figura gerada por script: <lista>
- Artefatos derivados: <script que gera> → <arquivo>
```

## 10. Anti-padrões — o que já custou tempo

1. **Declarar pronto porque o log está limpo.** O defeito da capa passou por todas as versões com log limpo; só aparecia no render.
2. **Concluir "não há o acento no log" com `grep` puro.** Falha silenciosa por codificação: o problema está lá, a busca é que não olhou.
3. **Aceitar "só mais um overfull".** Baseline sem dono vira permissão para piorar. Cada novo é regressão até prova contrária.
4. **Inspecionar só a página da figura nova.** A mudança de prosa que empurrou a tabela fica sem revisão.
5. **Editar o PDF ou o artefato combinado à mão.** A regeneração seguinte apaga, e ninguém descobre até a entrega.
6. **Julgar layout pelo `pdftotext`.** A extração fragmenta equação e produz falso positivo com aparência de achado técnico.
7. **Confiar na contagem de bookmarks sem olhar a árvore.** Nível irmão errado conta igual a nível certo.
8. **Rodar a varredura de regressão no arquivo inteiro.** Ruído esconde o que a sessão introduziu.

## 11. Antes de declarar pronto

1. `latexmk -pdf` (ou `pdflatex` 3×) — 0 erros, 0 refs indefinidas, 0 labels duplicados, conferido com `grep -a` no `.log`.
2. Compare overfull/underfull com o baseline e **liste cada novo com magnitude em pt**.
3. `pdftoppm -png -r 150` em **cada** página alterada e abra as imagens — inclusive as que só mudaram de lugar.
4. `pdftotext -layout <arquivo>.pdf - | grep -n '??'` sai vazio, e não há `U+FFFD` no texto extraído.
5. `mutool show <arquivo>.pdf outline` — níveis irmãos corretos, nenhum capítulo pendurado.
6. Varreduras de regressão da seção 7, restritas ao que mudou.
7. Se há artefato derivado: regenerado pelo script e recompilado 3× — o gerado **não** foi editado à mão.
8. Baseline atualizado no arquivo do projeto (seção 9), com a data.

> Skill irmã: `redacao-tecnica` (convenções de prosa, equações e referências). Para transformar um achado deste QA em item de trabalho, use `backlog-tecnico`.
