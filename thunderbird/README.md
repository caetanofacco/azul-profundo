# Azul Profundo para Thunderbird

![Thunderbird com o tema Azul Profundo](../imagens/thunderbird.png)

## Instalar

1. No Thunderbird, abra **Extensões e temas**.
2. Procure por **Azul Profundo** e clique em **Adicionar ao Thunderbird**.

Para instalar manualmente, baixe `azul-profundo-thunderbird.xpi` em [Releases](https://github.com/caetanofacco/azul-profundo/releases). Em **Extensões e temas**, clique na engrenagem, escolha **Instalar extensão de um arquivo** e selecione o `.xpi`.

## Mensagens e Configurações (opcional)

O tema não alcança o corpo das mensagens, a área de escrita nem as Configurações. O arquivo `chrome/userContent.css` cuida dessas partes e é recomendado para ter o visual completo.

1. Em **Configurações > Geral**, abra o **Editor de configurações** no fim da página.
2. Mude `toolkit.legacyUserProfileCustomizations.stylesheets` para `true`.
3. Em **Ajuda > Informações para resolver problemas**, abra a **Pasta do perfil**.
4. Copie a pasta `chrome` para dentro dela.
5. Reinicie o Thunderbird.

Se você já tem esse arquivo no perfil, junte o conteúdo em vez de substituir. Atualizações do Thunderbird podem exigir ajustes nele.

Para desfazer, apague o arquivo do tema da pasta `chrome` e reinicie o Thunderbird.

## Telas

Imagens feitas com o arquivo opcional `userContent.css`.

### Agenda

![Agenda do Thunderbird na visão de mês](../imagens/thunderbird-agenda.png)

### Escrita

![Janela de escrita do Thunderbird](../imagens/thunderbird-escrita.png)
