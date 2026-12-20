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
