# Sourcery
O [Sourcery](https://github.com/krzysztofzablocki/Sourcery) é um gerador de código para a linguagem Swift, desenvolvido com base no SwiftSyntax da Apple. Ele estende as abstrações da linguagem para permitir que você gere código boilerplate automaticamente.

### Instalação pelo CocoaPods

Adicione o `pod 'Sourcery'` ao seu `Podfile` e execute o `pod install`. Isso fará o download do binário da versão mais recente e o colocará no caminho do CocoaPods do seu projeto para que você o execute com `$PODS_ROOT/Sourcery/bin/sourcery`.
Vale lembrar que existem outras formas de adicionar o Sourcery na página do framework.

### Criação dos Mocks no build do projeto

Para que os Mocks sejam atualizados e recriados a cada build, são necessários alguns passos:
- Criar o arquivo `AutoMockable.stencil`. Para mais informações sobre o que existe no arquivo, clique [aqui](https://merowing.info/Sourcery/mocks.html). Nesse projeto, foi ciado no caminho `Templates/AutoMockable/`.
- Na mesma pasta, criar o arquivo `AutoMockable.swift` com um protocolo com o mesmo nome, pois o compilador precisa entender que o `AutoMockable` é um protocolo que pode ser herdado. Caso esse protocolo não exista, o projeto não será compilado e a mágica não vai acontecer.
- No `Makefile`, adicionar mais um step na task `generate_files`: `touch Generated/AutoMockable.generated.swift`. Esse arquivo será reescrito toda a vez que o projeto for compilado. Basicamente é o output de código que foi automatizado. Por exemplo, caso algum novo protocolo herde o `AutoMockable`, o mock desse protocolo será gerado nesse novo arquivo.
- Também é necessário fazer algumas alterações no `project.yml`. 
  - No target do TheMovieDatabase, é preciso adicionar aos `sources` essa nova pasta. Porém, os arquivos `.stencil` não podem ser considerados.
  - Adicionar aos `preBuildScripts` o comando que cria os mocks baseado no código stencil.

A construção dessas soluções podem ser conferidas nesse [pull request](https://github.com/rafaelapaula/the-movie-database/pull/2)
