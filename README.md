# MEMORATO — versão 0.12

Aplicativo de flashcards responsivo, instalável como PWA e preparado para uso offline.

## Recursos desta versão
- Interface mobile-first para celulares, tablets e desktop.
- Baralhos e sub-baralhos hierárquicos em menu cascata expansível/recolhível; baralhos independentes podem ser criados sem vínculo obrigatório.
- Cartas com editor de texto formatado (negrito, itálico, sublinhado e links externos).
- Imagens locais nas cartas e ferramenta de oclusão: arraste sobre a imagem para esconder regiões na pergunta; as áreas são reveladas no verso.
- Nas cartas de oclusão, é possível recortar a imagem antes de salvar e inserir textos curtos sobre a imagem, com cor, tamanho e posicionamento por arraste. A imagem original permanece no verso.
- Revisão com botões **Difícil** à esquerda e **Fácil** à direita, com repetição espaçada básica.
- Tema claro/escuro com ajustes de contraste nos controles principais, perfil local com recorte e ajuste de foto antes de salvar, estatísticas e backup JSON de exportação/importação.
- Armazenamento local via IndexedDB e funcionamento offline via Service Worker.

## Armazenamento e GitHub Pages
O GitHub Pages hospeda os arquivos estáticos do aplicativo, mas não fornece banco de dados dinâmico nem autenticação. O MEMORATO usa IndexedDB no próprio navegador/dispositivo. Os dados não são sincronizados automaticamente entre aparelhos. Use Exportar backup para transferir ou proteger seus dados.

## Limitações
Esta versão não inclui login, sincronização em nuvem, amizades, chat, compartilhamento colaborativo ou banco de dados online. A repetição espaçada é uma implementação básica, não o algoritmo FSRS do Anki.

## Publicação
Envie o conteúdo desta pasta para a raiz do repositório GitHub e habilite GitHub Pages. O aplicativo pode ser instalado pelo navegador compatível como PWA.

## Licença
MIT — consulte o arquivo LICENSE.


## Revisão espaçada (v6)
- Cada carta recebe seu próprio prazo de revisão.
- Ao marcar **Difícil**, a carta retorna após 60 minutos. Uma nova resposta Difícil mantém o prazo de 60 minutos.
- Ao marcar **Fácil**, a próxima revisão avança em uma escada de 1 a 10 dias: 1, 2, 3, 4, 5, 6, 7, 8, 9 e 10 dias.
- Uma resposta Difícil reinicia a sequência de dias; o próximo Fácil volta para 1 dia. O intervalo nunca fica abaixo de 60 minutos nem ultrapassa 10 dias.
- Ao concluir a sessão, o app informa a próxima revisão e permite estudar o baralho novamente antes do prazo.
- Durante a sessão, é possível voltar à carta anterior; a avaliação anterior é desfeita para evitar contagem duplicada e permitir uma nova resposta.


## Atualizações da versão 0.5
- A foto de perfil pode ser reposicionada e ampliada/reduzida antes de aplicar o recorte quadrado.
- A navegação em baralhos e sub-baralhos funciona como menu cascata: toque na linha para expandir ou recolher; use **Abrir** para entrar no baralho.
- O campo de vínculo é opcional: é possível criar baralhos independentes mesmo ao iniciar a criação pela opção de sub-baralho.
- Textos e controles foram ampliados para melhorar a leitura em celulares.


## Versão 0.5
- Menu + com escolha independente entre novo baralho, nova carta e novo sub-baralho.
- Exclusão de baralhos/sub-baralhos e cartas acessível nas respectivas telas de detalhes.
- Identidade visual atualizada com a paleta verde, azul, vermelho, dourado, roxo e azul-claro fornecida.
- Botões Fácil e Difícil com as cores solicitadas; fundos claro e escuro atualizados.


## Atualização 0.10
- Editor de cartas com controles de tamanho de fonte, cor do texto e cor de destaque.
- Negrito com peso visual reforçado.
- Tipo de carta selecionável: comum ou oclusão de imagem.
- Cartas de oclusão exibem a imagem mascarada na frente e a imagem original automaticamente no verso.
- Pré-visualização e imagem de estudo ampliadas e responsivas.
- Paleta visual atualizada conforme solicitado.


## Atualização 0.12
- Microanimação de virar e desvirar a carta ao tocar ou usar Enter/Espaço.
- Transições discretas em botões, cartões, navegação e barras de progresso.
- Animações leves em CSS, sem bibliotecas ou imagens adicionais.
- Respeito à preferência do sistema por movimento reduzido.


## Atualizações da versão 0.12
- Ajuste de contraste no modo escuro para o texto e o símbolo de avançar em “Começar revisão”, além dos símbolos de adição.
- Ferramentas de recorte e inserção de textos em imagens de cartas de oclusão.
