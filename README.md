# Banking-Management-System-
accounts = {}

def create_account():
    acc = input("Enter Account Number: ")
    name = input("Enter Account Holder Name: ")

    if acc in accounts:
        print("Account already exists!")
    else:
        accounts[acc] = {
            "name": name,
            "balance": 0
        }
        print("Account created successfully!")

def deposit():
    acc = input("Enter Account Number: ")

    if acc in accounts:
        amount = float(input("Enter Deposit Amount: "))

        if amount > 0:
            accounts[acc]["balance"] += amount
            print("Amount deposited successfully!")
        else:
            print("Enter a valid amount.")
    else:
        print("Account not found!")

def withdraw():
    acc = input("Enter Account Number: ")

    if acc in accounts:
        amount = float(input("Enter Withdrawal Amount: "))

        if 0 < amount <= accounts[acc]["balance"]:
            accounts[acc]["balance"] -= amount
            print("Withdrawal successful!")
        else:
            print("Insufficient balance or invalid amount.")
    else:
        print("Account not found!")

def check_balance():
    acc = input("Enter Account Number: ")

    if acc in accounts:
        print("Account Holder:", accounts[acc]["name"])
        print("Available Balance:",
              accounts[acc]["balance"])
    else:
        print("Account not found!")

while True:
    print("\n===== BANKING MANAGEMENT SYSTEM =====")
    print("1. Create Account")
    print("2. Deposit Money")
    print("3. Withdraw Money")
    print("4. Check Balance")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        create_account()
    elif choice == "2":
        deposit()
    elif choice == "3":
        withdraw()
    elif choice == "4":
        check_balance()
    elif choice == "5":
        print("Thank you for using our banking system!")
        break
    else:
        print("Invalid choice!")
