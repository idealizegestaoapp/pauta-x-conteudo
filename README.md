# Conteúdo do Pauta X

Repositório público com o conteúdo **já aprovado** do [Pauta X](https://pautax.blog). O site confere este repositório de tempos em tempos e traz o que mudou.

Tudo aqui é público, inclusive o histórico. Não entram rascunhos, senhas, tokens nem dados pessoais.

- `indice.json`: lista de matérias e o número da revisão. O site só busca uma matéria quando a revisão aumenta.
- `materias/<endereço>.json`: uma matéria. `modo: "novo"` cria; `modo: "ajuste"` muda só os campos enviados.
- `publicidade/<campanha>.json`: um anunciante com a arte de cada espaço do site, período e link. Também entra no índice, na lista `publicidade`.
- `midia/<endereço>/`: cards, capas e vídeos.

Para corrigir algo: altere o arquivo da matéria e aumente a `revisao` dela no índice. Tirar uma matéria do ar é feito pelo painel do site.
