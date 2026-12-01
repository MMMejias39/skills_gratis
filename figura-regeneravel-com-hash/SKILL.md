---
name: figura-regeneravel-com-hash
description: Método para tornar reproduzível byte a byte uma figura gerada por código — backend headless, seed, dpi, ambiente fixado e hash do binário como portão, com a rotina que separa mudança intencional de deriva silenciosa. Carregar ANTES de gerar ou regerar um PNG versionado de gráfico, ou antes de investigar por que o hash de uma figura mudou sem ninguém ter mexido nela.
---

# Figura regenerável, verificada por hash

Revisado em: 2026-11-30

Figura gerada por script parece o artefato mais reprodutível que existe: mesmo código, mesmo resultado. Na prática ela falha por quatro caminhos independentes — o script não grava arquivo nenhum, o `dpi` diverge do documentado, a versão da biblioteca de plot muda o render, e o binário muda sem que a mudança apareça no diff de texto. Estas regras vêm de um gráfico de radar cujo script terminava em `show()` (sem `savefig`), cujo documento prometia um `dpi` diferente do gerado, e cujo número de eixos não batia com o do texto que o descrevia.

**Escopo negativo:** esta skill cobre *reprodutibilidade do binário* — o que entra no pixel, o que prova que ele não mudou e como inspecionar o resultado. Escolher o tipo de gráfico, a escala e o significado dos números é do domínio. Quando a figura entra em PDF, a inspeção da página renderizada é de `qa-compilacao-latex` — carregue-a depois desta.

## 1. Use quando / Não use quando

- **Use quando** for criar ou regerar uma figura cujo PNG/PDF é versionado e serve de entregável.
- **Use quando** o hash do arquivo mudou e é preciso decidir se foi intencional.
- **Não use quando** a figura é descartável (rascunho em caderno, prévia de conversa): o custo do portão não se paga.
- **Não use quando** o problema é o conteúdo do gráfico (qual variável no eixo, qual escala): isso é de domínio, não de reprodutibilidade.

## 2. Entradas / pré-requisitos

- O script gerador e um comando de geração que já funcionou — se o comando não existe, escreva-o antes de qualquer outra coisa.
- O **arquivo versionado** com hash, bytes, dimensão e `dpi` registrados; sem baseline não há como distinguir queda de estado inicial.
- O interpretador do projeto com a biblioteca de plot já instalada. Confirme com `--version` e import; **não** instale nada para "resolver" enquanto não souber qual interpretador é o certo.
- `Pillow` instalado nesse mesmo interpretador — o portão lê dimensão e metadados com `Image.open`. `compare` (ImageMagick) é opcional, só para o teste de pixel.
- Um diretório gravável para cache e para os candidatos (`MPLCONFIGDIR`, saída temporária).
- Se faltar o baseline, crie-o na primeira execução a partir do arquivo que está no repositório — não a partir de uma geração nova.

## 3. O contrato de saída: quem escreve o arquivo

- **O caminho de geração termina em `savefig`, nunca em `show()`.** Script que termina em `show()` sem `savefig` não grava nada: com display abre janela e ninguém olha; headless emite `UserWarning: FigureCanvasAgg is non-interactive` e a sessão fica sem arquivo — o portão de hash acaba comparando o versionado com ele mesmo e dá verde. Foi o defeito número um do caso de origem.
- **Monkeypatch de `show` serve para verificar script legado, não como caminho oficial.** Substituir `plt.show = lambda: savefig(...)` por fora prova a reprodução, mas quem rodar o script como está escrito não produz nada. O wrapper é diagnóstico; a correção mora no script.
- **Backend headless explícito:** `MPLBACKEND=Agg`. Em máquina sem display o padrão já é Agg, mas exportar evita o pior caso — máquina com display escolhe backend interativo e o resultado passa a depender de quem está logado.
- **Cache/configuração em diretório gravável:** `MPLCONFIGDIR=<dir de trabalho>`. Cache em `$HOME` dentro de ambiente com sistema de arquivos somente leitura falha com cara de permissão negada e a mensagem não aponta o cache.
- **Destino explícito, nunca o diretório corrente implícito.** Gravar em `cwd` cria um segundo "oficial" com nome diferente do versionado.
- **Para o portão da seção 8, o gerador recebe o destino por `--saida <caminho>`.** O portão gera dois candidatos em diretório temporário sem tocar no versionado; gerador que só grava no caminho fixo obriga a sobrescrever o baseline — o anti-padrão 2.
- **Nenhum erro de geração pode sair com 0.** Arquivo ausente, diretório inexistente, biblioteca faltando: mensagem e código diferente de zero. Sem isso, "gerou" e "falhou" ficam idênticos.

