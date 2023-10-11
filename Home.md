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
O PostgreSQL é um sistema de gerenciamento de banco de dados objeto-relacional de uso geral, um dos mais avançados sistemas de banco de dados de código aberto. O PostgreSQL foi projetado para rodar em plataformas semelhantes ao UNIX. No entanto o PostgreSQL também foi projetado para ser portátil, para ser executado em diversas plataformas.
### Vantagens
- Licença de código aberto: O PostgreSQL é distribuído sob a Licença PostgreSQL, que é uma licença de código aberto.

- Multiplataforma: PostgreSQL está disponível em praticamente qualquer variante do Unix e Windows

- Desempenho sólido: O PostgreSQL é conhecido por seu desempenho sólido e capacidade de lidar com cargas de trabalho pesadas.

- Suporte à comunidade: O PostgreSQL é uma tecnologia de código aberto e tem uma comunidade de usuários ativa e engajada que oferece suporte, ferramentas e recursos úteis para outros usuários. 

- Extensibilidade: O PostgreSQL oferece suporte a extensões, o que permite que os desenvolvedores criem seus próprios tipos de dados, funções, operadores e agregados personalizados. Isso é útil para personalizar o banco de dados para atender a requisitos específicos.

### Desvantagens
- Complexidade: O PostgreSQL embora a extensibilidade seja uma vantagem, ela também pode tornar o PostgreSQL mais complexo de administrar. 

- Recursos de Replicação: Embora o PostgreSQL ofereça recursos de replicação, eles podem ser menos simples de configurar e usar em comparação com alguns outros sistemas de banco de dados, como o MySQL.

- Disponibilidade: Como qualquer tecnologia, o PostgreSQL não é infalível e pode experimentar problemas de disponibilidade.

- Requisitos de Recursos: Para aproveitar ao máximo os recursos do PostgreSQL, você pode precisar de hardware mais poderoso em comparação com sistemas de banco de dados menos avançados, o que pode resultar em custos mais altos.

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

## Entidades do projeto
Entidades são representações de um conjunto de informações sobre determinado conceito do sistema. Toda entidade possui atributos, que são informações que se referenciam a entidade. Cada uma das entidades terão um id e nome.

### Entidade Jogo

A entidade Jogo representa os jogos da aplicação terá esses atributos: 

name: str <br>
genre: Lista str <br>
franchise: str <br>
release_date: date <br>
developer: Lista str <br>
publisher: Lista str <br>

### Entidade Jogo Acionista

A entidade Jogo Acionista representa os jogos com informações específicas para acionistas:

custoProducao: Double <br>
custoMarketing: Double <br>
totalCopiasVendidas: Double <br>
totalCopiasFisicasVendidas: Double <br>
totalCopiasDigitaisVendidas: Double <br>
avaliacaoMedia: Double <br>

### Entidade Jogo Programador

A entidade Jogo Programador representa os jogos com informações específicas para programadores:

linguagemProgramacao: str <br>
engine: str <br>
antiCheatSoftware: str <br>
modelingSoftware: str <br>
requisitosMinimos: List[str] <br>
requisitosMaximos: List[str] <br>

### Entidade Jogo Fã

A entidade Jogo Fã representa os jogos com informações específicas para fãs:

trailer: str <br>
premiosTheGameAwards: List[str] <br>
linksCompras: List[str] <br>
expansoes: List[str] <br>
dcls: List[str] <br>
atores: List[str] <br>
roteiristas: List[str] <br>
desenvolvedores: List[str] <br>

### Entidade Gênero

A entidade gênero representará os gêneros de jogos, como Ação e Aventura, Horror, entre outros:

Ela terá os atributos:

name: str <br>

### Entidade Franquia

A entidade franquia representará as franquias de jogos, como Resident Evil, Silent Hill, entre outros

Ela terá os atributos:

name: str <br>


### Entidade Desenvolvedora

A entidade Desenvolverora representará as desenvolvedoras de jogos, como From Software, Blizzard, entre outros

Ela terá os atributos:

name: str <br>


### Entidade Publicadora

A entidade Publicadora representará as publicadoras de jogos, como Activision, Bandai Namco, entre outros

Ela terá os atributos:

name: str <br>
