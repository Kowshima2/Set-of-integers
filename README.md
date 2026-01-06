# Set-of-integers
count = int(input("Enter the count of numbers: "))

total = 0
for i in range(count):
    x = int(input("Enter an integer: "))
    total = total + x

avg = total / count
print("The average is:", avg)

output:
Enter the count of numbers: 3
Enter an integer: 4
Enter an integer: 5
Enter an integer: 6
The average is: 5.0
