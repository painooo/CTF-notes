# Understanding Cryptography by Christof Paar
```mermaid
graph TD
    Cryptology-->Cryptography;
    Cryptology-->Cryptanalysis;
    Cryptography-->SC[Symmetric Ciphers];
    Cryptography-->AC[Asymmetric Ciphers];
    Cryptography-->Protocols;
```
- Cryptography -> science of secret writing w/ the goal of hiding the meaning of the message
- Cryptanalysis -> science of breaking cryptosystems
- Symmetric Algorithms -> two parties have encryption and decryption functions in which they both share a secret key
    - All cryptography since until 1976 is based on symmetric algorithms
    - Widely used today for data encryption and integrity checks
- Asymmetric (Public-Key) Algorithms -> a user possesses the secret key as well as the public key
    - Introduced by Whitfield Diffie, Martin Hellman, and Ralph Merkle in 1976
    - Used for digital signatures, key establishment, and data encryption
- Protocols -> the application of cryptographic algorithms
    - Ex: TLS
- Hash functions share properties with symmetric algorithms
- Hybrid Schemes -> the use of multiple different cryptographic algorithms in a system

## Symmetric Cipher
- Known as symmetric cryptographic schemes *aka* symmetric-key *aka* secret-key *aka* single-key schemes/algorithms 
- Problem:
    - Two users Alice & Bob want to communicate over an insecure channel w/o anyone else listening no it
        - Channel -> a communication link
    - Bad guy Oscar is listening (eavesdropping) to the insecure channel
- Solution:
    - Symmetric cipher can be used where:
        - Alice -> x -> Encrypt(x, k) -> y -> Insecure Channel
        - Insecure Channel -> Bob -> y -> Decrypt(y, k) -> x
        - Insecure Channel -> Oscar -> y
        - Oscar only "hears" random characters
        - Both parties (Alice and Bob) needs to know the k (key)
            - In this system, there needs to be a secure channel to distribute the key (textbook will get into it later)
    - x -> plaintext/cleartext
    - y -> ciphertext
    - k -> key
    - Set of all possible keys is known as the key space
- > Both encryption & decryption functions should be publicly known as through peer review can the functions be strong
- > The only thing that should be secret is the key
- **The problem of transmitting a message securely is simply the the problem of transmitting and storing the key securely**

- The Substitution/Replacement Cipher:
    - Idea: substitue each letter of the alphabet with another one
    - Key: substitution table
    1. Attack - Brute-Force / Exhaustive Key Search
        - Testing all possible keys
        - Can result in false-positives
        - Is always possible against symmetric ciphers in principle
        - Is considered computationally secure if it takes too long
        - In this attack, we don't consider the structure of the cipher at all
    2. Attack - Letter Frequency Analysis
        - > The Substitution Cipher can easily be broken by an analytical attack as it maps the statistical properties of the plaintext into the ciphertext
        - Determine the frequency of each character & try to map that into the average frequency and structure
        - Note: a large key space doesn't matter in this attack
    - **Good ciphers hide statistical properties of the ciphertext to where is should appear random; large keyspace != strong encryption**

## Cryptanalysis
```mermaid
graph TD;
    Cryptanalysis-->CC[Classical Cryptanalysis];
    Cryptanalysis-->IA[Implementation Attacks];
    Cryptanalysis-->SE[Social Engineering];
    CC-->MA[Mathematical Analysis]
    CC-->Brute-Force
```
- Classical Cryptanalysis -> science of recovering plaintext x or key k from ciphertext y
- Implementation Attacks -> side-channel analysis to obtain the secret key
    - Measuring what happens to where the cryptographic algorithm is *implemented*
    - Most revelant when the attacker has physical access
- Social Engineering Attacks -> tricking humans to obtain the secret key
- (Attacks vary and are plenty)

- Kerckoffs' Principle -> a cryptosystem should be secure even if the attacker knows the algorithm (on a personal level :p) with exception to the key

## Modular Arithmetic
- A simple way of performing arithmetic in a finite set of integer
- Ex) A clock: 24hrs; we'll say something about the next x hours, but we never leave the set
- Consider the set of nine numbers: {0,1,2,3,4,5,6,7,8}
    - Regular arithmetic is acceptable as long as it's smaller than 9
        - 2\*3=6
        - 4+4=8
    - If the number were bigger than nine then we divide it by 9 and consider only the remainder
        - 8+4=12 -> 12/9 -> 1R3 -> 3
            - $8+4\equiv{3\mod9}$
