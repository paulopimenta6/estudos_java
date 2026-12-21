# Estudos de Java

Reuni aqui **45 exercícios de console** e **15 projetos** que desenvolvi para estudar Java. Os exemplos vão da leitura de dados com `Scanner` à troca de mensagens entre aplicações com sockets e Apache Kafka.

**[Índice dos exercícios com entradas e resultados](docs/exercicios.md)** · **[Guia de redes, aplicações web e Kafka](docs/projetos.md)**

## Por onde começar

| Tema | Exercícios | Exemplo |
| --- | --- | --- |
| [Fundamentos](docs/exercicios.md#fundamentos) | 01 a 07 | Calcular o total de uma compra |
| [Condicionais](docs/exercicios.md#condicionais) | 08 a 15 | Calcular a duração de um intervalo que atravessa a meia-noite |
| [Repetição e recursão](docs/exercicios.md#repetição-e-recursão) | 16 a 25 | Calcular um fatorial |
| [Classes e métodos](docs/exercicios.md#classes-e-métodos) | 26, 27, 30 e 31 | Representar um retângulo e calcular sua diagonal |
| [Vetores, listas e matrizes](docs/exercicios.md#vetores-listas-e-matrizes) | 32 a 43 | Encontrar os vizinhos de um elemento em uma matriz |
| [Enumerações e composição](docs/exercicios.md#enumerações-e-composição) | 44 a 47 | Montar um pedido com cliente, itens e valor total |

## Como executar

Para os exercícios numerados, basta um **JDK 21** com `java` e `javac` disponíveis no terminal. Os comandos abaixo partem da raiz do repositório após a clonagem.

```sh
git clone https://github.com/paulopimenta6/estudos_java.git
cd estudos_java
```

### Um arquivo só

Execute o [exercício 23](exercicioJava23/src/exerciciojava23/ExercicioJava23.java) e digite `5` quando o programa pedir o valor de N.

```sh
java exercicioJava23/src/exerciciojava23/ExercicioJava23.java
```

O programa imprime `O fatorial de 5 e 120`.

### Várias classes

O [exercício 26](exercicioJava26/src) usa uma classe auxiliar em `entities`. A opção `-sourcepath` informa ao compilador onde procurá-la, e `-d` separa as classes compiladas por exercício.

```sh
javac -encoding UTF-8 -d out/26 -sourcepath exercicioJava26/src exercicioJava26/src/exerciciojava26/ExercicioJava26.java
java -cp out/26 exerciciojava26.ExercicioJava26
```

Digite `3` para a largura e `4` para a altura. A área será 12, o perímetro 14 e a diagonal 5.

**Compile uma pasta por vez.** Projetos independentes reutilizam nomes como `entities.Pessoa` e `application.Program`. Para adaptar o comando, use o arquivo indicado no [índice](docs/exercicios.md) e respeite as maiúsculas e minúsculas da declaração `package`.

## Outros projetos

| Projeto | O que explorar |
| --- | --- |
| [Maior número](maior_numero/maior_numero/src) e [soma de vetores](soma_vetores/soma_vetores/src) | Localizar o maior valor e somar dois vetores posição a posição |
| [Ordenação de produtos](br.com.alura.algoritmos/src/br/com/alura/algoritmos) | Acompanhar a seleção do menor preço e a troca dos elementos no vetor |
| [Conta bancária](Program/src) | Criar uma conta, fazer depósitos e saques e observar o saldo |
| [Sockets e threads](docs/projetos.md#sockets-e-threads) | Testar sete exemplos de cliente e servidor TCP, incluindo transferência de arquivos e clientes Swing |
| [Aplicações web](docs/projetos.md#aplicações-web) | Explorar uma calculadora com EJB, um jogo de soma com ranking e um recurso REST |
| [Apache Kafka](docs/projetos.md#apache-kafka) | Produzir dez mensagens e observar a partição e o deslocamento de cada registro no consumidor |

Na IDE, abra a pasta que contém o `pom.xml` para projetos Maven ou o `build.xml` para projetos NetBeans com Ant. Nos exemplos sem esses arquivos, use `src` como raiz dos fontes. O [guia dos projetos](docs/projetos.md) indica as versões de Java e os serviços necessários para cada caso.
