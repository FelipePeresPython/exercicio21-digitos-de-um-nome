```python

print("digite seu nome completo")
nome=str(input("")).strip()
print(nome.upper())
print(nome.lower())
print(f"seu nome todo tem>>> {len(nome)-nome.count(" ")} digitos")
dividir=nome.split()
print(f"seu primeiro nome é>>> {dividir[0]}\ne tem>>> {len(dividir[0])} caracteres")
