# Data file encryption
![Logo](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fsensorstechforum.com%2Fwp-content%2Fuploads%2F2016%2F12%2Fdata-encryption-stforum.jpg&f=1&nofb=1&ipt=163e827607f6c268dcdd8290a2793f4f416fffabb87b9605bb546f3273544735&ipo=images)

Data file encryption is a process of converting the contents of a data file into an unreadable format using an encryption algorithm and a key. The encrypted data can only be read or deciphered with the correct key, which ensures that the data is kept private and secure.

![Encrypt](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse4.mm.bing.net%2Fth%3Fid%3DOIP.vz8qVTAD0UijgWxLS4iqgwHaEZ%26pid%3DApi&f=1&ipt=3b5d3197f40bbfe5321adb70bea67f887f352b5319b1622fcb64b51be6ad9ed5&ipo=images)

To encrypt a data file, the file is first converted into binary data and then processed through the encryption algorithm along with a secret key. The resulting output is a ciphertext, which is a scrambled version of the original data file. This ciphertext can be stored or transmitted without fear of the data being compromised.
To decrypt the encrypted data, the same algorithm is used along with the same secret key. The ciphertext is processed through the algorithm in reverse, and the original data file is restored.





Data file encryption is an important tool for protecting sensitive information, such as personal information, financial data, and company secrets. It is commonly used in industries such as healthcare, finance, and government, where data privacy and security are critical.

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

* By encrypting the files on the file server, we comply with confidentiality, to have integrity we can use mixture of hash verifications or digital certificates on the files saved in the server.
To ensure availability, we can have redundancy by having a high availability cluster of servers, if one server goes down another one takes the primary functions of the downed server, or we can have more than one server in a cluster managing the load between each one.

2. Explain how hashing verifies data integrity using non-technical terms.

* Hashing is like creating a digital fingerprint of a file or piece of data. Just like every person has a unique set of fingerprints, every file or piece of data has a unique digital fingerprint.
When you create a hash of a file, it calculates a unique value based on the contents of that file. Any changes to the file will result in a completely different hash value. This is because the hashing algorithm takes into account all the bits and bytes that make up the file, and any alteration to even a single bit will result in a different hash value.
When you receive a file and its hash value, you can calculate the hash value of the file yourself to ensure that it matches the hash value provided. If the hash values match, you can be confident that the file has not been tampered with or corrupted in any way since it was hashed.
In other words, hashing allows you to verify the integrity of data by checking that it has not been altered or corrupted in any way during transmission or storage

3. How is hashing and encryption different?

* Hashing is a one-way process that takes in data and returns a fixed-length string of characters that represents that data. The resulting hash value is unique to the input data, and any modification to the input data will result in a completely different hash value. Hashing is commonly used to verify data integrity, to check that the data has not been tampered with or corrupted during transmission or storage. However, it cannot be reversed to reveal the original data, which means it is not useful for securing data privacy.

* Encryption, on the other hand, is a process of converting data into an unreadable format using an encryption algorithm and a key. The encrypted data can only be read or deciphered with the correct key, making it an effective method for securing data privacy. Unlike hashing, encryption is a two-way process that can be reversed with the correct key to reveal the original data.
