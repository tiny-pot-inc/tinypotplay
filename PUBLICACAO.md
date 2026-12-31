# Como entregar uma versão ao Hangar

1. No repositório do produto, confira a versão estável no formato `X.Y.Z`, as notas e o código de origem da compilação. Gere o pacote de distribuição conforme o `AGENTS.md` local. Teste uma instalação limpa e a atualização sobre a versão anterior, preservando os dados.
2. Verifique se o arquivo pode ser divulgado publicamente e se o nome, a versão e o SHA-256 conferem. Builds internos ficam no repositório privado do produto enquanto forem restritos. Um convite para usar o Hangar não restringe um link público.
3. Na estação de publicação, use o checkout de `tiny-pot-inc/hangar99` com as ferramentas do desktop e a chave de assinatura local. O checkout de `tiny-pot-inc/tinypotplay` deve estar limpo em `main`, ao lado de `hangar99`. Para outro caminho defina `TINY_POT_PLAY_DIR`.
4. Na pasta `hangar99/apps/desktop`, rode `node scripts/publish-play.mjs <id> <versão> <caminho-do-pacote>`. Para o próprio Hangar, use `pnpm release` e depois `pnpm release:publish`. As instruções técnicas estão em `docs/distribuicao.md` no repositório do Hangar.
5. Confira a tag `<id>-v<versão>`, o arquivo em Releases e a entrada na página de downloads. O publicador valida a soma do upload, assina o catálogo e envia os manifestos na mesma revisão. A criação avulsa de uma release não atualiza o catálogo.
6. No Hangar instalado, clique em **Buscar atualizações**. Confira o produto, a versão e a ação oferecida. Teste o download a partir da Biblioteca. Para o Hangar, confira o aviso na versão anterior, o botão **Atualizar agora** e a reabertura.

Se o produto ainda não tiver suporte no launcher, adicione primeiro o identificador, a plataforma, o nome do arquivo permitido e a ação apropriada ao publicador e ao Hangar. Pacotes Android, ZIPs e instaladores Windows têm procedimentos diferentes. Mantenha um único canal da organização por produto e nunca reutilize o número de versão com arquivos diferentes.
