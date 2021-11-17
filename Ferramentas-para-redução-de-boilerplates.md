# Sourcery
O [Sourcery](https://github.com/krzysztofzablocki/Sourcery) é um gerador de código para a linguagem Swift, desenvolvido com base no SwiftSyntax da Apple. Ele estende as abstrações da linguagem para permitir que você gere código boilerplate automaticamente.

### Instalação pelo CocoaPods
Adicione o `pod 'Sourcery'` ao seu `Podfile` e execute o `pod install`. Isso fará o download do binário da versão mais recente e o colocará no caminho do CocoaPods do seu projeto para que você o execute com `$PODS_ROOT/Sourcery/bin/sourcery`.
Vale lembrar que existem outras formas de adicionar o Sourcery na página do framework.

### Criação dos Mocks no build do projeto
Para que os Mocks sejam atualizados e recriados a cada build, são necessários alguns passos:
- 
