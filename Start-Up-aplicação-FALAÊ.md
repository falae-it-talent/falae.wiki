## Instalar o Docker/Docker Compose
> Nota: esse tutorial refere-se ao sistema operacional Ubuntu.

### Instale a chave do repositório no sistema
O primeiro passo para a instalação do Docker no sistema é instalar o repositório oficial do Docker, para isso primeiramente vamos instalar a chave GPG do repositório:
`sudo apt-get update && sudo apt-get install ca-certificates curl gnupg && sudo install -m 0755 -d /etc/apt/keyrings && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg && sudo chmod a+r /etc/apt/keyrings/docker.gpg`

### Instale o repositório do Docker
`echo "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null && sudo apt-get update`

### Instale o Docker/Docker Compose/Git
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin git`

### Passos pós instalação
Adicione seu usuário a grupo Docker:
`sudo usermod -aG docker $USER`

Desconecte e conecte novamente na instância e teste sua instalação do Docker com o seguinte comando:
`docker run hello-world`

Você deverá obter uma saída semelhante a isso:
![](https://github.com/falae-it-talent/falae/blob/WIKI/docker1.png)

## Iniciar aplicação dentro da instancia AWS EC2
### Para iniciar a aplicação do falae em nossa instancia AWS primeiramente clone o repositório do falae:
`git clone https://github.com/falae-it-talent/falae`  
* Agora entre no repositório utilizando o comando: `cd falae`

### Configure as variáveis de ambiente:
Para configurar as variáveis de ambiente crie o arquivo .env com o comando `nano .env`
Configure as variáveis de ambiente com a seguinte sintaxe:  
`DB_USER=root`  
`DB_NAME=falae`  
`DB_PASSWORD=<DB_PASSWORD>`    
`DB_HOST=db`  
`DB_PORT=3306`  
`RAILS_ENV=development`  
`SENDGRID_APIKEY=<SENDGRID_KEY>`  
`FALAE_IMAGES_PATH=<IMAGES_DIRECTORY>`  
`SECRET_KEY_BASE=<HASH_STRING>` 

> 1. Você pode gerar a hash string através do site: https://tools.keycdn.com/sha256-online-generator  
> 2. O diretório padrão de imagens é: /images  
> 3. Deixe a SENDGRID_APIKEY em branco caso não tenha

### Executando a aplicação:
Execute a aplicação com o comando: `docker compose up -d`  
> Os logs da aplicação estão acessíveis com o comando: `docker compose logs -f`

Restaure o dump do banco de dados utilizando o comado: `./restoreDB.sh dump.sql`

Copie o IP de sua instância e acesse a aplicação do falae no navegador:
![](https://github.com/falae-it-talent/falae/blob/WIKI/falae1.png)



