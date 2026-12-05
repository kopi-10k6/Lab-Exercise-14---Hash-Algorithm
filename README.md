# Lab-Exercise-14---Hash-Algorithm

## Aim:

To implement the Hash Algorithm to convert an input message into a fixed-length hash value for ensuring data integrity and security.

## Procedure:
1. Start the program.
2. Get the input message from the user.
3. Select a suitable hash algorithm such as SHA-256.
4. Convert the input message into binary data.
5. Divide the message into fixed-size blocks for processing.
6. Apply the hash function to process the input data.
7. Generate a fixed-length hash value (message digest).
8. Display the generated hash value and stop the program.

## Program:
```
import hashlib

# Get input message
message = input("Enter the message: ")

# Convert message into bytes
data = message.encode()

# Generate hash value using SHA-512, for SHA-256 change sha256(data)
hash_object = hashlib.sha512(data)

# Display hash value
print("Original Message:", message)
print("Hash Value:", hash_object.hexdigest())
```
## Output
![alt text](image.png)
## Result:

Thus, the Hash Algorithm was successfully implemented, and a fixed-length hash value was generated for the given input message to ensure data integrity.