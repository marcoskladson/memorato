# MEMORATO

Aplicativo PWA de flashcards e memorização, em português do Brasil. Projeto inicial de código aberto sob licença MIT.

## Recursos implementados
- Interface responsiva para celular, tablet e desktop, com modo claro/escuro.
- Instalação como PWA e cache básico para abertura offline após o primeiro acesso.
- Armazenamento local via IndexedDB.
- Criação de baralhos e sub-baralhos.
- Criação e edição de cartas com texto e imagem local.
- Revisão com inversão da carta e avaliação Fácil/Difícil.
- Agendamento básico de repetição espaçada.
- Estatísticas simples de cartas, dominadas e pendentes.
- Exportação e importação de backup JSON.

## Executar localmente
PWA e service workers precisam de um servidor HTTP ou HTTPS. Na pasta do projeto, execute:

```bash
python -m http.server 8000
```

Abra `http://localhost:8000` no navegador.

## Publicar
O projeto pode ser hospedado em GitHub Pages ou outro host estático com HTTPS. Depois da primeira visita, o service worker armazena os arquivos essenciais para uso offline.

## Limitações desta versão inicial
- O login e o backup em nuvem por e-mail ainda não estão implementados; o backup é manual por arquivo.
- A oclusão de imagem ainda não está implementada.
- O agendamento de revisão é uma versão simplificada, não uma reprodução do algoritmo FSRS/Anki.
- A incorporação de links externos e formatação rica de texto ainda não estão disponíveis.
- Para iOS, a instalação deve ser feita pelo Safari usando “Adicionar à Tela de Início”. O suporte PWA varia conforme a versão do sistema.

## Licença
MIT — consulte o arquivo LICENSE.
