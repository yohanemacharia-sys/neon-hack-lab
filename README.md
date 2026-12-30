<!DOCTYPE html>
<html>
<head>
  <title>Neon Hack Lab</title>
</head>
<body>
  <h1>Welcome to Neon Hack Lab!</h1>
  <p>My first website is live.</p>
</body>
</html>
<header></header>
name = input("What is your name? ")
print(f"Hello, {name}!")

numbers = [10, 20, 30]
print("Total:", sum(numbers))
// Changes text when a button is clicked
function greetUser() {
  const heading = document.querySelector("h1");
  heading.textContent = "Thanks for clicking!";
}import random

secret_number = random.randint(1, 10)
guess = int(input("Guess a number between 1 and 10: "))

if guess == secret_number:
    print("You got it right!")
else:
    print(f"Wrong! The number was {secret_number}.")

