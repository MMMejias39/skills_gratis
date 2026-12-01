---
name: launcher-appimage-linux
description: Método para escrever o launcher de um AppImage no Linux — extração idempotente do AppDir, LD_LIBRARY_PATH, locale, workaround GLX em GPU híbrida, exec e diagnóstico de falha silenciosa. Carregar ANTES de escrever ou revisar o script que inicia um aplicativo distribuído como AppImage, ou antes de diagnosticar um AppImage que abre e fecha sem mensagem.
---

# Launcher de AppImage no Linux, com ambiente reconstruído

Revisado em: 2026-11-30

AppImage entrega o aplicativo já com o próprio runtime, e o caminho mais curto — executar o `.AppImage` ou o `AppRun` — funciona em parte das máquinas. Nas outras, o app **abre e fecha sem mensagem**: locale regional trocado, biblioteca carregada só em tempo de execução, driver GLX recusando o contexto em GPU híbrida. Estas regras vêm de launchers que passaram por esses três modos de falha e por uma extração que duplicou centenas de megabytes por um `mv` com destino ocupado.

**Escopo negativo:** esta skill cobre o *launcher* — extrair, montar ambiente, executar e diagnosticar. Empacotar o AppImage, compilar o aplicativo e integrar com a loja de aplicativos do sistema ficam fora. Para escrever a instalação e a tabela de sintomas desse launcher em README, carregue `readme-de-ferramenta` em seguida.

## 1. Use quando / Não use quando

- **Use quando** for escrever ou revisar o script que inicia um app distribuído só como AppImage.
- **Use quando** um AppImage abrir e fechar sem mensagem, ou abrir com a interface e o idioma errados.
- **Não use** quando o app já tem pacote nativo (`deb`, `rpm`, Flatpak): ali o problema é de empacotamento, não de launcher.
- **Não use** para gerar o próprio AppImage; esta skill só consome o pacote pronto.

## 2. Entradas / pré-requisitos

- O AppImage de origem com permissão de execução e o hash registrado (`sha256sum`) — sem hash não se sabe qual versão está no disco.
- Linux x86_64 com `readlink`, `locale`, `timeout`, `strings`, `stat`, `chmod`; Bash ≥ 4.
- O **locale alvo instalado** (`locale -a | grep -i '^xx_XX'`); sem ele, o launcher precisa de fallback declarado, não de silêncio.
- A arquitetura de GPU: `ls /sys/class/drm/card*/device/{vendor,boot_vga}` — o workaround GLX depende de haver mais de uma GPU e de qual delas inicializa o vídeo.
- Se faltar alguma entrada, registre como pendência e não declare o launcher pronto.

## 3. Extração idempotente do AppDir

- **Extraia para um destino versionado e explícito** (`<App>-<versão>.AppDir`), nunca para o diretório corrente sem controle: o AppImage cria `squashfs-root` onde for chamado.
- **Afaste o destino antigo antes do `mv`.** `mv squashfs-root <AppDir>` com destino existente move a origem **para dentro** dele, aninhando uma cópia inteira — já custou centenas de megabytes e horas de diagnóstico que pareciam corrupção do pacote.
- **Confira a estrutura depois de mover**, não o comando: `AppRun`, `bin/` e `usr/` na raiz do AppDir.
- **Extração não exige FUSE; execução direta exige.** Em máquina sem FUSE, extrair (`--appimage-extract`) e rodar o binário é justamente o motivo de o launcher trabalhar sobre AppDir extraído.
- **Rode a extração duas vezes e exija no-op na segunda.** Launcher que reextrai a cada execução soma minutos ao startup e apaga patch local sem avisar.

## 4. Ambiente: bibliotecas e locale

- **`LD_LIBRARY_PATH` recebe o AppDir na frente e preserva o herdado:** `"$APP_DIR/bin:$APP_DIR/usr/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"`. Sobrescrever quebra driver e plugin que o usuário instalou para o sistema inteiro.
- **Não confie no ambiente do `AppRun`.** Esse entrypoint costuma fixar `LC_ALL=C`; sob C o app escolhe uma variante regional que não está instalada e encerra sem mensagem. Defina o locale no launcher e trate o `AppRun` como detalhe interno do pacote.
- **Só exporte o locale depois de confirmar que existe.** Sem a checagem, `LC_ALL` aponta para um locale ausente e o processo cai em C em silêncio — o sintoma original volta com a mesma cara.
- **Compare locale por prefixo, não por igualdade.** `locale -a` lista `xx_XX.utf8` e `LC_ALL` espera `xx_XX.UTF-8`: comparação exata nunca casa e o fallback silencioso entra em cena.
- **Preserve `DISPLAY` e `WAYLAND_DISPLAY`.** O launcher não escolhe servidor gráfico; se precisar, exponha uma variável de override documentada.
- **Escreva o ambiente em um lugar só e na mesma ordem.** Duas listas de variáveis (script e binário compilado) divergem na primeira manutenção.

