# bcrypt Password Cracking Practice (John the Ripper)

This repository demonstrates a **learning lab** focused on cracking **bcrypt** password hashes using **hashcat** with the **RockYou wordlist** and rules.

**Ethical Use Only**  
All techniques shown here are strictly for:
- Personal practice labs
- Educational purposes
- CTF and authorized environments  

Do NOT use these techniques on real systems without permission.

---

## Usage

```bash
git clone https://github.com/samrat-xyz/bcrypt_hash-cracking-by-hashcat.git
cd bcrypt_hash-cracking-by-hashcat
hashcat -m 3200 -a 0 bcrypt_hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 3200 bcrypt_hash.txt --show 


