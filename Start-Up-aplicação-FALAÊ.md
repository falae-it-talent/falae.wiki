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
Para iniciar a aplicação do falae em nossa instancia AWS primeiramente clone o repositório do falae:
`git clone https://github.com/falae-it-talent/falae`





