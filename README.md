# Minha-calculadora-em-Python



numero1 = float (input("digite o primeiro número:"))
numero2 = float (input("digite o segundo número:"))

print ("escolha a operação:")
print("1 - soma")
print("2 - subtração")
print("3 - multiplicação")
print("4 - divisão")

operação= input("digite o número da operação desejada:")

if operação == "1":
   resultado = numero1 + numero2
   print(f"resultado da soma: {resultado}")
elif operação == "2":
   resultado = numero1 - numero2
   print(f"resultado da subtração: {resultado}")   
elif operação == "3":
   resultado = numero1 * numero2
   print(f"resultado da multiplicação: {resultado}")      
elif operação == "4":
   resultado = numero1 / numero2
   print(f"resultado da divisão: {resultado}")      

