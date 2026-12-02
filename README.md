# Thiego Araújo — Cyber Security Portfolio v2

Site estático bilíngue, sem dependências ou build. Abra index.html ou execute `python -m http.server 8000`.

## GitHub Pages
1. Crie um repositório público no GitHub.
2. Extraia o ZIP e envie todos os arquivos da raiz (incluindo .nojekyll).
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Abra o endereço informado pelo GitHub Pages.

## Personalização antes de divulgar
Edite `assets/js/data.js`: preencha profile.email, linkedin, github e resume com seus endereços reais. Adicione PDFs em assets/resume e imagens oficiais em assets/cert-badges. Em cada credencial, use badge, verifyUrl e pdfUrl para apontar para arquivos ou URLs reais. Não publique documentos com dados pessoais desnecessários. Os registros são autodeclarados; confirme datas, nomes, status e vigência antes de divulgar. PCDRA está sem resultado confirmado. Exames Microsoft não são apresentados como certificações ativas. Não há badges oficiais ou currículo fornecidos. O botão de impressão permite salvar o perfil em PDF pelo navegador, não substitui um currículo validado.

Os cases são anonimizados e não incluem métricas de clientes. As notas técnicas são conteúdo editorial do portfólio, não artigos previamente publicados. Não há feed ao vivo ou formulário de envio; links de contato são exibidos quando configurados. Não inclua tokens, segredos, nomes de clientes ou dados de produção.

O site utiliza CSP via meta, conteúdo dinâmico com textContent, filtros, detalhes expansíveis e CSS responsivo. Configure cabeçalhos adicionais se usar hospedagem que os suporte. O sitemap foi omitido até haver URL pública definitiva.
