---
layout: assignment
permalink: /Assignments/MiniCrypto
title: "CS475: Computer Networks - Encrypted Chat Protocol"


info:
  coursenum: CS475
  points: 100
  purpose: "Every secure connection starts with two strangers who must agree on a secret without anyone else learning it. You build a small chat program, then add public key encryption to it, so you see how the mathematics of RSA fits into a real network protocol."
  goals:
    - To relate the mathematics of modern encryption systems to applied principles of information hiding
    - To implement mathematical theory in the Java programming language
    - To design and implement a network protocol with a client and a server
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Chat and keys"
        one: "No working chat or key generation yet."
        two: "Either a threaded chat or key generation works, but not both, or encryption and decryption do not round trip."
        three: "A threaded chat works, and key generation, encryption and decryption round trip a value."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  rubric:
    - weight: 11
      description: "Multi-threaded chat server: a thread is spawned for every accepted connection"
      preemerging: "The server does not run, or it handles no connection"
      beginning: "The server accepts one client but does not spawn a thread for each connection, so a second client blocks"
      progressing: "A thread is spawned per connection, but a client can still block another one in some case (for example while one waits for input)"
      proficient: "The server accepts several clients, spawns a thread for each connection, and every connection stays responsive while the others run"
    - weight: 8
      description: "Sending and receiving run asynchronously in separate threads"
      preemerging: "Sending and receiving happen in one loop, so one side must wait for the other"
      beginning: "Separate threads exist, but one side still has to wait for the other to finish before it can send"
      progressing: "Send and receive threads both work, but messages are delayed or lost in some case"
      proficient: "A sending thread and a receiving thread run at the same time on every connection, so either user can send or receive at any moment, and messages arrive in order"
    - weight: 6
      description: "A chosen quit message ends both sides gracefully"
      preemerging: "There is no quit message, so the program is stopped by killing it"
      beginning: "Typing the quit message ends your own side only, and your partner is left hanging or throws an error"
      progressing: "The quit message is sent and both sides exit, but sockets or threads are left open or an error prints"
      proficient: "The quit message is sent to your partner, both sides close their sockets and threads, and both exit with no error"
    - weight: 12
      description: "Generate a public/private key pair: two primes of 2 to 3 digits, then C, M, E and D"
      preemerging: "No key generator is written, or it does not run"
      beginning: "Keys are produced, but the primes are not prime or outside 2 to 3 digits, or C, M, E or D is computed wrongly"
      progressing: "Keys are computed correctly (C = AB, M = (A-1)(B-1), E coprime to M, D the modular inverse of E mod M) for the test case, but a key pair fails in some case or the keys are not printed"
      proficient: "A function generates a valid pair every time from two primes of 2 to 3 digits, computes C, M, E and D as the steps say, prints the public key (E, C) and the private key (D, C), and a main() tests it"
    - weight: 8
      description: "Encrypt and decrypt functions that use RSAMath.endecrypt and the keys as parameters"
      preemerging: "No encrypt or decrypt function exists"
      beginning: "One of the two functions exists, or both exist but decrypting does not return the original value"
      progressing: "Both functions return correct values for the test input, but the values are not printed, keys are hard-coded, or there is no test in main()"
      proficient: "Separate encrypt (public key E, C) and decrypt (private key D, C) functions take the key as parameters, return the value, print it, and decrypting an encrypted value returns the original"
    - weight: 10
      description: "Encrypt each character of a String with the partner's public key, and decrypt with your own private key"
      preemerging: "Messages are sent as plain text, or encryption fails on every message"
      beginning: "Some characters are encrypted and decrypted, but the message does not come back intact (for example the wrong key or C is used)"
      progressing: "A message round-trips correctly, but the receiver cannot tell when the message ends, or it fails for a case such as an empty or long message"
      proficient: "Each character is cast to its ASCII value, encrypted with the partner's E and C, sent as a long, and decrypted with your own D and C into the original message, using the end-of-message method you chose"
    - weight: 10
      description: "Public keys exchanged over the socket before messages; long integers sent; ending method written down"
      preemerging: "No keys are exchanged, so each side uses keys it was handed by hand"
      beginning: "Keys are exchanged, but messages may be sent before the partner's key is known, or the key values are mixed up"
      progressing: "Keys are exchanged first and encrypted longs are sent, but the end-of-message method (a 0 or a count) is not described"
      proficient: "Each side sends its E and C first, waits for its partner's before encrypting, sends longs instead of characters, and the way the receiver knows a message is finished is written down"
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to build and run the chat."
      progressing: "The README says how to build and run the chat, but it leaves out the end-of-message method or where rsamath.jar is, or nothing says what AI tools you used."
      proficient: "The README says how to build and run the chat, where rsamath.jar is, which end-of-message method you chose, and what you noticed about the encrypt and decrypt functions. Comments explain the threads and the key exchange, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "The chat source is there, but the key generation, encrypt and decrypt code or the README is missing."
      progressing: "Every file is there, but one will not open, is empty, or is the wrong version."
      proficient: "The zip holds the Java source for the threaded chat server and client, the key generation, encrypt and decrypt code, and the README. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in compiled files, build folders, IDE files and old copies."
      beginning: "Several unneeded items are included, such as .class files, dist or build folders, or NetBeans files other than the source."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the source and the README are in the zip: no .class files, dist or build folders, IDE or system files, old copies, large data files or passwords. The jar is left out unless the instructor asks for it."
    - weight: 3
      description: "Well organized"
      preemerging: "The code has no clear structure."
      beginning: "The classes exist, but the server, the threads and the key code are mixed together."
      progressing: "The code is split into classes, with one doing too much, such as the sender also generating keys."
      proficient: "The server, the sender and receiver threads, and the key and encryption code are separate classes or methods, each easy to find from the README."
    - weight: 3
      description: "Properly named"
      preemerging: "Names are random or misleading (temp1, a, test2)."
      beginning: "Many names hide what a file, class, method or variable does."
      progressing: "Names say what they do, with a few exceptions."
      proficient: "Files, classes, methods and variables say what they do and follow the style guide. File names follow the ones this page gives, or else one reasonable convention of your own, used for every file."
    - weight: 10
      description: "Revision from the first draft"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source files attached)"
      beginning: "Submitted, but two or more things are wrong: it is not in the place the directions name, it is the wrong file type, there is more than one conflicting submission, or links do not open"
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas, one submission, or one per program if you split it as the Summary allows), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"

