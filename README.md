<h2> Calculadora Portugol </h2>
<p> Sistema de Calculadora em portugol usando
  (Escreva, Leia e Váriaveis)
</p>

Código da calculadora:
programa
{
	funcao inicio()
	{
		real num1, num2, resultado
		caracter operacao

		escreva("Número 1: ")
		leia(num1)
		escreva("Operação (+ - * /): ")
		leia(operacao)
		escreva("Número 2: ")
		leia(num2)

		escolha (operacao)
		{
			caso '+': resultado = num1 + num2 pare
			caso '-': resultado = num1 - num2 pare
			caso '*': resultado = num1 * num2 pare
			caso '/': 
				se (num2 != 0) resultado = num1 / num2 
				senao { escreva("Erro: Divisão por zero") retorne }
				pare
			caso contrario: 
				escreva("Operação Inválida") retorne
		}

		escreva("Resultado: ", resultado)
	}
}
