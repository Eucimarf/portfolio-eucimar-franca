# Portfólio Executivo — Eucimar França

Landing page de portfólio profissional voltada para captação de recursos, elaboração de projetos sociais/educacionais e gestão de impacto (Sertãozinho/SP e região).

## Identidade Visual
- **Cor principal:** Azul-Petróleo Profundo (`#0F4C5C` / `#0B3B48`)
- **Destaque:** Ouro Metálico (`#D4AF37` / `#E3B23C`)
- **Fundo:** Off-White Editorial (`#F8F9FA`)

## Estrutura de Arquivos
- `index.html` — Landing page executiva responsiva, com filtros de projetos, modal de detalhes, personalização e WhatsApp.
- `vercel.json` — Configuração de cache para ativos e URLs limpas no Vercel.
- `assets/` — Fotos da capa e em ação, além das imagens dos projetos usadas na página.

## Como publicar no GitHub + Vercel
1. Envie o repositório completo para o GitHub.
2. No Vercel, clique em **Add New → Project** e importe o repositório.
3. Em **Root Directory**, selecione `portfolio-eucimar-franca` — a pasta que contém `index.html`, `vercel.json` e `assets/`.
4. Use o preset **Other**, sem comando de build e sem diretório de saída, e clique em **Deploy**. O HTML e as imagens são servidos como arquivos estáticos; não é necessário comando de build.

O `index.html` na raiz do repositório também redireciona para esta pasta caso o projeto seja publicado sem configurar o **Root Directory**. A configuração recomendada acima publica o portfólio diretamente na raiz do domínio.
