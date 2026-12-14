# iTamaPoke como extensão do Chrome

Esta pasta contém uma adaptação para uso pessoal do iTamaPoke em um popup do Chrome.

## Preparar os arquivos do jogo

O núcleo WebAssembly não é versionado no Git. Gere os arquivos antes de carregar a extensão:

1. Instale e ative o Emscripten SDK, conforme a seção **Building** do [README do browser](README.md).
2. Na raiz do repositório, execute:

   ```bash
   browser_ver/build.sh
   ```

3. Confirme que estes arquivos foram criados em `browser_ver/web/`:
   - `tp_core.js`
   - `tp_core.wasm`

Os arquivos de sprites, textos da Pokédex e áudios também não são distribuídos pelo projeto. O jogo permite carregá-los localmente pelos botões do próprio popup.

## Carregar no Chrome

1. Abra `chrome://extensions` no Chrome.
2. Ative **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação**.
4. Selecione a pasta `browser_ver` deste repositório.
5. Use o ícone da extensão na barra do Chrome para abrir o jogo.

## Observações

- O jogo abre no popup da extensão. O popup é fechado pelo Chrome quando você clica fora dele; ao fechar, a página do jogo deixa de executar.
- O progresso é salvo localmente pelo mecanismo de persistência do jogo. Como o autosave periódico ocorre a cada 15 segundos, aguarde esse intervalo antes de fechar o popup após uma alteração importante.
- Se alterar fontes C++ em `browser_ver/core/` ou `upstream-expanded/`, execute novamente `browser_ver/build.sh`.
- Esta adaptação é destinada somente ao uso pessoal. Consulte a licença e os avisos do repositório; não distribua a extensão nem os artefatos gerados.
