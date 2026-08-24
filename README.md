# Video Automation — Site Institucional

Site institucional estático do projeto **Video Automation**, usado como presença oficial do
aplicativo durante o processo de cadastro e testes no **TikTok for Developers**.

## Sobre o projeto

Video Automation é um projeto **experimental**, atualmente em fase de desenvolvimento, testes e
validação técnica. A plataforma explora um pipeline de automação para geração de vídeos curtos com
IA, processamento, organização em fila e, futuramente, publicação automatizada em redes sociais —
inicialmente o TikTok.

Este site **não** apresenta o projeto como um produto comercial consolidado. Em vez disso, comunica
de forma transparente e profissional que se trata de um projeto em desenvolvimento ativo, cujas
funcionalidades e integrações podem mudar.

## Status atual

| Aspecto | Status |
|---|---|
| Estágio geral | Experimental |
| Pipeline (geração/processamento/fila) | Em desenvolvimento |
| Integração com TikTok | Em testes técnicos |
| Backend / login | Não existe (site 100% estático) |

## Estrutura do projeto

```text
video-automation-site/
├── index.html          → Página inicial (Home)
├── terms.html           → Termos de Serviço
├── privacy.html         → Política de Privacidade
├── css/
│   └── style.css        → Estilos compartilhados por todas as páginas
├── assets/
│   └── favicon.png       → Ícone do site (512×512, também usado como apple-touch-icon)
└── README.md            → Este arquivo
```

Todas as páginas usam **links relativos** (`./index.html`, `./terms.html`, `./privacy.html`),
então o site funciona corretamente tanto na raiz de um domínio quanto em um subcaminho do GitHub
Pages (ex: `usuario.github.io/video-automation-site/`).

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público ou privado, mas o GitHub Pages gratuito
   exige repositório público, a menos que você tenha GitHub Pro/Team/Enterprise).
2. Copie todo o conteúdo desta pasta (`video-automation-site/`) para a raiz do repositório —
   ou seja, `index.html` deve ficar direto na raiz do repo, não dentro de uma subpasta.
3. Faça commit e push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Video Automation site"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/video-automation-site.git
   git push -u origin main
   ```
4. No GitHub, vá em **Settings → Pages**.
5. Em **Source**, selecione a branch `main` e a pasta `/ (root)`.
6. Clique em **Save**.
7. Aguarde 1–2 minutos. O GitHub vai mostrar a URL pública, algo como:
   ```text
   https://SEU-USUARIO.github.io/video-automation-site/
   ```

## Como verificar que Terms e Privacy estão acessíveis publicamente

Depois que o GitHub Pages publicar o site, acesse diretamente:

```text
https://SEU-USUARIO.github.io/video-automation-site/terms.html
https://SEU-USUARIO.github.io/video-automation-site/privacy.html
```

Ambas devem carregar normalmente, sem exigir login, sem erro 404. Se aparecer 404:
- confirme que os arquivos `terms.html` e `privacy.html` estão na **raiz** do repositório (não
  dentro de uma subpasta como `/video-automation-site/video-automation-site/`);
- confirme em **Settings → Pages** que o source está apontando para a branch e pasta corretas;
- espere alguns minutos — o GitHub Pages pode levar um pouco para propagar após o primeiro deploy.

Você também pode testar localmente antes de publicar, abrindo o arquivo `index.html` direto no
navegador (duplo clique) — como o site não depende de backend, tudo deve funcionar offline também.

## Como configurar um domínio personalizado (opcional, para depois)

1. No repositório, crie um arquivo chamado `CNAME` na raiz, contendo apenas o domínio desejado,
   por exemplo:
   ```text
   videoautomation.seudominio.com
   ```
2. No provedor de DNS do seu domínio, crie um registro `CNAME` apontando esse subdomínio para
   `SEU-USUARIO.github.io`.
3. Em **Settings → Pages → Custom domain**, insira o mesmo domínio e salve.
4. Aguarde a propagação de DNS (pode levar de minutos a algumas horas) e ative **Enforce HTTPS**
   quando a opção estiver disponível.

## Onde alterar o Termos de Serviço

Edite o arquivo `terms.html`. Cada seção é um bloco `<h2>` + parágrafos/listas dentro de
`<section class="legal-body">`. Para adicionar uma nova seção, copie a estrutura de um `<h2>` já
existente e ajuste o texto — o estilo é aplicado automaticamente pelo `style.css`.

## Onde alterar a Política de Privacidade

Edite o arquivo `privacy.html`, seguindo a mesma estrutura de seções do `terms.html`.

## Como atualizar o aviso de projeto experimental

O aviso "Experimental Project Notice" aparece em três lugares:
- `index.html`, dentro da seção `#experimental-development` (bloco `<div class="callout">`);
- `terms.html`, logo após a seção "Experimental Status";
- `privacy.html`, logo antes da seção "Contact".

Para atualizar o texto do aviso, edite o conteúdo dentro de `<div class="callout"><h3>Experimental
Project Notice</h3><p>...</p></div>` em cada um desses três arquivos — o texto deve ser mantido
consistente entre eles.

A frase curta usada na Home ("Experimental Project — Video Automation is currently under
development and testing...") fica na seção `.hero`, dentro de `<p class="notice-line">`.

## Notas de design

- Tipografia: **Space Grotesk** (títulos/display) + **Inter** (corpo de texto) + **JetBrains Mono**
  (labels de status e do pipeline), carregadas via Google Fonts.
- Paleta: azul profundo (`#0a0e2a`), azul elétrico (`#4c8dff`), violeta (`#7c3aed`), branco/neutros.
- O elemento de assinatura visual é o diagrama de pipeline na home (Generate → Process → Queue →
  Publish), com uma animação sutil de fluxo que respeita `prefers-reduced-motion`.
- Nenhum logotipo do TikTok ou de terceiros é usado — apenas texto e um selo neutro de status.
