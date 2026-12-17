# Sadhik.KVDC-PROJECT
KVDC-PROJECT1
n1=input("enter n1 name:")
q1=int(input("enter the quantity of n1:"))
p1=("enter the price of p1:")
n2=("enter n2 name:")
q2=int(input("enter the quantity of n2:"))
p2=("enter the price of p2:")
n3=("enter n3 name:")
q3=int(input("enter the quantity of n3:"))
p3=("enter the price of p3:")
subtotal=(q1*p1)+(q2*p2)+(q3*p3)
GST=subtotal*0.18
total=subtotal+GST
print(f"{n1}:Rs{p1:.2f}")
print(f"{n2}:Rs{p2:.2f}")
print(f"{n3}:Rs{p3:.2f}")
print(subtotal)
print(GST)
print(Total)
