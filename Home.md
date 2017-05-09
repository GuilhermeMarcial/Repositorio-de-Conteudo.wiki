# Plataforma de Conteúdo

Compartilhamento de conteúdo e avaliação escolar.

Canal para disponibilização de conteúdos, surgindo um padrão, desvinculando o problema de ter vários meios de transmissão. Dando aos professores e alunos a praticidade sobre os conteúdos de aula e futuras atividades/provas.

## Requisitos
* Runtime .Net Core v1.1
* Banco de Dados MySQL


## Artefatos da aplicação
* Release do projeto
* Dumps do Banco


## Montando o ambiente:
1. Instalar: Runtime [.Net Core](https://www.microsoft.com/net/download/core#/runtime) v1.1
2. Instalar: Banco de Dados [MySQL](https://dev.mysql.com/downloads/)
3. Obter o [release do projeto](https://github.com/GuilhermeMarcial/Plataforma-de-Ensino-Conteudo-e-Avaliacao/releases)
4. Configurando o banco:
   * Criar um usuário no banco com os seguintes dados
     * Usuário: plataformadeconteudo
     * Senha: @3040#$
   * Criar o banco:
     * Nome: ConteudoDatabase
   * Importar as dumps para o banco
     * Pasta banco
5. Extrair a aplicação para o diretório desejado
    #### * Observação importante, manter a pasta "Uploads" no mesmo nível que a da aplicação, uma do lado da outra. 

## Rodando a aplicação na sua maquina
### Linux
1. Entre no diretório onde esta a DLL da aplicação:
   #### "Plataforma de Conteúdo v1.0.0/Presenter"
2. Para subir a aplicação, execute o comando dotnet e a dll da aplicação:
   #### "dotnet PlataformaDeEnsino.Presenter.dll"
3. Dentro do terminal onde executou a aplicação, verifique a porta onde a aplicação esta rodando, provavelmente sera a "http://localhost:5000".
4. Acesse e a aplicação estará rodando.

### Windows
1. Abra o prompt de comando no diretório onde esta a DLL da aplicação:
   #### "Plataforma de Conteúdo v1.0.0/Presenter"
2. Para subir a aplicação, execute o comando dotnet e a dll da aplicação:
   #### "dotnet PlataformaDeEnsino.Presenter.dll"
3. Dentro do terminal onde executou a aplicação, verifique a porta onde a aplicação esta rodando, provavelmente sera a "http://localhost:5000".
4. Acesse e a aplicação estará rodando.