- Definition: Modulo Operation
    - Let a, r, $m\in{Z}$, and m > 0
        - $a\equiv{r\mod{m}}$
        - m: modulus
        - r: remainder
        - Z: set of all integers
    - If m divides (a-r)
- Computation of the Remainder
    - Always possible to write $a\in{Z}$ in which:
        - $a=q*m+r$ for 0 <= r < m
        - Because $a-r=q*m$ (m divides (a-r)) -> $a\equiv{r\mod{m}}$
            - Note: $r\in{\{0,1,2,...,m-1\}}$
    - Ex) a=42, m=9
        - $42=4*9+6$
        - $42\equiv{6\mod{9}}$
- **The Remainder Is Not Unique**: given modulus m and number a, there are an infinite amount of valid remainders
    - Ex) Reduce 12 modulo 9
        - $12\equiv{3\mod{9}}$ -> 9|(12-3)
        - $12\equiv{21\mod{9}}$ -> 9|(12-21)
        - $12\equiv{-6\mod{9}}$ -> 9|(12-(-6))
        - "x|y": "x divides y"
        - The set of numbers ({...,-15,-6,3,12,15,...})formed is known as a *equivalence class*
            - For modulus 9, there are 8 other equivalence classes:
                - {...,-27,-18,-9,0,9,18,27,...}
                - {...,-26,-17,-8,1,10,19,28,...}
                - ...
                - {...,-19,-10,-1,8,17,26,35,...}
- **All Members of an Equivalence Class Behave Equivalently**
    - > For modulus m, it matters not which element from the class is chosen for a computation
    - The core operation of many practical public-key schemes is an exponentiation of the form $x^e\mod{m}$ in which x,e, & mare often very big numbers (we'll say 2048bits)
        - There are two ways of doing modular exponentiation (say we want to compute $3^8\mod{7}$)
            1. Straightfoward: $3^8=6561=2\mod{7}$ since $6561=937*7+2$
            2. Smarter:
                1. Perform partial exponentiation ($3^8 = 3^4 * 3^4 = 81 * 81$)
                2. Replace (81) by another member of the same equiv. class (4)
                3. $3^8=81x81\equiv{4x4=16\mod{7}}$ -> $16\equiv{2\mod{7}}$
                - **It is always a computational advantage to apply the modulo reduction whenever possible in order to keep the number small** 
                - Which remainder/member do we choose?
                    - By agreement: 0 <= r <= (m-1)
                    - Mathmatically: doesn't matter

- Integer Rings
    - The integer ring $Z_m$ consists of:
        1. The set $Z_m=\{0,1,2,...,m-1\}$
        2. Two operations: "+" & "*" for all $a,b\in{Z}$ such that:
            1. $a+b\equiv{c\mod{m}}$, ($c\in{Z_m}$)
            2. $a*b\equiv{d\mod{m}}$, (${d\in{Z_m}}$)
    - Ex) m = 9
        - Set: $Z_9=\{0,1,2,3,4,5,6,7,8\}$
        - $6+8=14\equiv{5\mod{9}}$
        - $6*8=48\equiv{3\mod{9}}$
    - Properties:
        - We can add or multiply any two numbers and the result will always be within the ring. Ring is said to be closed
        - Addition and multiplication are associative (order doesn't matter)
        - In addition there exists a nuetral element 0 ($a+0\equiv{a\mod{m}}$)
        - For any element a in the ring there exists a negative element (additive inverse always exists) ($a+-a\equiv{0\mod{m}}$)
        - In multiplication there exists nuetral element 1 ($a*1\equiv{a\mod{m}}$)
        - **For some**, the multiplication inverse exists
            - Let $a\in{Z}$, inverse $a^-1$ such that:
                - $a*a^-1\equiv{1\mod{m}}$
            - If the inverse exists for a, we can divide this element as $b/a\equiv{b*a^-1\mod{m}}$
            - It takes a fair bit of effort to find the inverse (often utilizing the Euclidean Formula), but fortunately there is an easy way of telling whether a number has an inverse:
                - Element $a\in{Z}$ has a multiplicative inverse $a^-1$ **if and only if** gcd(a, m) = 1 (gcd: greatest common denominator), then a and m are relatively prime or coprime
                - Ex) $Z_26$
                    - gcd(15, 26)=1 thus the inverse exists
                    - gcd(14, 26)=2 thus the inverse doesn't exist
        - Distributive law still holds: $a*(b+c)=(a*b)+(a*c)$ for all $a,b,c\in{Z}$
