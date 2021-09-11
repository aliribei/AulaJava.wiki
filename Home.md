# Welcome to the AulaJava wiki!

##  Tipo de dados

###  Integer Types /Tipos inteiros

### **`Byte`**
Pode armazenar números inteiros de -128 a 127. pode ser usado em vez de outros tipos inteiros para economizar memória quando você tiver certeza de que o valor estará entre -128 e 127:
Exemplo: 
byte myNum = 100;
System.out.println(myNum);

### **` Short `**
Pode armazenar números inteiros de -32768 a 32767:
eXEMPLO: 
short myNum = 5000;
System.out.println(myNum);

### **`Int`**
Pode armazenar números inteiros de -2147483648 a 2147483647. Em geral, é o tipo preferido quando criamos variáveis ​​com um valor numérico.
eXEMPLO: 
int myNum = 100000;
System.out.println(myNum);

### **`Long`**
Pode armazenar números inteiros de -9223372036854775808 a 9223372036854775807. É usado quando int não é grande o suficiente para armazenar o valor. Observe que você deve terminar o valor com um "L":
Exemplo:
long myNum = 15000000000L;
System.out.println(myNum);


###   Tipos de ponto flutuante / Tipos de ponto flutuante
Você deve usar um tipo de ponto flutuante sempre que precisar de um número com um decimal, como 9,99 ou 3,14515.

### **`Float`**
Pode armazenar números fracionários de 3.4e − 038 a 3.4e + 038. Observe que você deve terminar o valor com um "f":
Exemplo:
float myNum = 5.75f;
System.out.println(myNum);

### **`Double`**
Pode armazenar números fracionários de 1,7e − 308 a 1,7e + 308. Observe que você deve terminar o valor com um "d":
Exemplo :
double myNum = 19.99d;
System.out.println(myNum);

### Referências:
***
[W3shool](https://www.w3schools.com/java/java_data_types.asp)