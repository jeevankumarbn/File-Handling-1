friends = list(input("Enter 3 friend names: ").split())

with open("friends.txt", "w") as file:
    for friend in friends[:3]:
        file.write(f"{friend}\n")
