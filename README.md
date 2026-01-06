# check-whether-palindrome-number-or-not-30-100
print("Enter the Number: ")
num = int(input())

rev = 0
temp = num

while temp > 0:
    rem = temp % 10
    rev = rem + (rev * 10)
    temp = temp // 10

if rev == num:
    print("\nIt is a Palindrome Number")
else:
    print("\nIt is not a Palindrome Number")
   
    Enter the Number: 
121

It is a Palindrome Number