## 4. Tudo que entra no pixel

- **Dimensão e `dpi` são um número só, declarado em um lugar.** Fixe `figsize` × `dpi` e derive a resolução esperada (`largura_px = figsize[0] * dpi`). No caso de origem o dpi do artefato divergia do que o documento prometia — a figura "nova" saiu maior e ninguém ligou o tamanho à mudança de dpi.
- **`bbox_inches='tight'` é fonte de variação:** o recorte depende da extensão do texto renderizado, que depende da fonte. Ou não use, ou fixe `pad_inches` e trate a dimensão como parte do baseline.
- **Seed explícito no ponto que consome aleatoriedade** — jitter, amostragem, layout dirigido por força. Seed global definida em outro arquivo não protege esta figura: passe o gerador (`RandomState(seed)`, `default_rng(seed)`) para quem desenha.
- **`PYTHONHASHSEED` fixo** quando a ordem de iteração de `set`/`dict` decide ordem de camadas, cores ou categorias.
- **Locale fixo, de preferência `LC_ALL=C.UTF-8`.** A biblioteca de plot só aplica locale ao texto dos ticks com `axes.formatter.use_locale=True` (ou em ticks de data, via `strftime`); sem a opção, vale o formato embutido e o locale da máquina não entra. Ligada, separador decimal e de milhar mudam os ticks — e texto diferente é pixel diferente.
- **Fonte declarada e disponível.** Fonte ausente cai em fallback silencioso; glifo faltando vira caixa vazia sem erro. Confira a família resolvida e trate warning de glifo como falha.
- **`rcParams` no script** (`figure.dpi`, `savefig.dpi`, `font.size`, `axes.grid`): o arquivo de configuração do usuário entra no render e o artefato deixa de ser do repositório.
- **Comprimento dos arrays de dados igual entre si.** Rótulos, série A e série B com tamanhos diferentes não levantam erro — desenham polígono fechado no lugar errado. Um eixo novo atualiza os três.

## 5. Baseline de ambiente

- **Registre o triplo do qual o render depende:** interpretador + versões das bibliotecas + comando completo. Registro incompleto é o que transforma "reproduz" em "reproduz na minha máquina".
- **Biblioteca de plot atualizada muda o arquivo mesmo com pixel idêntico.** O PNG padrão carrega metadado com o nome/versão do gerador; leia-o (`Image.open(p).info`) antes de acusar os dados.
- **Ficha do baseline no repositório, com data** (seção 8). Número redescoberto a cada sessão é número perdido.
- **Se o hash só reproduz em uma máquina, o artefato não é reproduzível.** Registre a limitação em vez de escondê-la: outra pessoa vai recomputar isso em outro container.

## 6. O hash como portão — quatro testes, nesta ordem

- **Teste 0, determinismo: gere duas vezes em caminhos distintos e compare.** Hashes iguais ou nada abaixo vale. Sem isso, toda divergência vira "mudou" e nenhuma é investigada.
- **Teste 1, identidade: `sha256sum` do candidato contra o do versionado.** Diferente manda investigar; igual prova que o pipeline reproduz *aquele* arquivo, e nada além disso.
- **Teste 2, tamanho e dimensão: `stat -c %s` e o cabeçalho** (`file <png>` ou `Image.open(...).size`/`.info['dpi']`) contra o baseline. Dimensão diferente derruba o hash por motivo burro (dpi, bbox) e é o primeiro suspeito.
- **Teste 3, pixel: quando o hash mudou e não se sabe se foi metadado.** Compare as duas imagens (`compare -metric AE a.png b.png null:` ou diferença via Pillow) e leia `info` dos dois lados. Pixel idêntico + hash diferente = metadado ou versão de biblioteca; pixel diferente = parâmetro ou conteúdo.
- **Apague o candidato antes de gerar, exija arquivo não vazio depois e confira no mesmo comando** quando o destino for temporário: o diretório pode ser limpo entre chamadas, e tanto o arquivo que sumiu quanto o candidato obsoleto deixado no mesmo caminho fazem o `sha256sum` medir bytes que o gerador não escreveu.
- **Portão aprovado exige os três juntos:** duas execuções idênticas, hash igual e dimensão igual. Um deles sozinho não é prova.

