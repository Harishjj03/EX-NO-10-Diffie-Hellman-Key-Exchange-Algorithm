# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm
## Name:  HARISHBALA. J
## Reg no: 212224223002
## Date: 03.12.2026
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
```c
#include <stdio.h>

long long int mod_exp(long long int base, long long int exp, long long int mod) {
    long long int result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1)
            result = (result * base) % mod;
        exp = exp >> 1;
        base = (base * base) % mod;
    }
    return result;
}

int main() {
    long long int p, g, a, b, A, B, secretA, secretB;

    printf("Enter a large prime number (p): ");
    scanf("%lld", &p);

    printf("Enter a primitive root modulo p (g): ");
    scanf("%lld", &g);

    printf("Enter private key for Party A: ");
    scanf("%lld", &a);

    printf("Enter private key for Party B: ");
    scanf("%lld", &b);

    A = mod_exp(g, a, p);
    B = mod_exp(g, b, p);

    printf("Public Key of Party A: %lld\n", A);
    printf("Public Key of Party B: %lld\n", B);

    secretA = mod_exp(B, a, p);
    secretB = mod_exp(A, b, p);

    printf("Shared Secret Key computed by Party A: %lld\n", secretA);
    printf("Shared Secret Key computed by Party B: %lld\n", secretB);

    return 0;
}
```


## Output:

<img width="992" height="635" alt="image" src="https://github.com/user-attachments/assets/97ffc7a0-a9c3-4640-864f-da63f5dfc743" />


## Result:
  The program is executed successfully

