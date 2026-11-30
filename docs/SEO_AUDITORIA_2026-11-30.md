# Auditoria de SEO · basaxengenharia.com.br · 30/11/2026

Feita pela Grifo junto com a troca de contatos e a instalação do Google Tag Manager.

> **Sobre os dados:** não há Search Console, Analytics ou ferramenta de SEO (Ahrefs ou Semrush) conectada a esta auditoria. Por isso, volume de busca, dificuldade e posição atual são **estimativas qualitativas**, não números medidos. Os testes técnicos (Lighthouse, conferência de páginas e links) foram executados de fato, no build local do site.

## Resumo

O código do site está bem resolvido para SEO. Há páginas de serviço próprias, nos mesmos endereços do WordPress antigo, além de dados estruturados, sitemap, canonical e Open Graph.

**O maior problema estava fora do código.** A HostGator ainda servia uma versão anterior à de 11/11/2026, que não tinha as páginas de serviço, o sitemap completo, a imagem de compartilhamento e a página 404. Esta publicação corrige isso.

Prioridades daqui para frente:
1. Cadastrar o site no Google Search Console e enviar o sitemap.
2. Corrigir o nome do Perfil da Empresa no Google: hoje aparece como "Basa Engenharia".
3. Criar conteúdo que responda às dúvidas de síndicos e empresas (guias e perguntas frequentes).

**Avaliação geral:** boa base técnica. Faltam presença local e conteúdo.

## O que foi corrigido nesta publicação

| Página | Problema | Gravidade | Correção feita |
|---|---|---|---|
| Todas (no ar) | A HostGator servia uma versão antiga, com estes defeitos: endereços de serviço só redirecionavam para a home; sem `og-image.jpg` (404); sem página 404 própria (aparecia a da HostGator); sitemap só com a home | Crítica | Publicada a versão atual do repositório, com as 6 páginas de serviço, o sitemap completo, a imagem de compartilhamento e a página 404 |
| Home | `<h1>` sem palavra-chave local ("Engenharia de confiança. Arquitetura de futuro.") | Alta | O texto "Engenharia e arquitetura em Goiânia" passou a fazer parte do `<h1>`. O visual ficou idêntico, conferido em pixels |
| Home | Meta description com 183 caracteres, cortada no Google | Média | Reescrita com 158 caracteres, mantendo os serviços e as certificações |
| /pintura-predial/ | `<title>` com 69 caracteres | Média | "Retrofit e pintura de fachadas em Goiânia \| Basax Engenharia" (60) |
| /servicos/residencial/ | `<title>` com 62 caracteres | Baixa | "Construção e reforma de casas em Goiânia \| Basax Engenharia" (59) |
| Todas | Títulos do rodapé em `<h4>` logo depois de `<h2>` (ordem de títulos quebrada) | Média | Viraram `<h2>`, com o mesmo visual (diferença de pixels: nenhuma) |
| Todas | Verde dos rótulos ("eyebrow") com contraste de 3,99:1, abaixo do mínimo de 4,5:1 | Média | Verde escuro ajustado de `#1B8A51` para `#177A47` (4,9:1 a 5,4:1) |
| Home | Folha de fontes do Google bloqueava a primeira renderização | Média | Carregada sem bloquear (preload + `noscript`) |
| Home | Cena 3D (Three.js) começava a carregar junto com a página | Média | Agora carrega depois do `load`, com o navegador ocioso. No celular, renderiza em resolução menor |
| Todas | Telefone antigo nos dados estruturados | Alta | `telephone` atualizado para +55-62-99902-6162 |

## Checklist técnico (build publicado)

| Item | Status | Detalhe |
|---|---|---|
| HTTPS e domínio sem www | OK | `.htaccess` força HTTPS e redireciona www |
| robots.txt | OK | Libera tudo e aponta o sitemap |
| sitemap.xml | OK | Home, 6 serviços e política. Gerado no build, com `lastmod` |
| Canonical | OK | Próprio em cada página |
| Um `<h1>` por página | OK | Em todas as 8 páginas indexáveis |
| Títulos e descriptions | OK | Títulos de 42 a 60 caracteres. Descriptions de 137 a 160 (a da política tem 86, o que é aceitável) |
| Texto alternativo das imagens | OK | Nenhuma imagem sem `alt` |
| Dados estruturados | OK | `GeneralContractor` + `WebSite` na home. `Service` + `BreadcrumbList` nos serviços |
| Open Graph | OK depois da publicação | `og-image.jpg` 1200×630 |
| Página 404 | OK depois da publicação | `noindex`, com links para serviços e WhatsApp |
| Endereços do WordPress antigo | OK | Serviços nos mesmos endereços. Páginas sem equivalente redirecionam (301) |
| Celular | OK | Sem rolagem lateral em 360, 390, 768 e 1440 px, nas 9 páginas |
| Acessibilidade (Lighthouse) | 100 | Antes: 94–96 |
| SEO (Lighthouse) | 100 | |
| Desempenho, páginas de serviço | 100 no celular | LCP de 1,4 s, CLS 0 |
| Desempenho, home no celular | Atenção (65 no laboratório) | O bloqueio vem da cena 3D: no teste ela roda sem placa de vídeo. Em celulares reais roda na GPU. Se o PageSpeed Insights mostrar nota baixa, a opção é usar uma imagem estática do hero no celular |
| Google Tag Manager | OK | GTM-WCB9S6NS no `<head>` e `noscript` no `<body>` de todas as páginas |