## 7. Inspeção visual — o que o hash não valida

- **Hash igual não valida semântica.** Trocar um rótulo, corrigir uma nota ou apagar um eixo e regerar deixa o pipeline verde: o versionado passou a ser o novo e a comparação continua batendo. O portão prova reprodutibilidade, não correção.
- **Abra a imagem gerada, em resolução nativa, e leia contra a fonte:** número de eixos/rótulos/séries, valores, unidade, faixa de escala, legenda, título.
- **Contagem de elementos é verificável por código.** Divergência entre o documento e a figura é o erro mais frequente dessa família: o texto anunciava um número de eixos que o script não desenhava, e os dois lados ficaram anos sem se encontrar.
- **Procure os quatro defeitos que o hash nunca acusa:** texto cortado na borda, legenda sobrepondo curva, escala invertida ou ambígua, fonte ilegível no tamanho final de uso. O mesmo PNG legível em 300 mm fica ilegível em 80 mm.
- **Se a figura vai para PDF ou slide, a inspeção da página é de `qa-compilacao-latex`.** Aqui se inspeciona o binário.
- **Registre o que foi inspecionado** (data, versão do binário, o que foi conferido). "Olhei" sem registro é indistinguível de "não olhei" — `registro-de-execucao` é a skill irmã para isso.

## 8. Template — ficha do artefato e portão executável

```markdown
## Ficha — <figura> · atualizada em AAAA-MM-DD
- Gerado por: <gerador> + <interpretador> <X.Y.Z>
- Instalações que entram no pixel: <lib de plot> <A.B.C> · <lib numérica> <A.B.C> · <lib de imagem> <A.B.C>
- Parâmetros: figsize=<w,h> · dpi=<N> · <LARGURA>x<ALTURA> px · bbox=<tight|none> · fonte=<família> · seed=<N> · use_locale=<True|False>
- Binário: sha256=<...> · <N> bytes · PNG <bits> RGBA · dpi embutido=<N>
- Comando: <comando completo e copiável — MPLBACKEND, MPLCONFIGDIR, LC_ALL, PYTHONHASHSEED, --saida>
- Inspeção visual: AAAA-MM-DD · <N> eixos · <o que foi conferido>
```

```bash
#!/usr/bin/env bash
# portão de <figura>: duas gerações, hash estável, dimensão e hash contra o versionado
set -euo pipefail
ART="<figura>.png"; SCRIPT="<gerador>.py"; PY="<interpretador do projeto>"
CACHE="<dir de cache gravável>"; A="${TMPDIR:-/tmp}/cand_a.png"; B="${TMPDIR:-/tmp}/cand_b.png"
EXP_SHA="<sha256 versionado>"; EXP_DIM="<LARGURAxALTURA>"; EXP_BYTES="<N>"  # da ficha (seção 8)

gerar() {   # $1 = destino; dpi, fonte, seed e rcParams ficam no script e na ficha
  MPLBACKEND=Agg MPLCONFIGDIR="$CACHE" LC_ALL=C.UTF-8 PYTHONHASHSEED=0 \
    "$PY" "$SCRIPT" --saida "$1"
}
sha_of()  { sha256sum "$1" | cut -d' ' -f1; }
bytes_of(){ stat -c %s "$1"; }
dim_of()  { "$PY" -c "import sys; from PIL import Image; i=Image.open(sys.argv[1]); print(f'{i.width}x{i.height}')" "$1"; }
info_of() { "$PY" -c "import sys; from PIL import Image; print(Image.open(sys.argv[1]).info)" "$1"; }

rm -f "$A" "$B"   # candidato de execução anterior no mesmo caminho faria o portão medir arquivo velho
gerar "$A"; gerar "$B"
for f in "$A" "$B"; do   # gerador que sai 0 sem gravar não pode render "reproduz"
  [ -s "$f" ] || { echo "GERAÇÃO NÃO GRAVOU: $f ausente ou vazio — suspeite de show() sem savefig" >&2; exit 5; }
done
[ "$(sha_of "$A")" = "$(sha_of "$B")" ] || { echo "NÃO DETERMINÍSTICO: duas gerações divergem" >&2; exit 2; }

DIM="$(dim_of "$A")"; SHA="$(sha_of "$A")"; BYTES="$(bytes_of "$A")"
echo "dim=$DIM (esperado $EXP_DIM)  bytes=$BYTES  sha=$SHA"
[ "$DIM" = "$EXP_DIM" ] || { echo "DIMENSÃO DIVERGENTE: suspeite de dpi/bbox" >&2; exit 3; }
[ "$BYTES" = "$EXP_BYTES" ] || echo "AVISO: bytes diferem da ficha — suspeite de metadado antes dos dados" >&2
if [ "$SHA" != "$EXP_SHA" ]; then
  echo "HASH DIVERGENTE — compare pixel e leia os metadados antes de sobrescrever" >&2
  info_of "$A"; info_of "$ART"; exit 4
fi
echo "reproduz o versionado; falta a inspeção visual da seção 7"
```

