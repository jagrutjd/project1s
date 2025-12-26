# Password Generator Project
# Import required modules
import random
import string

# STEP 1: Store all possible characters
# string.ascii_letters -> a-z and A-Z
# string.digits -> 0-9
# string.punctuation -> special characters
characters = list(string.ascii_letters + string.digits + string.punctuation)

# STEP 2: Take user input for password length
length = int(input("Enter the desired password length: "))

# STEP 3: Shuffle the character list
random.shuffle(characters)

# STEP 4: Generate password
password = []

for i in range(length):
    # Select a random character from the list
    password.append(random.choice(characters))

# STEP 5: Shuffle password characters again
random.shuffle(password)

# Convert list to string
final_password = ''.join(password)

# STEP 6: Print the generated password
print("Generated Password:", final_password)