## Oportunidades de palavra-chave (estimativas)

| Palavra-chave | Dificuldade | Oportunidade | Intenção | Onde trabalhar |
|---|---|---|---|---|
| reforma de condomínio goiânia | Média | Alta | Comercial | /servicos/condominio/ (existe) |
| retrofit de fachada goiânia | Baixa | Alta | Comercial | /pintura-predial/ (existe) |
| pintura predial goiânia | Média | Alta | Comercial | /pintura-predial/ (existe) |
| obra por administração goiânia | Baixa | Alta | Comercial | /servicos/adm/ (existe) |
| impermeabilização de condomínio goiânia | Baixa | Alta | Comercial | Página nova (está em `knowsAbout`, mas sem página) |
| recuperação estrutural goiânia | Baixa | Média | Comercial | Página nova |
| inspeção predial / laudo de fachada goiânia | Baixa | Média | Comercial | Página nova |
| construtora em goiânia | Alta | Média | Navegacional/comercial | Home |
| empresa de engenharia goiânia | Média | Média | Comercial | Home |
| reforma comercial goiânia | Média | Média | Comercial | /servicos/comercial/ |
| construção de galpão goiânia | Média | Média | Comercial | /servicos/industrial/ |
| reforma de casa goiânia | Alta | Média | Comercial | /servicos/residencial/ |
| construtora casas alto padrão goiânia | Média | Média | Comercial | /servicos/residencial/ |
| obra por administração ou empreitada | Baixa | Alta | Informacional | Guia novo |
| como contratar empresa para reforma de condomínio | Baixa | Alta | Informacional | Guia novo |
| NBR 16280 reforma em condomínio | Baixa | Média | Informacional | Guia novo |
| quanto custa reformar a fachada de um prédio | Média | Média | Informacional | Guia novo |
| retrofit de fachada: o que é | Baixa | Média | Informacional | Guia novo / seção de perguntas frequentes |

## Conteúdo que falta

| Tema | Por que importa | Formato | Prioridade | Esforço |
|---|---|---|---|---|
| Perguntas frequentes de síndicos (prazo, NBR 16280, rotina dos moradores, garantia) | Responde dúvidas de decisão e pode aparecer no Google com dados `FAQPage` | Seção na página de condomínio | Alta | Meio dia |
| Impermeabilização e recuperação estrutural | Serviços citados nos dados estruturados, sem página própria | 2 páginas de serviço (`services.js`) | Alta | Meio dia |
| Cases do portfólio (antes/depois, escopo, prazo) | Prova de execução, palavras-chave de cauda longa, links internos | Página por obra | Média | Vários dias |
| "Obra por administração ou empreitada?" | Dúvida comum de quem está decidindo | Guia | Média | Meio dia |
| "Como contratar uma empresa para reforma de condomínio" | Topo e meio de funil para síndicos | Guia | Média | Meio dia |

## Concorrência

Sem ferramenta de SEO, não foi possível medir palavras-chave e links de concorrentes. A busca aberta por "reforma de condomínio Goiânia" e "retrofit de fachada Goiânia" é dominada por diretórios e portais: listas de construtoras, oHub, GetNinjas e Sindiconet. Por isso, páginas de serviço bem feitas e o Perfil da Empresa no Google tendem a pesar mais que o domínio em si.

## Plano de ação

**Esta semana (rápido):**
1. Google Search Console. Verificar o domínio (pode ser pelo GTM), enviar `https://basaxengenharia.com.br/sitemap.xml` e pedir indexação da home e das 6 páginas de serviço. Impacto alto, 30 min.
2. Perfil da Empresa no Google. Trocar o nome "Basa Engenharia" por **Basax Engenharia**, atualizar o telefone para (62) 99902-6162 e colocar o site. Impacto alto, 20 min.
3. Configurar as tags no GTM: GA4 e conversões de clique no WhatsApp (`wa.me`) e no botão flutuante. Impacto alto, 1 h.
4. Conferir no PageSpeed Insights a nota da home no celular depois da publicação. Impacto médio, 10 min.

**Neste trimestre:**
1. Criar as páginas de impermeabilização e de recuperação estrutural. Impacto alto, meio dia.
2. Seção de perguntas frequentes com `FAQPage` na página de condomínio. Impacto médio, meio dia.
3. Transformar 3 obras do portfólio em cases com página própria. Impacto médio, vários dias.
4. Publicar 2 guias por mês para síndicos e empresas. Impacto médio, contínuo.
5. Pedir avaliações no Google aos clientes satisfeitos. Impacto alto, contínuo.