## Historical Ciphers
- Shift/Caesar Cipher
    - Idea: shift every letter by a fixed number of positions in the alphabet
    - Definition: Shift Cipher
        - Let $x,y,k\in{Z_26}$
        - **Encryption**: $e_k(x)\equiv{x+k\mod{26}}$
        - **Decryption**: $d_k{y}\equiv{y-k\mod{26}}$
    - Ex) k = 17
        - Plaintext: ATTACK = 0,19,19,0,2,10
        - Ciphertext: 17,10,10,17,19,1 = rkkrtb
    - Two ways of attacking:
        1. Small keyspace means bruteforce is viable
        2. Letter frequency analysis
- Affine Cipher
    - Idea: multiply the plaintext by one part of the key then addition by another part of the key
    - Definition: Affine Cipher
        - Let $x,y,a,b\in{Z_26}$
        - **Encryption**: $e_k{x}=y\equiv{a*x+b\mod{26}}$
        - **Decryption**: $d_k{y}=x\equiv{a^-1*(y-b)\mod{26}}$
        - k = (a,b), restriction: gcd(a, 26) = 1
    - Reminder: restriction exists because the inverse cannot exist unless gcd(a, 26) = 1
    - Ex) key=(9, 13)
        - Plaintext: ATTACK = 0,19,19,0,2,10
        - Ciphertext: 13,2,2,13,5,25 = nccnfz
    - Attacking:
        1. Keyspace is only slightly bigger than Shift thus bruteforce is still viable
        2. Letter frequency analysis
## Stream Ciphers
```mermaid
graph TD;
    Cryptography-->SC[Symmetric Ciphers];
    Cryptanalysis-->AC[Asymmetric Ciphers];
    Cryptanalysis-->Protocols;
    SC-->BC[Block Ciphers];
    SC-->SCi[Stream Ciphers <- We are here];
``` 
- The difference between block ciphers and stream ciphers is how many bits we want to encrypt at a time (aka width)
- Stream ciphers encrypt bits individually by adding a bit from the key stream to a bit in the plaintext
    - Synchronous stream ciphers -> key stream depends solely on the key
        - > Most practical stream ciphers are synchronous
    - Asychronous stream ciphers -> key stream depends on key and and ciphertext
- Block ciphers encrypt an entire **block** of bits at a time
    - Encryption of bits in a block depends on the other bits in the same block
    - Vast majority of block ciphers typically have block length of 128bits (like AES), 64bits (like DES or 3DES)
- Facts:
    - Block cipher is often better than stream cipher in encrypting computer communication over the internet
    - Stream ciphers tend of be small and fast and thus are usually used in resource limited device
    - Stream ciphers tend to be more efficient (use fewer gates) than block ciphers
        - Note: block ciphers are also very efficient in software and block ciphers like PRESENT is very efficient in hardware

- Definition: Stream Cipher
    - Let $x_i,y,s_i\in{0,1}$
    - **Encryption**: $y_i=e_{si}(x_i)\equiv{x_i+s_i\mod{2}}$
    - **Decryption**: $x_i=d_{si}(y_i)\equiv{y_i+s_i\mod{2}}$
- **Why Encryption and Decryption the same?**
    - $d_{si}(y_i)\equiv{y_i+s_i\mod{2}}$
        - $\equiv{(x_i+s_i)+s_i\mod{2}}$
        - $\equiv{x_i+2s_i\mod{2}}$
        - $\equiv{x_i\mod{2}}$
        - Decryption produces $x_i$ from Encryption
- **Why modulo 2 addition?**
    - Because of One-Time Pad (covered couple lines after this)
    - It allows us to treat the arithmetic modulo as a boolean function
        - Modulo 2 addition is equivalent to XOR which is an important part of Cryptography
            - XOR is balanced meaning it for any value of plaintext x then key y is perfectly balanced (50/50 in {1,0}) (if it is random)
            - XOR is also invertible
        - Truth table: Stream Cipher (note: 1 & 0 are **equivalent** to any other value of $s_i$ or $x_i$):
            - | $x_i$ | $s_i$ | $y_I\equiv{x_i+s_i\mod{2}}$ |
|-------|-------|-----------------------------|
| 0     | 0     | 0                           |
| 0     | 1     | 1                           |
| 1     | 0     | 1                           |
| 1     | 1     | 0                           |
        - Truth Table: XOR
            - | $x$ | $y$ | XOR($x$, $y$) |
