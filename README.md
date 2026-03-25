# atividade-1

[Edit in StackBlitz next generation editor ⚡️](https://stackblitz.com/~/github.com/marialuizazacarias/atividade-1)

// --- Operadores Aritméticos ---

// 1. Soma
let num1 = 15;
let num2 = 10;
let soma = num1 + num2;
console.log(`A soma de ${num1} + ${num2} é: ${soma}`);

// 2. Subtração
let subtracao = 50 - 25;
console.log(`O resultado de 50 - 25 é: ${subtracao}`);

// 3. Multiplicação
let v1 = 5;
let v2 = 4;
let produto = v1 * v2;
console.log(`O produto de ${v1} * ${v2} é: ${produto}`);

// 4. Divisão
let divisao = 100 / 4;
console.log(`O quociente de 100 / 4 é: ${divisao}`);

// --- Operadores de Comparação (Relacionais) ---

// 5. Igualdade
let igualdade = 10 == 10;
console.log(`10 é igual a 10? ${igualdade}`);

// 6. Diferença
let nome1 = "João";
let nome2 = "Maria";
let diferenca = nome1 != nome2;
console.log(`Os nomes ${nome1} e ${nome2} são diferentes? ${diferenca}`);

// 7. Menor que
let menorQue = 5 < 10;
console.log(`5 é menor que 10? ${menorQue}`);

// 8. Maior que
let preco = 60;
let maiorQue = preco > 50;
console.log(`O preço ${preco} é maior que 50? ${maiorQue}`);

// 9. Menor ou Igual
let valor = 20;
let menorOuIgual = valor <= 20;
console.log(`O valor ${valor} é menor ou igual a 20? ${menorOuIgual}`);

// 10. Maior ou Igual
let idade = 20;
let maiorOuIgual = idade >= 18;
console.log(`A idade ${idade} é maior ou igual a 18? ${maiorOuIgual}`);

// --- Operador Ternário ---

// 11. Atribuição Condicional
let nota = 8;
let statusNota = nota >= 7 ? "Aprovado" : "Reprovado";
console.log(`Resultado: ${statusNota}`);

// 12. Verificação de Maioridade
let idadeUsuario = 16;
let status = idadeUsuario >= 18 ? "Adulto" : "Menor";
console.log(`Status do usuário: ${status}`);

// --- Template Literals ---

// 13. Placeholder
let nome = "Carlos";
console.log(`Olá, ${nome}!`);

// 14. Legibilidade
let produtoNome = "Teclado Mecânico";
let precoProd = 150.00;
let quantidade = 2;
console.log(`Compra: ${quantidade} unidades de ${produtoNome} por R$ ${precoProd.toFixed(2)} cada.`);

// 15. Mensagem Personalizada Completa
let nomePessoa = "Ana";
let idadePessoa = 17;
let classificacao = idadePessoa >= 18 ? "Maior de idade" : "Menor de idade";
let mensagem = `Olá, ${nomePessoa}. Você é ${classificacao} (${idadePessoa} anos).`;
console.log(mensagem);