# EVEN RSA CAN BE BROKEN???
> Cryptography

### Description
> This service provides you an encrypted flag. Can you decrypt it with just N & e?
>
> **Hint 1**: How much do we trust randomness?
>
> **Hint 2**: Notice anything interesting about N?
>
> **Hint 3**: Try comparing N across multiple requests

### Solution
I'm assuming the answer is yes, N & e are enough to decrypt RSA. We have e. Based on the hints, there's some sort of pattern to N. If we can take this patterns and deconstruct N into its primes (which is what RSA is based off of, and how it would actually be broken), we can use those values to decrypt. So throwing different values of N into Python's `math.gcd()` function, we get 2 (and this makes sense, since every value is of N is even). Therefore, one of the primes is 2. Now if we divide N by 2, we should get p. Then we can calculate d (our private key).

In RSA, 2 random, large primes are chosen. 2 is the only even prime and thus, will likely never get chosen. One, beacuse the primes are likely to be huge, and two, because as the only even prime, it's extremely unlikely for that single value to be chosen. Every N being even shows that 2 is always chosen as a prime. Realistically, N should always be odd since 2 should basically never be a chosen prime.

Lastly, with d, we can use RSA decrypt function and plug in all our values to get the message.

We'll use the following values:
- N: 26408292229458085049041113173296349581621291375549755908196509284324098182787343404842268856994425818035752529279268614448585207047202987209018984131046242
- e: 65537
- C: 7103234695970567038584093830336843596019625368379625811125471842542098738629513915790353562784401768002359671909217163530542532452713827827004283562749025

M = 3030612722376619015339251852200174143198160267119211063023582819398781

Decoding the message from integer using `long_to_bytes`: picoCTF{tw0_1$_pr!m37dbe6984}


### Flag
`picoCTF{tw0_1$_pr!m37dbe6984}`
