# Boas práticas em relação ao uso do Free tier 


## Consulta do uso de limite dos serviços Free tier 
 

Sabemos que por se tratar de serviços gratuitos temos um tempo limitado para utilizá-los, além de também tomar cuidado em relação ao limite de uso mensal de cada serviço. 

É importante frisar que ao atingir 85% do uso de algum serviço free tier será enviado uma notificação para o e-mail do usuário root. 

Segue abaixo um passo a passo para consulta do limite Free tier no console da AWS. 

 

 

1. Acesse a seu usuário na AWS.

![](https://github.com/falae-it-talent/falae/blob/WIKI/img1.jpg) 

 

 

 

2. Na barra de busca pesquisar por “Billing”. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img2.jpg) 

 

3. No menu lateral esquerdo temos a opção “Free tier”. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img3.jpg)

 

 

 

 

 

4. Abaixo temos uma imagem da tela de acompanhamento do limite Free tier 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img4.jpg)

 

 

 

 

 

 

 

 

 

 

 

## Configurar um alerta de orçamento 

 

É possível configurar um alerta de custos referente ao uso dos serviços da AWS. Essa é uma prática essencial para evitar ser pego de surpresa com cobranças inesperadas. 

 

Com essa prática conseguimos definir valores para disparar alertas e nos informar quando o limite máximo de gasto estiver próximo. Além disso, conseguimos também configurar ações para interrupções de serviços do tipo EC2 e RDS. 

 

É necessário configurar um valor mínimo diferente de $0 (zero dólar) para a utilização de cotas. Veremos também que diferentemente de um alarme no CloudWatch não conseguiremos executar outras ações além do “stop” (parar execução). 

 

 

1. Seguindo os mesmos passos da prática anterior, acesse no menu lateral esquerdo a opção “Budgets”. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img5.jpg) 

 

 

 

2. Clique na opção “Create a budget” 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img6.jpg)

 

3. Como estamos falando de usar apenas os serviços free tier, o ideal é criar um setup usando templates (modelos). 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img7.jpg) 

 

 

 

4. Selecione o template “Zero spend budget” (Nesse modelo qualquer custo com serviços que seja acima de 0 dólares irá disparar um alerta). 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img8.jpg)

 

 

 

5. Preencha as informações do budget como “Budget name” e “E-mail recipients” (Os e-mails informados nesse campo receberão as notificações de alerta). 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img9.jpg) 

 

6. Ao preencher todas as informações necessárias finalize a criação clicando em “Create Budget”. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img10.jpg)

 

 

 

7. Abaixo podemos ver que o alerta foi criado com sucesso. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img11.jpg)

 

 

 

8. Para os próximos passos precisaremos configurar uma regra IAM na AWS. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img12.jpg)

 

 

9. Crie uma role em “Create role”. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img13.jpg)

 

 

 

10. Selecione a entidade confiável do tipo “Custom trust policy”, e avance para próxima etapa. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img14.jpg) 

 

 

 

11. Configure o JSON da forma como está abaixo e avance 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img15.jpg)

 

 

 

 

 

 

 

12. Selecione a policy “AmazonEC2FullAccess”, e avance. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img16.jpg)

 

 

 

13. Defina um nome para a role, revise as informações e clique em “Create role”. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img17.jpg)

 

 

 

14. Agora vamos editar o alarme para adicionar as cotas e actions necessárias. 

 ![](https://github.com/falae-it-talent/falae/blob/WIKI/img18.jpg)

 

 

 

15. Na primeira etapa definiremos o mês em que o alarme será iniciado, o valor de referência para criação das cotas, e o escopo. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img19.jpg) 

 

 

 

 

 

16. Na segunda etapa iremos configurar as cotas para o disparo dos alertas. Foram configuradas as seguintes cotas: 

* 50% 

* 70% 

* 80% 

* 90% 

* 95% 

* 100% 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img20.jpg)
 

 

 

 

 

 

 

 

17. Na cota de 100% será configurado uma ação para interromper uma instância EC2. Para isso é necessário selecionar a regra IAM, a região da instância, e as instâncias que serão afetadas. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img21.jpg) 

 

 

 

18. Revise as alterações e salve. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img22.jpg) 

 

 

 

 

19. Ao atingir uma das cotas configuradas será enviado uma notificação por e-mail, como a que temos abaixo: 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img23.jpg) 

 

Obs1: No cenário de teste foram criadas 10 instâncias EC2 para extrapolar o limite do free tier, porém o alarme não teve o resultado esperado pois demorou muito para o budget atualizar e o valor passou e muito do limite máximo estabelecido. 

Obs2: O uso da action no budget tem um custo, porém como ainda estava no uso do free tier não foi cobrado nada durante os testes.  

 

 

 

 

 

 

## Configurar um alerta na AWS CloudWatch 

 

Uma outra alternativa de alerta seria o AWS CloudWatch, nele além de interromper uma instância conseguimos também executar ações como “reiniciar” e “terminar”. 

 

No CloudWatch temos a limitação de conseguir configurar apenas 1 métrica por alarme, e diferentemente do budget ele tem um tempo de uso no free tier de 12 meses. 

 

Abaixo irei demonstrar a criação de um alerta por utilização de CPU em uma instância EC2 no CloudWatch da AWS. 

 

 

 

1. Na barra de busca pesquisar por “CloudWatch”. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img24.jpg) 

 

 

 

2. Clique na opção “Create alarms” 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img25.jpg) 

 

 

 

3. Clique novamente na opção “Create alarm” 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img26.jpg) 

 

 

 

 

 

 

 

 

 

4. Selecione uma métrica do tipo “EC2”, e depois selecione a opção “Per-Instance Metrics”. Escolha a instância que deseja monitorar e marque a opção “CPUUtilization”. 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img27.jpg)
 

 

 

 

 

 

 

 

 

 

5. Defina o período em que essas métricas serão atualizadas (Também serve de parâmetro para o disparo do alerta). Nesse exemplo eu defini o período de 1 dia. 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img28.jpg)
 

 

 

 

 

 

 

6. Defina o tipo de limite, nesse caso eu utilizei o tipo “Static”. Depois defina a condição para disparar o alerta, para o exemplo eu configurei para que dispare quando o uso de CPU for menor que 0.5. Avance na opção “Next”. 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img29.jpg)
 

 

 

 

 

 

 

 

 

 

 

7. Crie um novo tópico para disparar uma notificação por e-mail, caso não exista. 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img30.jpg)
 

 

 

 

 

 

 

 

 

8. Configure uma ação para disparar no serviço escolhido, que no exemplo é uma instância EC2. Eu defini para ele encerrar a instância caso ele não consiga atingir ou ultrapassar o limite definido nas métricas. Avance para próxima etapa clicando em “Next”. 

 
![](https://github.com/falae-it-talent/falae/blob/WIKI/img31.jpg)
 

 

 

 

 

 

 

 

 

9. Defina um nome para o alarme, e avance novamente em “Next”. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img32.jpg) 

 

 

 

 

 

 

 

10. Revise tudo que foi configurado, e depois clique em “Create alarm” para finalizar a criação. 

![](https://github.com/falae-it-talent/falae/blob/WIKI/img33.jpg) 

 

 

 

 

## Desligar ou deletar serviços em desuso 

 

Caso não tenha nenhum alerta configurado, ao deixar de utilizar algum serviço/recurso da AWS lembre-se de desligar ou deletar para não gerar custos desnecessários. 

 

Nessa prática não temos um passo a passo pois se trata do uso de todo e qualquer serviço da AWS. 