## 5. GPU híbrida: o workaround GLX

- **Defina `__GLX_VENDOR_LIBRARY_NAME` apenas quando o usuário não definiu.** Teste a presença: `[ -z "${__GLX_VENDOR_LIBRARY_NAME+x}" ]` no shell, `var_os(...).is_none()` no binário. Sobrescrever sempre desfaz o `prime-run` e o offload que a pessoa escolheu.
- **O workaround existe para um crash específico (contexto GLX inválido), não é configuração geral.** Aplique só quando houver duas GPUs e o driver da que inicializa o vídeo for o problemático; em GPU única, não toque na variável.
- **Registre no código por que a linha existe.** Sem o comentário, alguém remove o workaround "obsoleto" na próxima limpeza e o crash volta.
- **O teste que prova o workaround é o AppDir falso** (seção 10, passo 5): ele mostra qual valor saiu e que a escolha do usuário foi preservada.

## 6. `exec`, e o binário ao lado do AppDir

- **Termine em `exec`, não em spawn.** Sinais, saída e PID passam a ser os do app; com spawn, fechar o terminal não fecha o app e o código de saída do launcher não diz nada sobre a falha real.
- **Nenhum caminho de erro pode sair com 0.** AppDir ausente, binário faltando ou sem permissão: mensagem em stderr com prefixo do launcher e `exit 1`. Falha muda é a pior categoria de defeito deste tipo de script.
- **Resolva o AppDir a partir do executável**, não do diretório de trabalho: `readlink -f -- "${BASH_SOURCE[0]}"` no shell, `current_exe().parent()` no binário.
- **Mantenha o binário ao lado do AppDir.** Copiá-lo para um diretório do `PATH` quebra a resolução relativa e produz "binário não encontrado"; instale o `.desktop` apontando para o caminho absoluto do launcher, não para o binário solto.
- **Uma única fonte de verdade para a versão do AppDir.** Caminho compilado como constante envelhece: o AppDir novo está no disco, o binário procura o antigo e o teste "passa" sem o fix. Confirme com `strings <binário> | grep -o '<App>-[0-9.]*\.AppDir'`.

## 7. Diagnóstico de falha silenciosa

- **Separe "saiu" de "travou":** `timeout 10 ./<launcher>; echo $?`. Como o launcher termina em `exec`, 124 é travamento, 0 é o app, qualquer outro código é falha antes do app.
- **Reproduza o ambiente e rode o binário do AppDir direto**, capturando stderr — é o único jeito de ver a mensagem que o `AppRun` engole.
- **`LD_DEBUG=libs`** mostra qual biblioteca o processo carrega e de onde; biblioteca ausente em app que usa `dlopen` não aparece na inicialização e vira janela preta.
- **Meça o locale efetivo** com `locale` dentro do ambiente montado, não com o valor que o launcher pretendia definir.
- **Arquivo também falha:** `stat -c %a <AppDir>` = `700` deixa o AppDir executável só pelo dono, e a cópia para outro perfil ou serviço falha — `chmod -R a+rX <AppDir>`.
- **Não instale o `.desktop` que vem dentro do AppDir:** ele aponta para o `AppRun` e reintroduz o ambiente errado.

## 8. Template

