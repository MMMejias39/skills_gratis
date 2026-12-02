---
name: redacao-tecnica
description: Convenções de redação técnica para documento LaTeX longo e numerado (livro técnico, relatório, manual, tese) — numeração e citação de equações, figuras e tabelas, aspas, estrutura de capítulo, veracidade de referências e elaboração de exercícios. Carregar ANTES de escrever ou editar prosa, equação, figura ou exercício num .tex extenso com numeração por capítulo/seção, ou antes de revisar um capítulo já escrito contra essas convenções.
---

# Redação técnica em documento LaTeX longo e numerado

Revisado em: 2026-12-01

Regras extraídas de defeitos reais em documentos técnicos extensos (livro,
relatório, manual, tese) pensados para **consulta por partes**: cada item existe
porque a falha já apareceu em versão publicada, não porque é elegante.

**Escopo negativo:** cobre prosa, equação, figura, tabela, estrutura e exercício.
A Seção 11 é a exceção deliberada: vale para qualquer artefato renderizado —
PDF, apresentação, página — porque o defeito que ela descreve independe do formato.
Compilação, log e render do PDF estão em `qa-compilacao-latex` (carregue junto
antes de declarar pronto); priorização de correção, em `backlog-tecnico`; escopo
e emenda de norma citada, em `citacao-normas-tecnicas`.

## 1. Use quando / Não use quando

- **Use quando** escrever ou editar prosa, equação, figura, tabela, referência ou
  exercício em `.tex` extenso com numeração por capítulo/seção, inclusive ao
  revisar um capítulo existente contra o padrão do documento.
- **Não use** para problema só de compilação/log/PDF (`qa-compilacao-latex`) nem
  para escopo ou edição de norma citada (`citacao-normas-tecnicas`).

## 2. Entradas / pré-requisitos

- O `.tex` (ou o capítulo) e a **regra de numeração vigente** (`\numberwithin`
  de equação/figura/tabela e o prefixo de label) — sem ela, pare e descubra antes
  de escrever: decide onde a equação entra e como o label é nomeado.
- A lista de símbolos/nomenclatura, para checar colisão antes de letra nova.
- O baseline de compilação (mantido por `qa-compilacao-latex`), para distinguir regressão de estado inicial.

## 3. Equações

- Equação numerada sempre em
  `\begin{equation}\label{eq:<prefixo>}...\end{equation}`, nunca solta em
  `$...$`/`$$...$$` — exceção: troca de símbolo por valor numérico e o "Onde
  $X=...$" que segue equação numerada; nunca linha em branco dentro do
  environment nem de `$...$`: ambas abortam com `! Missing $ inserted.` (rc 1).
- **Prefixo de label estável e documentado** (ex.: `eq:c<capítulo>-<n>` com
  `\numberwithin{equation}{section}`); renomear label quebra `\eqref{}` em todo
  o documento, então preserve os existentes.
- **Toda equação cita `\eqref{}` de si mesma no parágrafo que a antecede.**
  Verificação: para cada `\label{eq:...}`, o `\eqref{}` do label está nos
  parágrafos anteriores — explicar o conceito sem o número não basta.
- **Equação nova entra ao fim do capítulo/subseção**, nunca no meio — com
  numeração por posição física, inserir no meio renumera em cascata todos os
  labels e `\eqref{}` seguintes.
- **Referência sempre por `\eqref{}`**, nunca `Equação <cap>.<n>` solto nem ao
  citar outro capítulo; encadeie com vírgulas (`Eqs.~\eqref{a}, \eqref{b}`), nunca
  barra sem espaço — números com `/` já geraram overfull hbox por falta de quebra.
- **Cheque colisão de símbolo na nomenclatura antes de letra nova**, sobretudo com
  grego já usado; símbolo com outro significado só vale em contextos que nunca
  coexistem, com nota explícita ("não confundir com...").

## 4. Figuras e tabelas

