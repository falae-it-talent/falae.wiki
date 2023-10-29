
Nesse tópico irei explicar como configurar o ambiente cloud AWS para o uso do FalaÊ, os principais conceitos que precisamos saber e tentar entender

## Como criar a instância AWS EC2 (USANDO O FREE TIER)

 * Primeiro você deve fazer o login na sua conta AWS conforme imagem:

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws1.png)
   
   [SITE da AWS AMAZON ](https://aws.amazon.com/pt/)
  
 * Depois vá na barra de buscas e digite o nome do serviço que estamos procurando, no caso EC2 conforme imagem abaixo, no resultado da pesquisa você irá  clicar no nome no primeiro item que tem EC2 e na descrição do serviço: _Virtual Server in the Could_

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/aws2.png)

 * Após feito isso iremos ser redirecionados para pagina onde iremos iniciar a construção da instancia, mas para isso acontecer temos que buscar na pagina esse card que tem esse nome **"EXECUTAR A INSTÂNCIA"** e buscar o botão amarelo com nome de **executar instância** para abrir a pagina de configuração do que queremos ter de arquitetura da nossa instância AWS EC2. Veja conforme imagem abaixo:

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws3.png)





## Criar um instancia AWS EC2
 * Agora já dentro da pagina de criação de uma nova instância iremos seguir alguns passos conforme imagens abaixo para fazer a configuração:

    *  Nomear a instância que iremos criar.

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws4.png) 

 *  Agora iremos configurar a imagem de aplicação e de sistema operacional conforme as etapas da imagem:

1. Clicar na seta ao lado do texto _Imagem de aplicação e de sistema operacional_;
2. Selecionar Ubuntu;
3. Imagem de maquina da Amazon;
4. Verificar o Sistema Operacional Ubuntu Server e a versão 22.04 LTS;
5. Qualificado para nível gratuito (essa instância está habilitada para ser usada gratuitamente); 

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws5.png)

 * Logo abaixo na opção  **tipo de instância** escolher o tipo **t2.mciro (Qualificado para nível gratuito)** conforme imagem:

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws6.png)

* Depois basta apenas escolher a capacidade de armazenamento e seguir para o próximo passo.

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws7png)

* Na aba lateral encontramos a opção de **resumo**, onde podemos validar e conferir todas as opções já selecionadas. Após a checagem clicamos no botão amarelo para executar e subir nossa instância AWS EC2 (Nível Gratuito)

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws8.png)

### Preparar ambiente da instancia AWS EC2
* Após todos esses passos iniciais de criação da instância, iremos instalar preparar todo ambiente dentro dela para receber nossa aplicação, os passos a seguir devem ser seguidos para que toda arquitetura da instância criada possa executar nossa aplicação de forma correta, veja os passos:

1. Fazer UPDATE da instância;
2. Fazer o UPGRADE da instância;
3. Instalar o programa  [Git](https://git-scm.com/download/linux);
4. Instalar o programa [Docker](https://docs.docker.com/engine/install/ubuntu/);
5. Verifique se todos os passos foram seguidos e se todos esses programas foram instalados corretamente verificando a versão de cada um.

Feito isso encerramos a etapa de criação e configuração do nosso ambiente AWS EC2.


### Encerrar instância AWS EC2
* Como dica de boa pratica não esqueça que no final dos trabalhos encerrar a instância para evitar possíveis cobranças futuras.

![](https://github.com/falae-it-talent/falae/blob/WIKI/aws12.png)


