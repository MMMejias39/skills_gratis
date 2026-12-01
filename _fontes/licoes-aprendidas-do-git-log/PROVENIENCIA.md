# Proveniência — `licoes-aprendidas-do-git-log`

- **Origem:** prática de registro histórico de dois projetos privados de
  pesquisa e engenharia — (a) um projeto de documentação técnica com software
  associado que mantinha um changelog por bloco de trabalho, com origem,
  verificação e commit, mais notas de sessão; (b) um repositório de pesquisa em
  aceleração de hardware sem CUDA que mantinha um arquivo de resultados
  negativos com as tentativas descartadas, os erros de medição e os limites de
  hardware encontrados. A isso somou-se o onboarding de domínio desses
  repositórios, cujas armadilhas giravam em torno de documentos de estado
  defasados.
- **Generalizada em:** 2026-11-30.
- **O que foi retirado na generalização:** nomes de projeto, de repositório e de
  arquivos internos; caminhos absolutos; hashes reais de commit e de tag;
  identificadores internos de bloco; números de verificação originais (contagem
  de páginas, de testes, de overfulls, de GFLOP/s, de joules); nomes de
  fabricantes, placas e drivers; nomes de pessoas e de fornecedores; endereços e
  credenciais.
- **O que foi acrescentado aqui:** as seções "Use quando / Não use quando" e
  "Entradas / pré-requisitos"; a regra de datação da evidência e a de comparação
  no mesmo momento/ambiente, transportadas do registro de erros de medição para o
  contexto de leitura de histórico; a seção de fronteira de permissão (não
  reescrever a história); o template literal da entrada do registro; o checklist
  final com comandos `git` verificáveis; e o mapa N:M entre bloco de trabalho e
  commit, que nos documentos de origem estava apenas implícito.
- **Risco de desatualização:** baixo para o método, que não depende de versão de
  ferramenta — os comandos citados (`git log --format`, `git rev-list`,
  `git reflog`, `git cat-file`, `git show -w`) são estáveis há mais de uma
  década. Médio para duas premissas de contexto: (i) a existência de um registro
  histórico já publicado que valha retificar; (ii) um fluxo em que commit, push e
  tag são estados separados. Em repositório com squash-merge obrigatório ou
  histórico espelhado, as seções 3 e 5 precisam de ajuste — a ressalva de
  histórico linearizado já está na seção 2, mas as fórmulas de contagem deixam de
  valer.