- `\label{fig:<id>}` / `\label{tab:<id>}` referenciados por `Figura~\ref{}` /
  `Tabela~\ref{}` **antes** de aparecerem — nunca "a figura abaixo".
- `\caption[curta]{longa}` sempre que houver Lista de Figuras/Tabelas; sem a
  forma curta, a legenda vaza para a lista e a torna ilegível.
- Tabela em `booktabs` (`\toprule`/`\midrule`/`\bottomrule`), nunca `\hline` nem
  barras: grade em toda linha e célula justificada é como a tabela estoura e sai
  cortada na margem; texto largo em `>{\raggedright\arraybackslash}p{Xcm}`.
- Largura de figura em 2–4 categorias por tipo de conteúdo (gráfico simples,
  diagrama com legenda, composta, foto vertical), não ad-hoc — valor no olho vira figura ilegível.
- Float com fallback `[htbp]`, nunca só `[h]` — o LaTeX promove sozinho e gera
  warning de ruído no log.
- Imagem de terceiros só com licença livre **verificada na página real**, com
  autor, fonte e licença creditados no próprio `\caption{}`.
- **Figura nova só entra vista no render** — o log não acusa geometria errada
  nem figura ilegível; a rotina de `pdftoppm` está em `qa-compilacao-latex`.

## 5. Prosa e estrutura de capítulo

- Aspas: com `babel` em idioma de aspas curvas, confira se `"` reto virou
  shorthand ativo — em português engole o espaço seguinte; use as tipográficas
  (dois acentos graves abrem, dois apóstrofos fecham), exceto em `verbatim`.
- Termo estrangeiro recorrente ou acrônimo novo entra no `\hyphenation{}` do preâmbulo
  (acrônimo sem ponto de quebra); primeira ocorrência com o original e glossário.
- **Regra própria do projeto sobre marca de autoria/ferramenta é documentada e
  sem exceção** — fácil de violar ao gerar conteúdo em lote.
- Padronize se todo capítulo abre em página nova (`\clearpage` antes de
  `\section`/`\chapter`); documente a exceção em vez de deixá-la sem registro.
- Título longo colide com o número de página no cabeçalho (`fancyhdr`) **sem
  aviso de compilação** — só a inspeção visual mostra; use
  `\markboth{<curta>}{}` após o comando de seção para encurtar só o cabeçalho.
- Seção não numerada de front/back matter (prefácio, glossário, lista de
  símbolos) também precisa de `\markboth{}{}`: comando com `*` não o atualiza.
- Seção de fechamento por capítulo ("Resumo do capítulo", "Pontos-chave")
  mantém o mesmo formato em todo capítulo novo — sustenta a leitura por partes.

## 6. Veracidade de referências e fontes

- **Nenhuma referência nova sem verificação em fonte real** (editora, periódico,
  DOI, número/edição de norma) — nunca de memória nem aceita de LLM anterior;
  título fabricado e norma sem a emenda pressuposta são difíceis de notar depois.
- Número de norma citado só como texto, sem entrada na bibliografia, segue o
  mesmo rigor — não copie por proximidade de citação vizinha.
- Referência já validada em outro volume/capítulo para o mesmo autor/obra: copie
  a chave **verbatim** em vez de redigir entrada nova.
- **Todo dado factual (técnico, histórico, numérico) tem fonte rastreável**; sem
  fonte, marque como estimativa ou suposição — nunca como fato verificado.

## 7. Exercícios e prosa didática

Vale para exercício resolvido, exemplo numérico e estudo de caso:

1. **Fechamento pergunta↔resposta:** toda ferramenta da resolução está no enunciado
   (dado, equação citada, produto pedido) ou ensinada no capítulo — nunca estreia nela.
2. **Responda o que foi perguntado:** pedido um número, entregue aquele número;
   aproximação entra como comentário *depois* da resposta exata.