## 9. Anti-padrões — o que já custou tempo

1. **Tratar "rodou sem erro" como "gerou o artefato".** A sessão fica sem arquivo, o portão compara o versionado com ele mesmo e o verde não significa nada — foi assim que um `show()` sem `savefig` atravessou versões.
2. **Sobrescrever o binário versionado antes de comparar.** Perde-se o único estado conhecido bom e a regressão vira o novo baseline, em silêncio: binário não entra em diff legível, então ninguém revisa a mudança.
3. **Portão de hash com um único `sha256sum` do arquivo recém-gerado.** Gerador não determinístico passa como estável; o ruído se acumula até que toda divergência seja ignorada.
4. **Concluir "os dados mudaram" porque o hash mudou.** Caça-se erro no CSV enquanto a causa é bump de biblioteca ou metadado — metadado diferente muda o hash com pixel idêntico.
5. **Manter dpi e dimensão documentados no texto e no código.** Divergem no primeiro ajuste, e o artefato passa a ter tamanho diferente do que o documento promete.
6. **Instalar dependência em ambiente virtual com `pip` quebrado, ou rodar com o interpretador do sistema.** A falha de import é lida como "falta instalar", mexe-se no ambiente errado, e o hash passa a depender de um estado que ninguém registrou.
7. **Inspecionar visualmente por amostragem ("parece ok") e por último.** Rótulo trocado, eixo faltando e escala errada não derrubam hash: só a leitura contra a fonte acha.
8. **Declarar determinismo a partir de uma máquina só.** Figura que não reproduz em outro container é declarada reproduzível, e o defeito aparece justamente quando alguém precisa recomputá-la.

## 10. Antes de declarar pronto

1. `grep -n 'show()' <gerador>` sai vazio ou aponta só para um `savefig` no mesmo caminho — a geração escreve o arquivo.
2. Duas execuções em destinos diferentes produzem `sha256sum` idênticos; os dois valores estão anotados.
3. `file <saida>.png` e `Image.open(...).size`/`.info['dpi']` batem com a dimensão e o dpi da ficha.
4. `sha256sum` e `stat -c %s` do candidato batem com o versionado, ou a divergência está classificada (metadado | parâmetro | conteúdo) com a evidência que a sustenta.
5. `Image.open(...).info` lido nos dois lados quando o hash divergiu e o pixel é o mesmo — versão de biblioteca registrada na ficha.
6. Contagem de eixos/rótulos/séries no artefato igual à do documento e à dos dados.
7. A imagem foi aberta em resolução nativa e os quatro defeitos de layout da seção 7 foram procurados um por um.
8. Ficha da seção 8 preenchida e datada: hash, bytes, dimensão, dpi, versões e comando completo.
9. `git status --porcelain` mostra o binário alterado **apenas** quando a alteração é intencional; caso contrário, foi restaurado do versionado.
10. Nenhuma variável implícita: backend, cache, locale, seed e `PYTHONHASHSEED` aparecem no comando registrado.
