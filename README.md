# Hotel-billing-system-
The Hotel Billing System is a Python-based console application designed to automate the calculation and generation of customer bills in a hotel. The system enables hotel staff to record customer details, track the services utilized by the guest, and compute the final charges automatically.

from datetime import datetime

class HotelFareCal:
    def __init__(self, rt=0, s=0, p=0, r=0, t=0, a=1800, name='', address='', cindate='', coutdate='', rno=101):
        print("\n\n*****WELCOME TO HEWING HOTEL*****\n")
        self.rt = rt
        self.r = r
        self.t = t
        self.p = p
        self.s = s
        self.a = a
        self.name = name
        self.address = address
        self.cindate = cindate
        self.coutdate = coutdate
        self.rno = rno

    def input_date(self, prompt="Enter a date (dd-mm-yyyy): "):
        while True:
            date_string = input(prompt)
            try:
                return datetime.strptime(date_string, "%d-%m-%Y").date()
            except ValueError:
                print("Invalid date format. Please use dd-mm-yyyy.")

    def inputdata(self):
        self.name = input("Enter your name: ")
        self.address = input("Enter your address: ")
        self.cindate = self.input_date("Enter check-in date (dd-mm-yyyy): ")
        self.coutdate = self.input_date("Enter check-out date (dd-mm-yyyy): ")
        print("Your room no.:", self.rno, "\n")

    def roomrent(self):
        print("We have the following rooms for you:-")
        print("1. Type A -> Rs 6000 per night")
        print("2. Type B -> Rs 5000 per night")
        print("3. Type C -> Rs 4000 per night")
        print("4. Type D -> Rs 3000 per night")

        choice = int(input("Enter your choice: "))
        nights = int(input("For how many nights did you stay? "))

        rates = {1: 6000, 2: 5000, 3: 4000, 4: 3000}

        if choice in rates:
            self.s = rates[choice] * nights
            print(f"You have opted room type {chr(64 + choice)}")
            print("Your room rent is =", self.s, "\n")
        else:
            print("Invalid room type chosen.\n")

    def restaurentbill(self):
        print("*****RESTAURANT MENU*****")
        menu = {
            1: ("Water", 20),
            2: ("Tea", 10),
            3: ("Breakfast Combo", 90),
            4: ("Lunch", 110),
            5: ("Dinner", 150),
            6: ("Exit", 0)
            }
        while True:
            for k, v in menu.items():
                print(f"{k}. {v[0]} -> Rs {v[1]}")
            choice = int(input("Enter your choice: "))
            if choice == 6:
                break
            elif choice in menu:
                quantity = int(input("Enter quantity: "))
                self.r += menu[choice][1] * quantity
            else:
                print("Invalid option!")
        print("Total food cost = Rs", self.r, "\n")

    def laundrybill(self):
        print("*****LAUNDRY MENU*****")
        menu = {
            1: ("Shorts", 3),
            2: ("Trousers", 4),
            3: ("Shirt", 5),
            4: ("Jeans", 6),
            5: ("Girlsuit", 8),
            6: ("Exit", 0)
        }
        while True:
            for k, v in menu.items():
                print(f"{k}. {v[0]} -> Rs {v[1]}")
            choice = int(input("Enter your choice: "))
            if choice == 6:
                break
            elif choice in menu:
                quantity = int(input("Enter quantity: "))
                self.t += menu[choice][1] * quantity
            else:
                print("Invalid option!")
        print("Total laundry cost = Rs", self.t, "\n")

    def gamebill(self):
        print("*****GAME MENU*****")
        menu = {
            1: ("Table Tennis", 60),
            2: ("Bowling", 80),
            3: ("Snooker", 70),
            4: ("Video Games", 90),
            5: ("Pool", 50),
            6: ("Exit", 0)
        }
        while True:
            for k, v in menu.items():
                print(f"{k}. {v[0]} -> Rs {v[1]}")
            choice = int(input("Enter your choice: "))
            if choice == 6:
                break
            elif choice in menu:
                hours = int(input("Enter number of hours: "))
                self.p += menu[choice][1] * hours
            else:
                print("Invalid option!")
        print("Total game bill = Rs", self.p, "\n")

    def display(self):
        print("*****HOTEL BILL*****")
        print("Customer details:")
        print("Name:", self.name)
        print("Address:", self.address)
        print("Check-in date:", self.cindate)
        print("Check-out date:", self.coutdate)
        print("Room no.:", self.rno)
        print("Room rent:", self.s)
        print("Restaurant bill:", self.r)
        print("Laundry bill:", self.t)
        print("Game bill:", self.p)
        self.rt = self.s + self.r + self.t + self.p
        print("Sub total:", self.rt)
        print("Additional service charges:", self.a)
        print("Grand total:", self.rt + self.a, "\n")
        self.rno += 1

def main():
    hotel = HotelFareCal()
    while True:
        print("1. Enter Customer Data")
        print("2. Calculate Room Rent")
        print("3. Calculate Restaurant Bill")
        print("4. Calculate Laundry Bill")
        print("5. Calculate Game Bill")
        print("6. Show Total Cost")
        print("7. Exit")

        choice = int(input("Enter your choice: "))
        if choice == 1:
            hotel.inputdata()
        elif choice == 2:
            hotel.roomrent()
        elif choice == 3:
            hotel.restaurentbill()
        elif choice == 4:
            hotel.laundrybill()
        elif choice == 5:
            hotel.gamebill()
        elif choice == 6:
            hotel.display()
        elif choice == 7:
            print("Thank you for visiting!")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    main()

