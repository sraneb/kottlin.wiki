# Bom para começar esse foi o code usado





`import java.util.Scanner

fun main() {
    val scanner = Scanner(System.`in`)

    println("Digite seu nome:")
    val nome = scanner.nextLine()

    println("Olá, $nome! Digite o primeiro número:")
    val numero1 = scanner.nextDouble()

    println("Digite o segundo número:")
    val numero2 = scanner.nextDouble()

   val resultado = numero1 + numero2

    println("A soma de $numero1 e $numero2 é igual a $resultado")
}`

1. O primeiro comando usado foi a `"main()"`
A função "main()" é o ponto de entrada de qualquer programa Kotlin. É aqui que o programa começa a ser executado. Tudo o que você quer que seu programa faça deve ser colocado dentro desta função.

2. Scanner(System.in): Esta linha cria um objeto Scanner que permite ler entradas do usuário a partir da entrada padrão (System.in). O Scanner é usado para capturar dados inseridos pelo usuário.

3.  println("Digite seu nome:"): Esta linha exibe uma mensagem na tela, pedindo ao usuário que digite seu nome.

4.  val nome = scanner.nextLine(): Esta linha lê a entrada do usuário usando o Scanner e armazena o nome inserido na variável nome.

5.  println("Olá, $nome! Digite o primeiro número:"): Esta linha exibe uma mensagem de saudação usando o nome fornecido pelo usuário e solicita que o usuário digite o primeiro número.

6. val numero1 = scanner.nextDouble(): Esta linha lê o primeiro número inserido pelo usuário usando o Scanner e o armazena na variável numero1.  

7.  println("Digite o segundo número:"): Esta linha solicita ao usuário que digite o segundo número.

8.  val numero2 = scanner.nextDouble(): Esta linha lê o segundo número inserido pelo usuário e o armazena na variável numero2.

9. val resultado = numero1 + numero2: Aqui, calculamos a soma dos dois números e armazenamos o resultado na variável resultado.

10. 'println("A soma de $numero1 e $numero2 é igual a $resultado"): Finalmente, esta linha exibe a soma dos números na tela, utilizando os valores de numero1, numero2 e resultado. O $ é usado para incorporar os valores das variáveis nas strings.

 