# Simulador MINSA — TMDT 2ª Classe

Simulador de exame para a preparação ao Concurso Público do Ministério da Saúde de Angola — Técnico Médio de Diagnóstico e Terapêutica de 2ª Classe.

Aplicação web estática de ficheiro único (`index.html`), sem dependências, sem backend e sem necessidade de ligação à internet depois de carregada.

## Publicar no Cloudflare Pages

1. Faça o `push` deste repositório para o GitHub.
2. Na Cloudflare, vá a **Workers & Pages → Create → Pages → Connect to Git** e escolha este repositório.
3. Deixe o **Build command** vazio e o **Build output directory** como `/`.
4. Clique em **Save and Deploy**.

Qualquer novo `push` para o `main` publica automaticamente uma nova versão.

## Desenvolvimento local

Basta abrir o `index.html` diretamente no navegador — não é necessário nenhum servidor.