tags:
  - socket
  - programming

---

This assignment is adapted from Prof. Mongan's assignments in communications and introductory cryptography \[[^1], [^2], [^3]\], and from the CS Unplugged Public Key Encryption lesson module \[[^4]\].

[^1]: William M. Mongan. 2012. An integrated introduction to network protocols and cryptography to high school students (abstract only). In Proceedings of the 43rd ACM technical symposium on Computer Science Education (SIGCSE ’12). Association for Computing Machinery, New York, NY, USA, 664. DOI:[https://doi.org/10.1145/2157136.2157364](https://doi.org/10.1145/2157136.2157364)
[^2]: William M. Mongan. 2011. Networking Applications, Protocols, and Cryptography with Java. Google CS4HS Workshop at the University of Pennsylvania, Philadelphia, PA.
[^3]: William M. Mongan. 2012. Networking Applications, Protocols, and Cryptography with Java. Tapia Workshop at the University of Pennsylvania, Philadelphia, PA.
[^4]: Bell, Witten, and Fellows. 1998. Computer Science Unplugged - Public Key Encryption. Available at [Kid Krypto (PDF)](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/public-key-encryption/unplugged-18-public_key_encryption_0.pdf)

## What to Do

You will build this in three parts. Test each part before you start the next, and keep a copy that works.

### Part 1: A Threaded Chat Program

1. Write a chat server and a chat client that send and receive `String` data over a socket.
2. Choose a special quit message. When the user types it, send it to your partner too, so both sides exit gracefully.
3. Make the server spawn a thread whenever it accepts a connection. That thread spawns threads to send and receive, so sending and receiving happen at the same time. You can reuse the connection thread as one of the two loops, so it only needs to spawn one more thread.

### Part 2: Keys and Encryption with RSAMath

The math functions are in [rsamath.jar]({{ site.baseurl }}/files/asmt-minicrypto/rsamath.jar). Download it to a place you will remember, then add it to your NetBeans project:

1. Right-click the project in the left pane (use the `Window` menu and `Projects` if you do not see it) and click `Properties`.

   ![]({{ site.baseurl }}/images/netbeans/ProjectProperties.png)

2. Click `Libraries` on the left, click the `+` next to `Classpath`, and click `Add JAR/Folder`.

   ![]({{ site.baseurl }}/images/netbeans/LibrariesAnt.png)

3. Choose the jar you downloaded, and click OK.

The `RSAMath` class is in the `cs4hs11.rsalibrary` package. The [Javadoc]({{ site.baseurl }}/files/asmt-minicrypto/doc/index.html) lists its methods. *If you get an error that the methods are not static, create an `RSAMath` object and call the methods on it.*

![RSAMath Library Methods]({{ site.baseurl }}/images/asmt-minicrypto/javadocs.png)

#### Generate a Key Pair

Write a function that generates a public key (`E`, `C`) and a private key (`D`, `C`) and prints them, and a `main()` that tests it. You share `E` and `C` so others can encrypt to you. You keep `D` secret, because it is what decrypts.

A number N is prime if no number from 2 to N-1 divides evenly into it. That is, <span>\\((N (mod \; k)) \ne 0\\)</span> for all <span>\\(k \in [2, N-1]\\)</span>.

1. Choose two primes, `A` and `B`, of 2 to 3 digits each. Real keys use much larger primes. These are small enough to see the math.
2. Compute <span>\\(C = AB\\)</span>.
3. Compute <span>\\(M = \phi(C)\\)</span> as `(A-1)*(B-1)`. This equals `RSAMath.totient(C)` when `A` and `B` are prime, and it is much faster.
4. Compute `E`, a number co-prime to `M`, with `RSAMath.coprime(M)`.
5. Compute `D`, the modular inverse of <span>\\(E (mod \; M)\\)</span>, with `RSAMath.mod_inverse(E, M)`.

Here is a worked example. With `A = 47` and `B = 71`: `C = 3337`, `M = 46 * 70 = 3220`, one valid `E` is `79`, and then `D = 1019`. Your `E` may differ, because `coprime` can return any valid value.

![Key Generator]({{ site.baseurl }}/images/asmt-minicrypto/genkey.png)

This code gets you started:

```java
// do this import at the very top
// import cs4hs11.rsalibrary.RSAMath;

long A; // assign this to a prime number, perhaps from the Scanner or by computing one via a function
long B; // assign this to a prime number, perhaps from the Scanner or by computing one via a function
long C = A*B;

RSAMath rsa = new RSAMath();
long M = (A-1)*(B-1); // equal to rsa.totient(C), but much easier to compute! 
long E = rsa.coprime(M);
```

#### Encrypt with a Public Key

Write a function that takes a value and a public key (`E` and `C`) and returns the encrypted value. Print it. `RSAMath.endecrypt(X, E, C)` does the math for the value `X`. With the worked key above, the value `104` encrypts to `2893`.

![Encryption Example]({{ site.baseurl }}/images/asmt-minicrypto/encrypt.png)

#### Decrypt with a Private Key

Write a function that takes a value and a private key (`D` and `C`) and returns the decrypted value. Print it. `RSAMath.endecrypt(X, D, C)` does the math. With the worked key, `2893` decrypts back to `104`.

![Decryption Example]({{ site.baseurl }}/images/asmt-minicrypto/decrypt.png)

<details>
  <summary>What do you notice about the encryption and decryption functions you just wrote?  (Click to reveal)</summary>
  
  They're exactly the same!  They only differ in the input parameters (what values are used for the keys).  This is because the mathematics results in the computation of the modular inverse of the value.  The same function can be used on two different problems!
  
</details>

#### Send a Secret Message to a Partner

1. Accept your partner's public key (`E` and `C`) and your own private key. You will exchange keys over the socket in Part 3.
2. Read a `String`. For each character, get its ASCII value by casting the `char` to a `long` (a `long` is a whole number like an `int`, but twice the size), and encrypt it with your partner's public key:

   ```java
   long asciiX = (long) x; // where x is a char
   ```

3. Send the encrypted values to your partner.
4. To receive, decrypt each encrypted value with your own private key, cast the result back to a `char`, and print it or add it to a `String`:

   ```java
   long decrypted = RSAMath.endecrypt(encrypted, D, C);
   ```

   ```java
   char decryptedChar = (char) decrypted;
   ```

5. Decide how the receiver knows the message is over, so the loop ends cleanly. Write down your choice.

**Hint: You encrypt with your partner's `E` and `C`, and you decrypt with your own `D` and `C`. The two `C` values are different, because they belong to two different keys.**

### Part 3: Encrypted Traffic in Your Chat

1. At the start of the program, send your public key (`E` and `C`) over the socket and read your partner's. Either have the sender thread send them first, or send and receive them before you start the sender and receiver threads.
2. Pass the partner's `E` and `C` to the sender, either through its constructor or a setter method that the receiver calls when the keys arrive.
3. Make the sender wait for them before it encrypts anything. One way is a line like `while(this.partnerE == -1 || this.partnerC == -1);` before the sender's loop, with both set to `-1` in its constructor.
4. Encrypt each character of every message before you send it, and send the `long` integers instead of characters. When you receive, read long integers and decrypt them.
5. Tell the receiver when a message is finished. You could send a `0` at the end (the null terminator), or send an `int` first that says how many encrypted values follow. You choose. Write it in your README.

You may write each part as a separate project and submit them all.

## What to Turn In

Submit one zip on the course submission page for this assignment in Canvas. It holds:

- Your Java source for the threaded chat server and client, and your key generation, encrypt and decrypt code. You may submit one project or one for each part.
- A `README` that says how to build and run the chat, where you put `rsamath.jar` so the grader can add it to the classpath, which end-of-message method you chose, and what you noticed about the encrypt and decrypt functions.

Do not include `rsamath.jar` unless the instructor asks for it. This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out `.class` files, `dist` and `build` folders, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Before you submit, check that:

- Your key generator prints values like the worked example: with `A = 47` and `B = 71` you get `C = 3337` and `M = 3220`, and `E * D` leaves a remainder of 1 when divided by `M`.
- Encrypting `104` with your public key, then decrypting with your private key from the same pair, gives `104`. Try it on a few other ASCII values.
- Two copies of your chat on one computer can each send and receive at the same time, and typing the quit message ends both.
- A message you send arrives as long integers on the wire, not as readable text. Print what you send to confirm.

## A Note About Export Controls

Some governments, including the United States, have [export controls on cryptographic technologies](https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States). 

## Optional Reading: Why RSA Works

This section is not graded.

RSA rests on one asymmetry. Multiplying two large primes is easy, but recovering the primes from the product is very hard. The public key (`E`, `C`) exposes the product `C`. The private key `D` can be computed only if you know the primes, because `M = (A-1)(B-1)` needs them.

Here is the worked key again: `A = 47`, `B = 71`, `C = 3337`, `M = 3220`, `E = 79`, and `D = 1019`, the modular inverse of 79 modulo 3220. Because `E` and `M` are co-prime, the inverse exists, and that is why `E` must be co-prime to `M`. To send `688`, compute <span>\\(688^{79} (mod \; 3337) = 1570\\)</span>. To decrypt, compute <span>\\(1570^{1019} (mod \; 3337) = 688\\)</span>.

It also works the other way around. You can encrypt with the private key and decrypt with the public key.

<details>
  <summary>But why would we ever want to do that?  What value would we gain by being the only person who could encrypt something (with our private key) that the whole world could decrypt (with our public key)?  (Click to reveal)</summary>
  
  The information would not be private, because anyone could decrypt it.  However, the public could be sure that you were the only person that could have generated that data.  If we submit a document, and an exact copy of the document encrypted with our private key, the public could decrypt it and verify that it matches the non-encrypted document we sent out.  This is the basis of a digital signature!
  
</details>

Real systems also add padding and salting, because an attacker can guess at small messages the way a newspaper cipher is broken. For a hands-on version of public key encryption without a computer, see the CS Unplugged module in footnote 4.

### Further Reading

These links come from the longer version of this section. None of them is required.

- [Caesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher), [One-Time Pad](https://en.wikipedia.org/wiki/One-time_pad), [Linear Feedback Shift Register](https://en.wikipedia.org/wiki/Linear-feedback_shift_register) and [The Enigma Machine](https://en.wikipedia.org/wiki/Enigma_machine): encodings two people can agree on in advance.
- [Key Exchange](https://en.wikipedia.org/wiki/Key_exchange) and [Diffie-Hellman Key Exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange): how two people agree on a secret in public.
- [RSA Cryptosystem](https://en.wikipedia.org/wiki/RSA_(cryptosystem)), [Modular Inverse](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse), [Fermat's Little Theorem](https://en.wikipedia.org/wiki/Fermat%27s_little_theorem), [Euler's Totient Function](https://en.wikipedia.org/wiki/Euler%27s_totient_function) and the [Extended Euclidean Algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm): the math behind the keys. [Totient table](https://web.archive.org/web/20230128101308/http://primefan.tripod.com/TotientAnswers1000.html) and [totient calculator](https://web.archive.org/web/20110615120521/http://www25.brinkster.com/denshade/totient.html) (archived).
- [Finding large prime numbers](https://en.wikipedia.org/wiki/Largest_known_prime_number) and [Jevons's Number: 8,616,460,799](https://en.wikipedia.org/wiki/William_Stanley_Jevons#Jevons's_number): why factoring is hard.
- [Vertex Cover](https://en.wikipedia.org/wiki/Vertex_cover), the [CS Unplugged example](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/public-key-encryption/unplugged-18-public_key_encryption_0.pdf) and a [similar exercise](https://nrich.maths.org/2199): the hard problem behind the unplugged map activity.
- [Knapsack Problem](https://en.wikipedia.org/wiki/Knapsack_problem) and the [Merkle-Hellman Knapsack Cryptosystem](https://en.wikipedia.org/wiki/Merkle%E2%80%93Hellman_knapsack_cryptosystem) ([example](https://en.wikipedia.org/wiki/Merkle%E2%80%93Hellman_knapsack_cryptosystem#Example)): an earlier public key system that was later broken.
- [ASCII table](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/ASCII-Table-wide.svg), for looking up character values.
