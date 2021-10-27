Esse projeto vai utilizar a API do The Movie Database. Para saber mais, clique [aqui](https://developers.themoviedb.org/3/getting-started/introduction).

## Antes de iniciar
Garanta que os seguintes itens estão instalados na sua máquina:
- [Homebrew](https://brew.sh/): Gerenciador de dependencias do mac.
- [Mint](https://github.com/yonaskolb/Mint): Gerenciador de dependências auxiliar ao homebrew que possibilita adicionar versões locais das dependências para diferentes projetos.
- [XCode](https://apps.apple.com/us/app/xcode/id497799835?mt=12): IDE para desenvolvimento das aplicações Apple.
- [rbenv](https://github.com/rbenv/rbenv): Usado para o gerenciamento da versão ruby. Diferentes projetos podem usar diferentes versões do ruby. Para evitar conflitos com outros codebases, um gerenciador de versão é recomendado.

## Iniciando o projeto (passo a passo)

- Criar o `.gitignore`. É posivel pegar a base do arquivo no site [gitignore.io](https://www.toptal.com/developers/gitignore). Além disso, é necessário adicionar os arquivos `.xcworkspace` e `.xcodeproj`. Como vamos utilizar o `Xcodegem`, não será necessário versionar esses arquivos. Isso facilita bastante a resolução de conflitos em merges para times com mais de uma pessoa trabalhando no código.
- Setar o [bundle](https://bundler.io/man/bundle-config.1.html) path na pasta base do projeto. O bundler fornece um ambiente consistente para projetos Ruby rastreando e instalando as gems (libs) e versões exatas que são necessárias.
````
bundle config set --local path 'vendor' 
````
- Setar uma versão do ruby para o projeto.
````
rbenv local 2.6.5
````
- Criar o `Gemfile` para adicionar as gems do projeto. O bundler vai procurar por esse arquivo para baixar/atualizar as gems.
````
touch Gemfile
````
- Depois de de adicionar as gems, rodar o comando que instala as gems.
````
bundle install
````
- Criar o `Mintfile` para adicionar o xcodegen.
````
touch Mintfile
````
- Criar um `Makefile` para concentrar os comandos para o setup do projeto.
````
touch Makefile
````
- Criar o `project.yml` para configurar o [xcodegen](https://github.com/yonaskolb/XcodeGen).
- Criar as pastas (raiz do repositório):
    - `App/`: Dentro da pasta App, criar o `Info.plist` com as infos básicas de um projeto no XCode.
    - `UnitTests/`: Dentro da pasta UnitTests, criar o `Info.plist` com as infos básicas de um projeto no XCode.
    - `UITests/`: Dentro da pasta UITests, criar o `Info.plist` com as infos básicas de um projeto no XCode.
- Criar o `Podfile` com a estrutura base dos targets.

## Finalizando a configuração
- Rodar o comando `make setup`. Com isso, serão instaladas as dependências e o projeto será criado.
- A criação do projeto está representada nesse [pull request](https://github.com/rafaelapaula/good-practices-ios/pull/1).