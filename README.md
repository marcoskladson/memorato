# MEMORATO — versão 0.3

Aplicativo de flashcards responsivo, instalável como PWA e preparado para uso offline.

## Recursos desta versão
- Interface mobile-first para celulares, tablets e desktop.
- Baralhos e sub-baralhos hierárquicos, com criação a partir da tela de detalhes.
- Cartas com editor de texto formatado (negrito, itálico, sublinhado e links externos).
- Imagens locais nas cartas e ferramenta de oclusão: arraste sobre a imagem para esconder regiões na pergunta; as áreas são reveladas no verso.
- Revisão com botões **Difícil** à esquerda e **Fácil** à direita, com repetição espaçada básica.
- Tema claro/escuro, perfil local, estatísticas e backup JSON de exportação/importação.
- Armazenamento local via IndexedDB e funcionamento offline via Service Worker.

## Armazenamento e GitHub Pages
O GitHub Pages hospeda os arquivos estáticos do aplicativo, mas não fornece banco de dados dinâmico nem autenticação. O MEMORATO usa IndexedDB no próprio navegador/dispositivo. Os dados não são sincronizados automaticamente entre aparelhos. Use Exportar backup para transferir ou proteger seus dados.

## Limitações
Esta versão não inclui login, sincronização em nuvem, amizades, chat, compartilhamento colaborativo ou banco de dados online. A repetição espaçada é uma implementação básica, não o algoritmo FSRS do Anki.

## Publicação
Envie o conteúdo desta pasta para a raiz do repositório GitHub e habilite GitHub Pages. O aplicativo pode ser instalado pelo navegador compatível como PWA.

## Licença
MIT — consulte o arquivo LICENSE.


## Revisão espaçada (v5)
- Cada carta recebe seu próprio prazo de revisão.
- Ao marcar Fácil, os intervalos avançam por 1, 3, 7, 14, 30, 60 dias e assim por diante.
- Ao marcar Difícil, a carta retorna em 10 minutos, 30 minutos, 1 hora ou 1 dia, conforme a sequência de dificuldades.
- Ao concluir a sessão, o app informa a próxima revisão e permite estudar o baralho novamente antes do prazo.
- Durante a sessão, é possível voltar à carta anterior; a avaliação anterior é desfeita para evitar contagem duplicada e permitir uma nova resposta.
