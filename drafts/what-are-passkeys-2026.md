# What Are Passkeys? How They Replace Passwords in 2026

Passwords have a problem that no amount of advice fixes: they are a secret you have to share. Every time you log in, you send that secret to a website, and the website stores a version of it. If a fake login page tricks you, or a database gets breached, that secret can be reused.

Passkeys fix the problem by removing the shared secret entirely.

## What exactly is a passkey?

A passkey is a login credential built on the FIDO2 and WebAuthn standards from the FIDO Alliance and the World Wide Web Consortium (W3C). When you create one, your device generates a pair of cryptographic keys that belong together: a private key that stays on your device, and a public key that the website stores.

To log in, the website sends your device a one-time challenge. Your device signs it with the private key, after you unlock it with your fingerprint, face, or device PIN. The website checks the signature with the public key it holds. Nothing secret is ever sent or stored, so there is nothing for an attacker to steal, guess, or phish.

## Why passkeys beat passwords

Three differences matter most.

**They cannot be phished.** A passkey is tied to the real website it was created for. A fake login page on a different domain cannot get a valid signature for the real site, so the trick that catches passwords simply does not work. The US Cybersecurity and Infrastructure Security Agency (CISA) identifies FIDO authentication as the phishing-resistant option among common login methods.

**There is nothing to reuse.** Each passkey is unique to one account on one site. A breach at one service gives attackers nothing they can use anywhere else, because the site only ever held a public key.

**There is nothing to remember.** You do not create, memorise, or type a passkey. You unlock it the same way you unlock your phone.

## How to start using passkeys

Apple, Google, and Microsoft all support passkeys on their phones, computers, and browsers, and most major services now offer them as a sign-in option. The steps are similar everywhere:

1. Open the security or sign-in settings of an account you use often, such as Google or Apple, and look for “Passkey”, “Create a passkey”, or “Sign in with a passkey”.
2. Confirm with your fingerprint, face, or PIN. Your device creates the key pair and stores the passkey in its built-in credential manager.
3. Next time you sign in, choose the passkey option instead of typing a password.

Start with your most important accounts — email first, then your bank and password manager — and keep a recovery option set up, such as a second device or a recovery code, in case you lose your phone.

## Are passwords finished?

Not yet. Plenty of sites still do not offer passkeys, and you will still need strong, unique passwords — ideally kept in a password manager — for those. But the direction is clear: the credential you never have to type, and that a fake site cannot steal, is a better default than the one you have to remember and protect.

Try a passkey on one account this week. The sign-in takes seconds, and you may find you never want to type a password for that account again.

## Sources

- FIDO Alliance / W3C WebAuthn — passkeys are FIDO credentials based on public-key cryptography; the private key never leaves the device.
- CISA — FIDO authentication is the phishing-resistant option among common login methods.
- Apple, Google and Microsoft support passkeys in their platforms.