3. **Enunciado sem redundância nem ambiguidade:** cada grandeza uma vez, com o
   tipo certo (escalar × vetor); todo termo técnico definido ali ou no capítulo.
4. **Toda conta refeita à mão**, inclusive as dos comentários interpretativos.
5. **A conclusão decorre do calculado** — não compare grandezas incompatíveis
   nem conclua mais do que os números mostram.
6. **Coerência com a prosa do capítulo:** a resolução não contradiz o afirmado
   nem atribui efeito à causa errada.

Verificação: para cada símbolo/equação citado na resolução, procure onde foi
definido **antes** daquele ponto. Símbolo que só aparece dentro dela é o sintoma.

## 8. Template — equação, figura e exercício

```latex
% Equação citada no parágrafo anterior; figura citada antes de aparecer.
A relação entre <A> e <B> é dada pela Eq.~\eqref{eq:<cap>-<n>}:
\begin{equation}
  <expressão>
  \label{eq:<cap>-<n>}
\end{equation}
A Figura~\ref{fig:<id>} mostra <o quê>:
\begin{figure}[htbp]
  \centering\includegraphics[width=<largura>\linewidth]{<arquivo>}
  \caption[<curta>]{<longa>. Fonte: <autor>, <licença>.}\label{fig:<id>}
\end{figure}
\textbf{Exercício <n> — <título>.} Dados <a>, <b> e a Eq.~\eqref{eq:<cap>-<n>},
determine <pedido>, em <unidade>. \emph{Resolução.} <conta>; portanto <resposta>.
```

## 9. Anti-padrões — o que já custou tempo

1. **Número de equação escrito à mão (`Equação <cap>.<n>`).** Inserir equação no
   meio desloca a numeração e a citação passa a apontar para outra, sem erro de
   compilação.
2. **Esquecer o `\eqref{}` de auto-referência.** O leitor chega à equação sem
   saber que o parágrafo falava dela; o salto já passou por revisão.
3. **Equação no meio da seção com numeração por posição.** Renumera em cascata
   e quebra `\eqref{}` em capítulos que não estavam sendo editados.
4. **Confiar no log limpo.** Compila sem warning e a página tem cabeçalho
   colidindo, tabela cortada ou figura ilegível — só o render mostra.
5. **`\caption` longo sem forma curta.** A Lista de Figuras vira bloco de
   parágrafos e deixa de servir como índice escaneável.
6. **Referência de memória ou de LLM.** Título inexistente ou norma sem emenda
   entram com aparência de verificados e custam errata depois de publicado.
7. **Reescrever a skill irmã em vez de apontá-la.** As duas versões da regra
   divergem na primeira alteração.

## 10. Antes de declarar pronto

1. `grep -nE '([Ee]quaç(ão|ões)|[Ee]qs?\.?)[~ ]+[0-9]' *.tex` sai vazio — pega número separado por espaço ou por `~`, não só a forma com til.
2. Para cada `\label{eq:...}`, o `\eqref{}` do label está no parágrafo anterior.
3. `grep -c '\\caption' *.tex` = `grep -c '\\caption\[' *.tex`: toda legenda tem forma curta.
4. `grep -n '\\hline' *.tex` sai vazio; nenhum `tabular` com `|` na especificação de colunas.
5. Figura nova em largura de categoria; símbolo novo conferido na nomenclatura.
6. Contas refeitas à mão; resposta na unidade pedida; símbolo definido antes.
7. Nenhuma referência nova sem fonte real (DOI, editora, norma); chave validada verbatim.
8. Compilação, log, overfull, render e aspas retas: checklist de `qa-compilacao-latex`.
9. Seção 11: verificação exaustiva do artefato final, com zero achados — não a do fonte, não por amostra.

## 11. Verificação exaustiva do artefato final

Regras derivadas de defeitos que passaram por compilação limpa, por checklist
cumprido e por inspeção parcial, e chegaram ao leitor assim mesmo.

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
