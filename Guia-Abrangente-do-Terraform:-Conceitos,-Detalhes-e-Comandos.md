# Guia Abrangente do Terraform: Conceitos, Detalhes e Comandos

## Terraform e Infraestrutura como Código

A infraestrutura como código (IaC) é uma abordagem que permite gerenciar a infraestrutura usando arquivos de configuração em vez de uma interface gráfica. Com a IaC, você pode criar, modificar e gerenciar sua infraestrutura de forma segura, consistente e repetível, definindo configurações de recursos que podem ser versionadas, reutilizadas e compartilhadas.

O Terraform é uma ferramenta de infraestrutura como código da HashiCorp. Ele permite que você defina recursos e infraestrutura em arquivos de configuração legíveis por humanos e gerencie o ciclo de vida da sua infraestrutura. Usar o Terraform oferece diversas vantagens em relação à gestão manual da infraestrutura.

Dentre elas, podemos citar que o Terraform gerencia infraestrutura em várias plataformas de nuvem. Sua linguagem de configuração legível por humanos facilita a criação rápida de código de infraestrutura. O recurso de estado do Terraform permite rastrear mudanças nos recursos durante implantações. Você pode armazenar suas configurações em controle de versão para colaborar com segurança na infraestrutura.

## Explorando o Uso de Provedores no Terraform

Os plugins do Terraform, chamados de provedores, permitem que o Terraform interaja com plataformas de nuvem e outros serviços por meio de suas interfaces de programação de aplicativos (APIs). Eles definem unidades individuais de infraestrutura, como instâncias de computação ou redes privadas, como recursos. A programação de aplicativos para interagir com APIs de provedores é feita por meio da definição de recursos utilizando os provedores correspondentes. Cada provedor define os recursos disponíveis e os parâmetros que podem ser configurados para esses recursos.

Aqui está um exemplo de como você pode programar recursos em Terraform para interagir com uma API usando um provedor, no caso, o provedor AWS:
```hcl 
provider "aws" { 
	region = "us-east-1" 
}

resource "aws_instance" "example" { 
	ami           = "ami-0c55b159cbfafe1f0" 
	instance_type = "t2.micro" 
} 
```
Neste exemplo, estamos usando o provedor *aws* para interagir com os serviços da Amazon Web Services (AWS). O bloco provider define as configurações específicas, como a região em que os recursos serão criados.

O recurso *aws_instance* é definido, criando uma instância EC2 na AWS. Nós especificamos a AMI (Amazon Machine Image) e o tipo de instância desejado. Terraform cuidará de criar essa instância EC2 na região especificada na conta da AWS, interagindo com a API da AWS por trás dos panos. Esta é uma forma simplificada de programação de aplicativos utilizando Terraform. Você pode criar recursos mais complexos e configurar propriedades adicionais de acordo com suas necessidades específicas.

## Terraform Registry: Recursos e Provedores

O *Terraform Registry* é uma plataforma online fornecida pela HashiCorp que atua como um repositório central para provedores e módulos do Terraform. Os provedores no *Terraform Registry* são disponibilizados pela comunidade e pela HashiCorp e são usados para definir e configurar recursos em várias plataformas e serviços.

