## 
![](https://github.com/falae-it-talent/falae/blob/WIKI/arq_01.png)

### 01 - REPOSITORY
#### - O repositório irá receber e versionar a alteração do código até o final do desenvolvimento;
### 02 - PULL REQUEST
#### - Etapa de ("solicitação de puxar") mesclar a branch do dev com a branch do código principal, nessa solicitação haverá a revisão do que foi desenvolvido e se aprovado seguirá para pipeline;
### 03 - PIPELINE C.I
#### - Na pipeline de Integração Contínua (C.I) será feito: 
* Checagem no repositório
* Configuração Ruby
* Criar arquivo de variáveis
* Instalar Pacotes Gems
* Testes 
### 01 - REPOSITORY
#### - O repositório irá receber e versionar a alteração do código até o final do desenvolvimento;
### 02 - PULL REQUEST
#### - Etapa de ("solicitação de puxar") mesclar a branch do dev com a branch do código principal, nessa solicitação haverá a revisão do que foi desenvolvido e se aprovado seguirá para pipeline;
### 03 - PIPELINE C.I
#### - Na pipeline de Integração Contínua (C.I) será feito: 
* Checagem no repositório;
* Configuração Ruby;
* Criar arquivo de variáveis;
* Instalar Pacotes Gems;
* Testes.
### 04 - PIPELINE C.D 
#### - Na pipeline de Integração Contínua (C.D) será feito: 
* Configurar acesso SSH;
* Checagem no repositório;
* Criar Repositório;
* Criar arquivo .Env Remoto;
* Login DockerHub;
* Update Buildx;
* Configurar Buildx;
* Build e Push falae-app;
* Build e Push falae-nginx;
* Copiar Docker-Compose para dentro da Instancia;
* Para e remover imagem dentro da Instancia;
* Download da ultima versão da imagem para dentro da Instancia;
* Deploy da aplicação.   
### 05 - APLICAÇÃO EM PRODUÇÃO
#### - Após concluir na sequencia todas etapas anteriores teremos a publicação da aplicação do Falaê dentro do servidor e pronta para receber acessos.
  
