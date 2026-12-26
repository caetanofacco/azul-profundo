# Azul Profundo para Thunderbird

![Thunderbird com o tema Azul Profundo](../imagens/thunderbird.png)

## Instalar

1. Baixe `azul-profundo-thunderbird.xpi` em [Releases](https://github.com/caetanofacco/azul-profundo/releases).
2. No Thunderbird, abra **Extensões e temas**.
3. Clique na engrenagem, escolha **Instalar extensão de um arquivo** e selecione o `.xpi`.

## Mensagens e Configurações (opcional)

O tema não alcança o corpo das mensagens, a área de escrita nem as Configurações. O arquivo `chrome/userContent.css` cuida dessas partes.

1. Em **Configurações > Geral**, abra o **Editor de configurações** no fim da página.
2. Mude `toolkit.legacyUserProfileCustomizations.stylesheets` para `true`.
3. Em **Ajuda > Informações para resolver problemas**, abra a **Pasta do perfil**.
4. Copie a pasta `chrome` para dentro dela.
5. Reinicie o Thunderbird.

Se você já tem esse arquivo no perfil, junte o conteúdo em vez de substituir.
