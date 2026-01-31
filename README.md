# 📺 Reproduzindo a Listagem do YouTube com Grid Layout no CSS
Este projeto é uma reprodução fiel da interface de listagem de vídeos do YouTube, desenvolvida como parte da trilha de aprendizado de CSS Avançado. O foco principal foi a transição de layouts baseados em Flexbox para estruturas mais robustas utilizando __CSS Grid Layout__.

## 🚀 Desafios Técnicos Superados
Nesta etapa do projeto, implementei soluções para desafios comuns em interfaces complexas:

* __Arquitetura Bidimensional__: Utilização de _display: grid_ no _body_ para gerenciar simultaneamente o cabeçalho, a barra lateral e a área de conteúdo.
* __Grid de Vídeos Dinâmico__: Configuração do contêiner _main_ para exibir exatamente 4 vídeos por linha de forma harmônica, utilizando a unidade de fração _1fr_ para evitar transbordamento horizontal.
* __Posicionamento Inteligente__: Implementação de _position: sticky_ no cabeçalho e na barra lateral, permitindo que o usuário mantenha o acesso à navegação enquanto rola a extensa lista de vídeos.
* __Padronização de Cards__: Uso de sub-grids dentro de cada _< section>_ para alinhar com precisão a logo do canal, o título do vídeo e as metainformações (visualizações/data), garantindo que cards com títulos de tamanhos diferentes mantenham o mesmo alinhamento visual.

## 🛠️ Tecnologias Utilizadas
* __HTML5 Semântico__: Uso de tags como _< nav>_, _< main>_, _< header>_ e _< section>_ para melhor acessibilidade e SEO.
* __CSS Grid & Flexbox__: Combinação das duas tecnologias para obter o melhor de cada uma (Grid para o layout macro e Flexbox para micro-ajustes de botões e ícones).
* __Cálculos Dinâmicos__: Uso de _calc(100vh - 56px)_ para garantir que a barra lateral ocupe exatamente o espaço visível da tela, independentemente do dispositivo.

## 📁 Estrutura de Arquivos
* _index.html_: Contém a estrutura da galeria com 15 vídeos de exemplo.
* _Style.css_: Centraliza toda a lógica de layout baseada em Grid Areas e Sticky positions.
* _Assets/_: Diretório de recursos visuais (thumbnails, logos e ícones).

## 📝 Como visualizar
1. Baixe ou clone o repositório.
2. Abra o arquivo _index.html_ em seu navegador.
3. Experimente a rolagem da página para ver a barra lateral e o header fixos em ação.