[Terraform Registry](https://registry.terraform.io/)

## Estrutura de Arquivos no Terraform: Organizando sua Jornada de Automação de Infraestrutura

O Terraform mantém um registro da sua infraestrutura real em um arquivo de estado, que funciona como uma fonte de verdade para o seu ambiente. O Terraform utiliza o arquivo de estado para determinar as alterações a serem feitas na sua infraestrutura de modo que ela corresponda à sua configuração.

### Arquivo state file

O *state file* (arquivo de estado) é um componente fundamental no Terraform. Ele registra o estado atual dos recursos da infraestrutura, incluindo informações sobre quais recursos foram criados, suas configurações e relacionamentos. O arquivo de estado é usado como uma "fonte de verdade" ou referência para a infraestrutura real. Ele permite ao Terraform entender o estado atual da infraestrutura em comparação com a configuração desejada. Quando você faz alterações na configuração do Terraform (por exemplo, adiciona ou remove recursos), o Terraform consulta o arquivo de estado para determinar as ações necessárias para que a infraestrutura real corresponda à configuração desejada. Isso pode envolver a criação, atualização ou exclusão de recursos existentes.

### Arquivos de Configuração:

- `main.tf`: Neste arquivo principal, você desenha o quadro geral do que sua infraestrutura deve parecer. Aqui, você define os recursos específicos que deseja criar, como servidores, redes e bancos de dados.
- `variables.tf`: Imagine isso como uma caixa de ferramentas. Você define variáveis aqui para que seu código seja flexível e reutilizável. Por exemplo, você pode definir uma variável para o nome de um servidor.
- `outputs.tf`: Este é como uma janela pela qual você pode olhar para sua infraestrutura depois que ela estiver montada. Você especifica o que deseja extrair, como endereços IP ou URLs, para que você saiba onde encontrar suas coisas.

### Arquivos de Variáveis:

- `vars.tf`: Este é o lugar onde você organiza todas as variáveis que seu código Terraform usará. Pense nisso como o catálogo de ferramentas que você pode usar para montar sua infraestrutura.
- `terraform.tfvars` (opcional): Se as variáveis são como as peças de quebra-cabeça, este arquivo é onde você encaixa as peças. Aqui, você atribui valores específicos às variáveis para montar a imagem completa da sua infraestrutura.

### Arquivos de Configuração Adicionais:

- `provider.tf`: Este arquivo é como a introdução da história. Você informa ao Terraform qual provedor de infraestrutura (AWS, Azure, Google Cloud, etc.) você usará para sua jornada de construção.
- `backend.tf` (opcional): Imagine isso como o seu mapa. Você define como e onde o Terraform deve armazenar informações críticas, como o arquivo de estado que registra o que você construiu.
- `data-sources.tf` (opcional): Estes são como as pesquisas de informações. Você define fontes de dados para buscar informações em sua infraestrutura, como detalhes de redes ou imagens de máquinas virtuais.

### Arquivos de Módulos (se estiverem sendo usados):

- `modules/`: Se você gosta de montar peças de LEGO, considere isso como seu estoque de peças. Os módulos são blocos de construção reutilizáveis que você pode usar em vários projetos.

### Arquivo de Estado:

`terraform.tfstate`: Este é o diário de bordo da sua aventura de construção. Ele mantém um registro atualizado do que você construiu, como servidores, redes e bancos de dados. É importante para o Terraform entender o estado atual da sua infraestrutura e saber como lidar com alterações futuras.

Com esta organização de arquivos, você constrói sua infraestrutura de maneira eficiente e mantém um registro detalhado de tudo o que você fez. Isso torna sua jornada de automação de infraestrutura mais organizada e controlada.

## Comandos Essenciais do Terraform

**`terraform.exe init`**

É usado quando você começa a trabalhar com o Terraform, seja criando uma nova configuração ou obtendo uma configuração existente do controle de versão. É necessário inicializar o diretório com o comando 'terraform init'.

#### Por que inicializar?

A inicialização baixa e instala os provedores mencionados na configuração, como o provedor AWS. Provedores são como "plug-ins" que permitem ao Terraform interagir com serviços de nuvem, como AWS, Azure, Google Cloud, entre outros.

####  Onde ficam os provedores?

O Terraform faz o download e os guarda em um diretório oculto chamado `.terraform` no seu diretório de trabalho.

####  Controlando as versões

Um arquivo chamado `.terraform.lock.hcl` é criado para especificar as versões exatas dos provedores. Isso é importante para garantir que a configuração funcione consistentemente ao longo do tempo, mesmo se novas versões dos provedores forem lançadas.

####  Por que isso é importante?

Ao controlar as versões dos provedores, você evita atualizações inesperadas que poderiam afetar seu ambiente de trabalho. A inicialização é uma etapa crucial para configurar corretamente seu ambiente Terraform antes de fazer coisas como planejamento e aplicação de alterações na infraestrutura.

**`terraform.exe fmt`** e **`terraform.exe validate`**

O comando `terraform fmt` atualiza automaticamente as configurações no diretório atual para melhor legibilidade e consistência. O Terraform imprimirá os nomes dos arquivos que foram modificados, se houver algum.
Você também pode garantir que sua configuração seja sintaticamente válida e internamente consistente usando o comando `terraform validate`.

**`terraform.exe plan`** e **`terraform.exe apply`**

O comando `terraform plan` é uma etapa crítica ao trabalhar com o Terraform, pois ele desempenha um papel importante na previsão e no controle das alterações que serão aplicadas à sua infraestrutura na nuvem.

#### Análise da Configuração Atual e do Estado da Infraestrutura

O Terraform começa comparando a configuração atual definida em seus arquivos com o estado atual da infraestrutura (armazenado no arquivo de estado, geralmente chamado terraform.tfstate). Isso inclui informações sobre quais recursos estão atualmente em execução na nuvem.

#### Cálculo das Diferenças

O Terraform determina as diferenças entre o estado atual da infraestrutura e a configuração desejada. Ele identifica quais recursos devem ser criados, modificados ou removidos para que a infraestrutura atenda à configuração definida em seus arquivos.

#### Plano de Execução

Com base nas diferenças identificadas, o Terraform gera um "plano de execução". Este é um resumo detalhado das alterações propostas, incluindo a criação de novos recursos, a modificação de recursos existentes e a exclusão de recursos obsoletos.

#### Saída do Plano

O Terraform exibe na tela uma lista das alterações propostas, identificando recursos que serão adicionados, modificados ou excluídos. Ele fornece informações detalhadas, como os nomes dos recursos, seus tipos e quais ações serão realizadas.

#### Revisão do Plano

Antes de aplicar as alterações, é altamente recomendável revisar o plano de execução. Isso permite que você compreenda o impacto das mudanças e verifique se tudo está conforme o esperado.

#### Decisão de Aplicação

Com base na revisão do plano, você decide se deseja prosseguir com as alterações. Se o plano corresponder ao que você espera, você pode usar o comando `terraform apply` para aplicar as alterações à infraestrutura.

#### Controle de Alterações

O plano de execução é uma etapa de controle essencial para garantir que não haja alterações não planejadas na infraestrutura. Isso ajuda a evitar problemas e a manter a estabilidade da infraestrutura.

**`terraform.exe destroy`**

O comando `terraform destroy` é usado para desfazer e remover todos os recursos provisionados pela configuração do Terraform em sua infraestrutura na nuvem.

#### Identificação dos Recursos

O Terraform consulta o arquivo de estado (normalmente terraform.tfstate) para determinar quais recursos foram criados e sua configuração atual. Ele usa o estado para saber quais recursos deve destruir.

#### Desativação de Recursos

O Terraform inicia o processo de desativação, que envolve a remoção ordenada dos recursos. Isso pode incluir a exclusão de instâncias de servidor, bancos de dados, redes, armazenamento e outros recursos definidos na configuração do Terraform.

#### Confirmação de Ação

Antes de executar completamente a ação de destruição, o Terraform geralmente pede uma confirmação para garantir que você realmente deseja prosseguir. Isso é uma medida de segurança importante, pois a destruição de recursos é irreversível.

Com esses comandos essenciais, você pode gerenciar sua infraestrutura de maneira eficiente e controlada.

## Pré-Requisitos para Usar o Terraform na AWS: Caso Windows

Antes de começar a utilizar o Terraform para gerenciar sua infraestrutura na AWS, é importante configurar os pré-requisitos corretamente. Aqui estão os passos recomendados, especialmente para usuários do Windows:

**1. Instalar o Terraform via Chocolatey (Chocolatey é um gerenciador de pacotes para Windows)**

O Chocolatey simplifica a instalação do Terraform e configura automaticamente o ambiente. Para fazer isso, abra o prompt de comando como administrador e execute os seguintes comandos:

```choco install terraform ```

Isso instalará o Terraform e configurará as variáveis de ambiente para que você possa usar os comandos do Terraform diretamente no prompt.

**2. Instalar o AWS CLI (Command Line Interface)**

O AWS CLI é uma ferramenta fundamental para gerenciar a configuração da sua conta AWS. Você pode instalá-lo também via Chocolatey usando o seguinte comando:

```choco install awscli```

Isso instalará o AWS CLI, uma ferramenta fundamental para gerenciar a configuração da sua conta AWS.

**3. Configurar suas Credenciais AWS**

Após a instalação, é necessário configurar suas credenciais da AWS para autenticar o acesso aos serviços AWS. Você pode fazer isso executando o seguinte comando no prompt:

```aws configure```

Esse comando solicitará que você insira suas credenciais de acesso da AWS, incluindo a chave de acesso e a chave secreta, bem como a região padrão e o formato de saída.

Agora, você está pronto para utilizar o Terraform na AWS e gerenciar sua infraestrutura de maneira eficaz.

## Crie um Usuário IAM na AWS

Para fins de segurança, crie um usuário no AWS Identity and Access Management (IAM) com as políticas e permissões necessárias para as operações que você planeja realizar. Anexe as políticas relevantes a este usuário.

Ao seguir esses passos, você estará pronto para começar a usar o Terraform para gerenciar sua infraestrutura na AWS. Com o Terraform e as configurações adequadas da AWS CLI, você pode criar e gerenciar recursos de maneira eficiente e segura. Certifique-se de revisar e ajustar as políticas de segurança conforme necessário para atender aos requisitos de seu projeto.

### Documentação para Terraform

Para uma fonte confiável de informações detalhadas sobre o Terraform e um guia passo a passo sobre como começar a trabalhar com o Terraform na AWS, recomenda-se consultar o tutorial ["Get Started - AWS"](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) fornecido pela HashiCorp, a equipe por trás do Terraform. 

Este tutorial oferece uma visão geral abrangente do Terraform, incluindo instalação, configuração e execução de comandos essenciais. Ele é uma excelente referência para ajudá-lo a dar os primeiros passos com o Terraform e a criar sua infraestrutura na AWS de maneira eficiente e segura.

