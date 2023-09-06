# games-database/api
![logo](https://github.com/DavidGaleno/games-database-API/assets/92187957/44a84017-1034-4007-a88b-c48fd93f561f)

# Stacks

## Python
![download](https://github.com/DavidGaleno/games-database-API/assets/92187957/b379cd08-3bf6-42cf-b87e-308e37916244)


### O que é?
Python é uma linguagem de programação de alto nível, dinâmica, interpretada, modular, multiplataforma e orientada a objetos. A linguagem possui código aberto e a utilização é gratuita, rodando em praticamente qualquer sistema operacional.

### Vantagens
- É uma linguagem fácil de ler e entender.

- É uma linguagem interpretada, ou seja, o código é executado linha por linha.

- É uma linguagem multiplataforma, pode ser utilizada para Windows, Mac, Linux, Android.

- O fato da linguagem ser Open Source significa que você pode baixar o código-fonte, modificar e até distribuir sua versão do Python.

### Desvantagens
- Geralmente linguagens interpretadas são mais lentas, o Python também faz parte desse grupo.
- A camada de acesso ao Banco de dados do Python ainda é inferior em relação a outras linguagens de programação populares.
## FastAPI
![fastapi](https://github.com/DavidGaleno/games-database-API/assets/92187957/2e183e62-0fbc-4ff2-a43e-55dfff99ce30)

### O que é?
FastAPI é um framework Python focado no desenvolvimento de API'S, tem como principais características ser moderno, rápido e simples. Apesar de ser novo, esse framework não é inferior aos outros frameworks que já estão há mais tempo no mercado, como o Django ou Flask.

### Vantagens
Dentre as vantagens do FastAPI, podemos destacar:
- Rapidez: alta performance, equivalente ao NodeJS e Go.

- Intuitivo: auto-complete em todos os lugares, isso quer dizer menos tempo gasto debugando.

- Fácil: projetado para ser fácil de aprender e usar. Menos tempo lendo documentação.

- Baseado em padrões: baseado em (e totalmente compatível com) os padrões abertos para APIs.  

#### Velocidade

Quando comparado com outros frameworks para construção de APIs RESTful, o FastAPI se sobressai na velocidade, como mostra esse gráfico no website TechEmpower
[![comparaçãoFramworks](https://github.com/DavidGaleno/games-database-API/assets/92187957/06466a3a-7816-4aa7-8dd5-ed2a753ebbdb)](https://www.techempower.com/benchmarks/#section=data-r21&f=zhb2t3-zik0zj-zik0zj-zik0zj-zik0zj-zik0zj-zik0zj-ziimf3-zik0zj-zik0zj-zik0zj-zik0zj-zik0zj-35r)
<sub>Clique na imagem para acessar a pesquisa</sub>

#### Assincronismo

O Flask funciona de forma síncrona: Ele cria uma fila de requisições, onde necessita finalizar uma para iniciar a outra
Já o FastAPI cria uma <i>pool</i> de requisições: Ele realiza elas de forma simultânea, retornando cada uma separadamente assim que finalizadas

### Desvantagens

#### Não suporta o <i>singleton</i>

o FastAPI não permite criar uma instância única de uma variável para acesso ao banco de dados. É necessário criar uma instância para cada requisição;

### Fontes
<a href="https://dev.to/fuadrafid/fastapi-the-good-the-bad-and-the-ugly-20ob">Dev.To - FastAPI - The Good, the bad and the ugly.</a>

## MySQL
![logo-mysql-mysql-and-moodle-elearningworld-5](https://github.com/DavidGaleno/games-database-API/assets/92187957/f15755f5-fb75-4fa4-b157-00ffc984a883)


### O que é?
O MySQL é um sistema gerenciador de banco de dados relacional de código aberto usado na maioria das aplicações gratuitas para gerir suas bases de dados. O serviço utiliza a linguagem SQL (Structure Query Language – Linguagem de Consulta Estruturada), que é a linguagem mais popular para inserir, acessar e gerenciar o conteúdo armazenado num banco de dados.
### Vantagens
- Custo: O MySQL é gratuito.

- Escalabilidade: O MySQL é capaz de lidar com grandes quantidades de dados e oferece suporte para replicação de dados e balanceamento de carga.

- Segurança: O MySQL é conhecido por sua segurança, e é frequentemente usado para armazenar informações confidenciais. Ele oferece recursos de autenticação, autorização e criptografia de dados que ajudam a manter os dados seguros.

- Suporte à comunidade: O MySQL é uma tecnologia de código aberto e tem uma comunidade de usuários ativa e engajada que oferece suporte, ferramentas e recursos úteis para outros usuários. 

- Fácil integração: O MySQL é compatível com muitas linguagens de programação e pode ser facilmente integrado com outras tecnologias.

### Desvantagens
- Complexidade: O MySQL pode ser complexo de configurar e manter, especialmente para usuários iniciantes. 

- Suporte comercial: Embora a comunidade de usuários do MySQL seja grande e ativa, o suporte comercial pode ser limitado. 

- Disponibilidade: Como com qualquer tecnologia, o MySQL não é infalível e pode experimentar problemas de disponibilidade.

- Desempenho: O desempenho do MySQL pode ser afetado por muitos fatores, incluindo o tamanho do banco de dados, a complexidade das consultas e a capacidade do hardware subjacente. Isso pode exigir ajustes e otimizações para obter o melhor desempenho possível.

- Limitações: O MySQL pode ter algumas limitações em relação a outras tecnologias de banco de dados, incluindo suporte para tipos de dados específicos e funcionalidades avançadas de análise de dados.

## SQLAlchemy
![download](https://github.com/DavidGaleno/games-database-API/assets/92187957/accb0758-e7aa-42dc-967f-0bacc0479659)

### O que é?
É uma biblioteca de mapeamento objeto-relacional SQL em código aberto desenvolvido para a linguagem de programação Python e disponibilizado sobre a licença MIT.
### Vantagens
- Abstração de Banco de Dados: O SQLAlchemy fornece uma camada de abstração sobre diferentes sistemas de gerenciamento de bancos de dados. Isso permite que escrever o código independente do banco de dados subjacente, tornando a mudança de banco de dados mais fácil no futuro.

- Mapeamento Objeto-Relacional (ORM): O SQLAlchemy oferece recursos de mapeamento objeto-relacional que permitem representar tabelas de banco de dados como classes Python. Isso facilita a manipulação de dados como objetos, tornando o código mais legível e mais próximo do paradigma orientado a objetos.

- Controle e Segurança: O SQLAlchemy ajuda a evitar injeções de SQL, pois oferece métodos para construir consultas de maneira segura, impedindo que os dados do usuário sejam interpretados como código SQL malicioso. Isso aumenta a segurança das suas consultas e protege contra vulnerabilidades.
### Desvantagens
- Complexidade Inicial: Para iniciantes, o SQLAlchemy pode ser um pouco complexo, especialmente ao lidar com recursos avançados, como consultas complexas ou mapeamentos personalizados. A curva de aprendizado inicial pode ser íngreme, mas os recursos fornecidos são poderosos.

- Desempenho: Embora o SQLAlchemy ofereça uma camada de abstração útil, essa abstração pode levar a algum overhead de desempenho em comparação com o uso direto de SQL. Consultas mais complexas podem ser menos eficientes em termos de desempenho quando comparadas a consultas SQL otimizadas manualmente.

- Documentação Extensa: A documentação do SQLAlchemy é extensa, refletindo sua natureza rica em recursos. Embora seja uma vantagem ter muitos recursos disponíveis, a quantidade de documentação pode ser esmagadora para os desenvolvedores, tornando necessário um investimento significativo de tempo para entender completamente todos os aspectos da biblioteca.

## Redis
![Logo-redis svg](https://github.com/DavidGaleno/games-database-API/assets/92187957/87f93533-d7fe-4f60-b90d-6276a64a898d)

### O que é?
O Redis é um sistema de armazenamento de dados em memória de código aberto, altamente escalável e de alto desempenho. Ele é classificado como um banco de dados em memória, o que significa que os dados são armazenados na memória principal do servidor, proporcionando acesso rápido e eficiente aos dados.

### Vantagens
- Alta Velocidade: O Redis armazena os dados em memória, o que permite tempos de acesso extremamente rápidos. Ele é capaz de fornecer latências muito baixas, tornando-o ideal para aplicações que precisam de respostas rápidas, como armazenamento em cache de dados frequentemente acessados.

- Suporte a Dados Complexos: O Redis é mais do que apenas um cache simples. Ele suporta uma variedade de estruturas de dados, como strings, listas, conjuntos, mapas (hashes), hiperloglogs e outros. Isso permite modelar e armazenar dados de formas flexíveis, tornando-o adequado para várias aplicações.

- Recursos Avançados: O Redis oferece recursos avançados, como replicação, clustering e persistência em disco opcional. Isso o torna uma escolha viável para aplicações que precisam de alta disponibilidade, escalabilidade e tolerância a falhas.
### Desvantagens
Tamanho Limitado pela Memória: Como o Redis armazena todos os dados na memória principal, o tamanho do conjunto de dados é limitado pela quantidade de memória disponível no servidor. Isso pode se tornar um problema para conjuntos de dados muito grandes.

Persistência e Durabilidade Opcionais: Por padrão, o Redis não persiste os dados no disco, o que significa que os dados armazenados em memória podem ser perdidos em caso de falha de energia ou reinicialização do servidor, a menos que a persistência seja configurada adequadamente.

Complexidade Operacional: Embora o Redis seja poderoso, a configuração e a operação de um cluster Redis podem ser complexas. O gerenciamento de nós, replicação e garantia de alta disponibilidade podem exigir conhecimentos avançados de sistemas distribuídos.

## Uvicorn
![download](https://github.com/DavidGaleno/games-database-API/assets/92187957/db3d9d85-a562-49f7-ad9a-7d856010bdf9)
 
### O que é?
É um servidor ASGI (Asynchronous Server Gateway Interface) de alto desempenho para aplicações web Python assíncronas. Ele é amplamente utilizado para hospedar e executar aplicativos Python baseados em estruturas assíncronas, como o FastAPI.

### Vantagens
- Alto Desempenho: O UVicorn é projetado para lidar com um grande número de conexões simultâneas de maneira eficiente. Ele utiliza a programação assíncrona para tratar múltiplas solicitações sem bloquear a execução, resultando em um desempenho significativamente melhor em comparação com servidores síncronos.

- Compatibilidade com Frameworks Assíncronos: UVicorn é especialmente adequado para frameworks assíncronos, como o FastAPI, que exploram a natureza assíncrona do Python para oferecer alto desempenho e baixa latência. Ele facilita a hospedagem e a execução dessas aplicações sem comprometer a eficiência.

### Desvantagens
- Uso Limitado em Aplicações Síncronas: O UVicorn é otimizado para aplicações assíncronas e pode não ser a melhor escolha para projetos baseados em bibliotecas e frameworks síncronos que utilizam a especificação WSGI.

- Complexidade Adicional: A programação assíncrona pode adicionar complexidade ao código e à depuração, especialmente para desenvolvedores que estão acostumados apenas com programação síncrona. Isso pode tornar o desenvolvimento mais desafiador em comparação com abordagens síncronas mais familiares.

## Insomnia
![insomnia](https://github.com/DavidGaleno/games-database-API/assets/92187957/87696beb-c3ba-4138-aa49-53945dcbb261)

### Vantagens
- Ótimo para pequenos projetos, com uma interface simplificada.
- Possui uma versão básica gratuita
- Código aberto

### Desvantagens
- Para criar uma conta, com o intuito de salvar suas requisições na nuvem, ou adquirir mais funcionalidades, é necessária adquirir uma versão paga. Dessa forma, na versão gratuita você só terá acesso aos dados localmente
- Em nível empresarial, é menos eficiente que outras ferramentas, como o POSTMAN