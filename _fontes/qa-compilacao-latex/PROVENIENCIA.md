# Proveniência — `qa-compilacao-latex`

- **Origem:** convenções de QA de compilação LaTeX documentadas ao longo de sessões de trabalho num projeto privado de documentação técnica (livro/coleção em LaTeX com implementações de referência em código).
- **Generalizada em:** 2026-11-29.
- **Revisada em:** 2026-11-30, contra o `MODELO_SKILL.md` (frontmatter, seções obrigatórias, checklist executável e proveniência). Nesta revisão, a busca de acento no log passou de `grep -a` para `iconv` guiado por `file -i` — `-a` só força modo texto e não converte codificação.
- **Ampliada em 2026-11-29:** recebeu a seção 9, *Artefato entregue — verificação exaustiva (qualquer formato)*, que estava dentro de `redacao-tecnica`. A mudança corrige escopo: essas regras tratam do que é **entregue** (PDF, apresentação, página exportada), não de como se escreve — e é aqui que a inspeção de render já morava, então deixaram de existir duas versões da mesma verificação.
- **Risco de desatualização:** médio — depende de ferramentas (`pdftoppm`, `iconv`, `file`, extração de texto) e de comportamento de versão da distribuição TeX.