|-----|-----|---------------|
| 0   | 0   | 0             |
| 0   | 1   | 1             |
| 1   | 0   | 1             |
| 1   | 1   | 0             |
- **What is the keystream?**
    - The generation of values $s_i$
    - The cipher relies entirely on the keystream
    - Key stream bits $s_i$ are not the key by themselves
    - > **The creation of keystreams are the main purpose of different stream ciphers**
        - The main requirement is that it must appear as random digits which is where RNG comes in

- Random Number Generators (RNG)
    - Two types:
        1. True RNG (TRNG) 
            - Outputs can't be reproduced
            - Chance of successfully reproducing are generally really big        
        2. PsuedoRNG (PRNG)
            1. General PRNG
                - Initiated from a seed
                - Generated recursively
                    - Ex) $s_0 = seed$, $s_i+1 = f(s_i), i=0,1,2,...$
                        - A generalization of this generator is (where t is a fixed value): $s_i+1 = f(s_i,s_i-1,...,s_{i-t})$
                        - Popular Ex) Linear Congruential Generator:
                            - $s_0 = seed$, $s_i+1\equiv{as_i+b\mod{m}, i=0,1,...}$
                            - a, b, m are integer constants    
                - PRNGs are not random and are completely deterministic
                - It is commonly required that PRNG possess *good* statistical properties
                    - i.e they approximate true random numbers
                    - Mathematical tests (such as chi-square test) can verify the statisical behavior of a PRNG
                - PRNG are used in many other applications outside of crypto (such as in simulations or VLSI chips)
            2. Cryptographically Secure PRNG (CSPRNG)
                - A special type of PRNG which is unpredictable
                    - i.e it is computationally infeasable to calculate subsequent bits of a keystream
                    - i.e there is no polynomial time algorithm which can calculate the next bits with more than a 50% chance of success
                    - Also should be computationally infeasable to calculate previous bits
                - CSPRNG is unique to Cryptography
                    - Unpredictability is usually not needed in any other application
                - PRNG v. CSPRNG
                    - Nearly all PRNG were designed without the idea of being stream ciphers
                    - CSPRNG are all designed to be stream cihpers
    - The One-Time Pad
        - "What if we use three types of RNG for the key stream?"
        - Definition: Unconditional Security
            - A cryptosystem is unconditionally secure if it can't be broken no matter the computional resources
        - > Definition: One-Time Pad (OTP)
            - A stream cipher for which
                1. the key stream is generated by a TRNG
                2. the key stream is known by the legitimate communicating parties
                3. every key stream bit $s_i$ is used once (exchange keys again per use)
            - Is unconditionally secure
        - For each cipher bit the equation is:
            - $y_0\equiv{x_0 + s_0\mod{2}}$
            - $y_1\equiv{x_1 + s_1\mod{2}}$
            - ...
            - If an attacker knows the ciphertext, it'd still be impossible to to find $x$ as 0 & 1 are equally likely if $s$ comes from a TRNG else it isn't provably secure though may still be difficult to crack
    - Practical Stream Ciphers
        - Idea is to replace TRNG with a PRNG in which the key $k$ serves as the seed
        - All known ciphers aren't unconditionally secure
        - Definition: Computational Security
            - A cryptosystem is computationally secure if the best algorithm for breaking it requires at least $t$ operations
            - Definition is flawed as we cannot determine the *best* algorithm and thus it's best to which is *assumed* to be computationally secure (for symmetric, designers hope the complexity of any other attacks aren't better than an exhaustive search)
        - **Building Key Streams from PRNGs**
            - (Seems promising, but actually bad) idea: using a good PRNG w/ good statistical properties to generate the key stream
            1. Assume a PRNG based on the linear congruential generator
                - $s_0=$seed, $s_{i+1}\equiv{AS_i}+B\mod{m}, i=0,1,...$
                - $s_i,A,B\in{0,1,...m-1}$
                - Key = ($A$, $B$)
            2. Alice can then encrypt $y_i\equiv{x_i+s_i}\mod2$
            3. If Oscar were to get a hold of the first 3 bits of the plaintext and obviously he has the cipher text, he can then reverse it (because XOR) to get the first 3 bits of the key stream
            4. With that information he can create 2 equations:
                1. $s_2\equiv{AS_1+B\mod{m}}$
                2. $s_3\equiv{AS_2+b\mod{m}}$
            5. With these equations he can solve for A & B for the rest of the key stream and thus cracking the cipher
                - Note: this problem is exactly why CSPRNG is created
        - **Building Key Streams from CSPRNGs**
            - CSPRNG ensures that the key stream is unpredictable aka given the first digits you can't compute the next digits  
