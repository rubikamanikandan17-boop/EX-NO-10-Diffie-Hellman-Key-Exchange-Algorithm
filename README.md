# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:

#include <stdio.h>

int power(int base, int exp, int mod)
{
    int result = 1;

    for (int i = 0; i < exp; i++)
    {
        result = (result * base) % mod;
    }

    return result;
}

int main()
{
    int p, g, a, b, x, y, ka, kb;

    printf("********** Diffie-Hellman Key Exchange Algorithm **********\n");

    printf("\nEnter a prime number P: ");
    scanf("%d", &p);
    printf("The value of P: %d\n", p);

    printf("Enter a primitive root G for P: ");
    scanf("%d", &g);
    printf("The value of G: %d\n", g);

    printf("\nEnter the private key for Alice (a): ");
    scanf("%d", &a);

    x = power(g, a, p);
    printf("The public key for Alice (x = G^a mod P): %d\n", x);

    printf("Enter the private key for Bob (b): ");
    scanf("%d", &b);

    y = power(g, b, p);
    printf("The public key for Bob (y = G^b mod P): %d\n", y);

    ka = power(y, a, p);
    kb = power(x, b, p);

    printf("\nShared secret key for Alice (ka = y^a mod P): %d\n", ka);
    printf("Shared secret key for Bob (kb = x^b mod P): %d\n", kb);

    if (ka == kb)
        printf("\nDiffie-Hellman Key Exchange successful. Both parties share the same key.\n");
    else
        printf("\nKey Exchange Failed.\n");

    return 0;
}

## Output:


<img width="1917" height="788" alt="image" src="https://github.com/user-attachments/assets/f74e35b3-d4bf-4542-b9b0-11ff874d2694" />

## Result:
  The program is executed successfully

