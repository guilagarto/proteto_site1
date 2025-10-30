# proteto_site1
Projeto site 1 teste = 

by Guilherme and Pablo
29/10/25

let idade = 19
if (idade >= 18){
  console.log("vaai chifrudo")
}else{
  console.log("la ele")
}

---------------------------------------

let opcao =5
if (opcao == 1){
  console.log("saldo em conta")
} else if(opcao ==2){
  console.log("cartao de credito")
  
}else if (opcao ==3){
  console.log("descontos indevidos")
}else
  {
    console.log("opção invalida")
  }


-----------------------------------------
let opcao = 5
switch (opcao){
  case 1: 
    console.log ("saldo em conta")
    break
  case 2:
    console.log("cartao de credito")
  break
    case 3:
    console.log("lascou")
    break
  default:
    console.log("opcao invalida")
}



---------------------------
let idade = 2
idade >=12 ? "maior de idade" : "menor de idade"


-----------------------
funções em Javascript
é um conjunto de atividades para realizar uma tarefa


function( entrada){
------------------------
return
}

-------------------------

function desligarTorneira(){
  console.log("desligar torneira")
}

desligarTorneira()


-------------------------
function calcularMedia(nota1, nota2){
  let totalNotas = nota1 + nota2
  let media = totalNotas / 2
  return media
}
let media = calcularMedia(9,5)
console.log(media)