```bash
#!/usr/bin/env bash
# launcher de <App> <versão> — extração conferida, ambiente montado, exec no fim
set -euo pipefail

APP="<AppName>"; VER="<x.y.z>"; LOG_PREFIX="<app>-launcher"
LOCALE_ALVO="<xx_XX.UTF-8>"
ROOT="$(dirname "$(readlink -f -- "${BASH_SOURCE[0]}")")"
APP_DIR="$ROOT/${APP}-${VER}.AppDir"

die() { printf '%s: %s\n' "$LOG_PREFIX" "$*" >&2; exit 1; }

# 1) extração idempotente: só extrai se o AppDir não estiver íntegro
if [ ! -x "$APP_DIR/bin/$APP" ]; then
  [ -x "$ROOT/${APP}.AppImage" ] || die "AppImage ausente ou sem permissão: $ROOT/${APP}.AppImage"
  if [ -e "$ROOT/squashfs-root" ]; then mv -- "$ROOT/squashfs-root" "$ROOT/squashfs-root.bak.$$"; fi
  ( cd "$ROOT" && "./${APP}.AppImage" --appimage-extract >/dev/null ) || die "extração falhou"
  if [ -e "$APP_DIR" ]; then mv -- "$APP_DIR" "${APP_DIR}.bak.$$"; fi
  mv -- "$ROOT/squashfs-root" "$APP_DIR"
  chmod -R a+rX -- "$APP_DIR"
fi
[ -d "$APP_DIR/bin" ] && [ -d "$APP_DIR/usr" ] || die "AppDir incompleto: $APP_DIR"

# 2) locale: só exporta se existir; senão avisa e segue com o herdado
if locale -a 2>/dev/null | grep -qi "^${LOCALE_ALVO%%.*}\."; then
  export LC_ALL="$LOCALE_ALVO"
else
  printf '%s: locale %s ausente, seguindo com o herdado\n' "$LOG_PREFIX" "$LOCALE_ALVO" >&2
fi

# 3) bibliotecas do AppDir na frente, herdado preservado
export LD_LIBRARY_PATH="$APP_DIR/bin:$APP_DIR/usr/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

# 4) GPU híbrida: respeita escolha do usuário; workaround por <motivo medido>
if [ -z "${__GLX_VENDOR_LIBRARY_NAME+x}" ]; then export __GLX_VENDOR_LIBRARY_NAME="<mesa|nvidia>"; fi

# 5) DISPLAY e WAYLAND_DISPLAY: herdados, intocados

TARGET="$APP_DIR/bin/$APP"
[ -x "$TARGET" ] || die "binário não encontrado ou não executável: $TARGET"
exec "$TARGET" "$@"   # sinais, stdout e PID passam a ser os do app
```

## 9. Anti-padrões — o que já custou tempo

1. **Rodar o `AppRun` ou o `.AppImage` direto "porque é o entrypoint oficial".** Herda `LC_ALL=C`, o app escolhe o idioma errado e sai sem mensagem; o launcher inteiro perde a razão de existir.
2. **`mv squashfs-root` sobre destino existente.** Aninha uma cópia completa e o sintoma seguinte parece pacote corrompido, não comando errado.
3. **Sobrescrever `__GLX_VENDOR_LIBRARY_NAME` sempre.** Desfaz offload e `prime-run` de quem tem GPU híbrida; a pessoa conclui que o launcher piorou o driver.
4. **Spawn e saída imediata do launcher.** Código de saída 0 com o app morto logo depois: nenhum log, nenhum diagnóstico, nenhum culpado.
5. **Copiar o binário para um diretório do `PATH`.** A resolução relativa falha com "binário não encontrado" e a instalação parece quebrada para sempre.
6. **Constante compilada com a versão do AppDir sem conferir com `strings`.** Testa a versão antiga e declara o fix pronto — o defeito mais caro desta lista, porque o teste dá verde.
7. **Definir locale sem checar existência, ou comparando com igualdade exata.** Cai em C em silêncio e o sintoma original volta com outra data.
8. **Validar só abrindo a GUI.** O launcher bloqueia a sessão e uma falha de 50 ms vira "demora para abrir".

## 10. Antes de declarar pronto

1. `bash -n <launcher>` sai 0 e `shellcheck <launcher>` não traz erro novo.
2. `grep -nE '"/[A-Za-z]' <launcher>` sai vazio — nenhum caminho absoluto escrito à mão no script.
3. `strings <binário> | grep -o '<App>-[0-9.]*\.AppDir'` imprime a versão que está no disco.
4. `stat -c %a <AppDir>` permite leitura/execução além do dono (sem `700` na raiz e em `bin/`).
5. AppDir falso em `$(mktemp -d)` com stub em `bin/<App>` e `timeout 10 ./<launcher> --foo`: imprime `LC_ALL` pretendido, `LD_LIBRARY_PATH` com o AppDir na frente e o valor de GLX.
6. `__GLX_VENDOR_LIBRARY_NAME=nvidia` no ambiente, repetindo o passo 5: o stub reporta `nvidia`, não o valor do launcher.
7. Apagar `bin/<App>` do AppDir falso e repetir: exit 1 com mensagem em stderr prefixada.
8. Repetir a extração: o segundo `mv`/`--appimage-extract` não roda e a data de modificação do AppDir não muda.
9. `timeout 30 ./<launcher>` com o app real: anote o código obtido (0 ou 124) como o comportamento esperado.
10. No `.desktop` instalado, `grep -n '^Exec=' <arquivo>.desktop` aponta para o launcher, nunca para `AppRun`.
