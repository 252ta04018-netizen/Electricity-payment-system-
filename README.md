print("=== Electricity Payment System ===")

name = input("Enter customer name: ")
units = int(input("Enter electricity units: "))

if units <= 100:
    bill = units * 2
elif units <= 200:
    bill = (100 * 2) + ((units - 100) * 3)
else:
    bill = (100 * 2) + (100 * 3) + ((units - 200) * 5)

print("\nCustomer Name:", name)
print("Units Consumed:", units)
print("Electricity Bill: ₹", bill)

payment = int(input("Enter payment amount: "))

if payment >= bill:
    print("Payment Successful")
    print("Thank you!")
else:
    print("Insufficient payment")
