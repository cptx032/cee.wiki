# General Notes

# Templates
Templates of types: quero um arquivo pra dizer que eu tenho um tipo chamado “map” que herda de outro tipo chamado “linkedlist”, cujos capos são: char* key, e char* value.
O proprio linkedlist em si era bom ser definido por meio de um arquivo também, de tal maneira que eu consigo criar meus próprios templates.
O template em si ele pode herdar de algum outro e também criar mais funções.

Syntax Sugar
Seriam sintaxes especiais dentro do código em C, começando com o caractere “@” que indicariam algum tipo de substituição a ser feita. Exemplos: @namespace, @for item in linkedlist, @defer, @with, @decorator

Detalhes Tecnicos da implementação
- Diretiva #line faz com que o arquivo em C mapeia aquela linha a um outro arquivo, exemplo: #line 12 "my_custom_file.myc"
