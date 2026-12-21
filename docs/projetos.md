# Redes, aplicações web e Kafka

[Voltar ao início](../README.md) · [Exercícios de console](exercicios.md)

Os comandos usam a raiz do repositório como diretório de trabalho. Para conferir qual JDK o Maven está usando, execute `mvn -version`.

## Sockets e threads

Inicie o servidor antes do cliente. Use um exemplo por vez, pois alguns compartilham portas. Para os clientes Swing, use um ambiente com interface gráfica.

| Projeto | Servidor | Cliente | Porta TCP | Experimento |
| --- | --- | --- | --- | --- |
| [LocalHost01](../LocalHost01/src/ServidorBasico) | `ServidorBasico.ServidorBasico` | `ServidorBasico.ClienteBasico` | 1234 | Receber mensagens até o marcador `EOT` |
| [LocalHost02](../LocalHost02/src/ReceiveFile) | `ReceiveFile.ReceiveFile` | `ReceiveFile.SendFile` | 1234 e 1235 | Separar controle e dados na transferência de arquivos |
| [Projeto01 – Socket](../Projeto01%20-%20Socket/src/local/redes) | `local.redes.Servidor` | `local.redes.Cliente` | 55001 | Validar o formato e os dígitos de um CPF |
| [Projeto02 – Objetos](../Projeto02%20-%20Objetos/src/local/redes) | `local.redes.Servidor` | `local.redes.FormCliente` | 50000 | Enviar um objeto `Pessoa` pelo formulário Swing |
| [Projeto03 – MultiplasConexoes](../Projeto03%20-%20MultiplasConexoes/src) | `Servidor` | `Cliente` | 50000 | Converter uma frase em maiúsculas em uma thread por conexão |
| [ServidorMulti](../servidorMultiThread/ServidorMulti/src) | `ServidorMulti` | `ClienteMulti` | 1234 | Acompanhar uma contagem regressiva por cliente |
| [Projeto5 – Threads](../NetBeansProjects/Projeto5%20-%20Threads) | `local.redes.Servidor` | `local.redes.Cliente` | 50000 | Enviar vários objetos por conexão em clientes Swing simultâneos |

Use uma rede de testes isolada e dados fictícios. Em `LocalHost02`, rode o receptor em uma pasta vazia, separada da origem. Ele grava o arquivo no diretório de execução e pode sobrescrever outro de mesmo nome. Para encerrá-lo, execute `ReceiveFile.ReceiveFileShutdown`.

### Teste em dois terminais

Os projetos 01, 02 e 03 têm configurações do NetBeans para Java 6. Para usar o JDK 21, compile diretamente com `javac`. No primeiro terminal, compile e inicie o servidor do projeto 01.

```sh
javac -encoding UTF-8 -d out/socket "Projeto01 - Socket"/src/local/redes/*.java
java -cp out/socket local.redes.Servidor
```

Quando aparecer `Aceitando conexao...`, abra outro terminal na raiz do repositório e inicie o cliente.

```sh
java -cp out/socket local.redes.Cliente
```

Digite `123`. O cliente deve exibir `Resultado da validacao: CPF inválido!`. O servidor atende uma conexão e termina. Para repetir, execute novamente o servidor e depois o cliente.

### Projeto5 com Maven

O [POM](../NetBeansProjects/Projeto5%20-%20Threads/pom.xml) define Java 19. Use o JDK 21 e o Maven 3.9 para compilar. Inicie cada classe da tabela em um terminal separado usando a pasta `target/classes` do projeto no classpath.

```sh
mvn -f "NetBeansProjects/Projeto5 - Threads/pom.xml" package
java -cp "NetBeansProjects/Projeto5 - Threads/target/classes" local.redes.Servidor
```

```sh
java -cp "NetBeansProjects/Projeto5 - Threads/target/classes" local.redes.Cliente
```

## Aplicações web

Os dois projetos Maven abaixo compilam para Java 11 e geram arquivos `.war` em suas respectivas pastas `target/`. Para acessar as rotas, implante cada WAR em um servidor compatível e acrescente a rota ao caminho de contexto definido no servidor.

```sh
mvn -f MeuProjetoJakarta/pom.xml package
mvn -f home/ubuntu/Jogo_soma_ranking_Paulo_Pimenta/ranking-ejb/pom.xml package
```

- **[MeuProjetoJakarta](../MeuProjetoJakarta)** usa Jakarta EE 10. A requisição `GET /resources/jakartaee10` deve retornar `ping Jakarta EE`.
- **[Jogo de soma](../home/ubuntu/Jogo_soma_ranking_Paulo_Pimenta/ranking-ejb)** usa um servlet em `/ranking` para exibir perguntas de soma e um ranking em memória. O POM usa Java EE 8 (`javax.*`), enquanto `beans.xml` e `persistence.xml` usam esquemas Jakarta. Confira a compatibilidade desses descritores com o servidor antes da implantação.

A **[calculadora EJB](../EJB_ATV05_PauloPimenta)** reúne a interface remota em `CalcInterface`, a implementação e o formulário JSF em `CalcWeb`. Para executá-la, configure um projeto Jakarta EE com EJB, CDI e Faces na IDE, inclua os dois diretórios `src` e use `CalcWeb/web` como raiz web. A pasta contém os fontes sem um descritor de compilação próprio.

## Apache Kafka

O [projeto Kafka](../meu-projeto-kafka) usa **JDK 23** e Maven. Para trocar mensagens, disponibilize um broker em `localhost:9092` com o tópico `meu-topico`.

Compile o projeto e inicie o consumidor no primeiro terminal.

```sh
mvn -f meu-projeto-kafka/pom.xml package
mvn -f meu-projeto-kafka/pom.xml exec:java -Dexec.mainClass=com.mystudies.meu.projeto.kafka.ConsumidorKafka
```

Em outro terminal, execute o produtor.

```sh
mvn -f meu-projeto-kafka/pom.xml exec:java -Dexec.mainClass=com.mystudies.meu.projeto.kafka.ProdutorKafka
```

O produtor envia de `Mensagem 0` a `Mensagem 9`. O consumidor usa o grupo `meu-grupo` e exibe a mensagem, a partição e o offset. Encerre-o com `Ctrl+C`. Os comandos indicam as classes explicitamente porque o valor padrão de `exec.mainClass` no POM aponta para uma classe ausente.
