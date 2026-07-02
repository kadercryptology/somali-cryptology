somali cryptology
# ============================================
# Somali Cryptology Tool - Python
# Qoraaye: [Magacaaga]
# ============================================

import base64
import os
from hashlib import sha256
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives import padding

# --- 1. Caesar Cipher ---
def caesar_encrypt(text, shift=3):
    result = ''
    for char in text:
        if char.isalpha():
            base = 65 if char.isupper() else 97
            result += chr((ord(char) - base + shift) % 26 + base)
        else:
            result += char
    return result

def caesar_decrypt(text, shift=3):
    return caesar_encrypt(text, -shift)

# --- 2. Base64 ---
def base64_encode(text):
    return base64.b64encode(text.encode()).decode()

def base64_decode(text):
    return base64.b64decode(text.encode()).decode()

# --- 3. XOR Cipher ---
def xor_cipher(text, key='sir'):
    return ''.join(chr(ord(c) ^ ord(key[i % len(key)])) for i, c in enumerate(text))

# --- 4. AES-256 ---
def aes_encrypt(text, key):
    key = key.encode().ljust(32)[:32]
    iv = os.urandom(16)
    padder = padding.PKCS7(128).padder()
    padded = padder.update(text.encode()) + padder.finalize()
    cipher = Cipher(algorithms.AES(key), modes.CBC(iv), backend=default_backend())
    encrypted = cipher.encryptor().update(padded) + cipher.encryptor().finalize()
    return base64.b64encode(iv + encrypted).decode()

def aes_decrypt(encrypted_text, key):
    key = key.encode().ljust(32)[:32]
    raw = base64.b64decode(encrypted_text)
    iv, encrypted_data = raw[:16], raw[16:]
    cipher = Cipher(algorithms.AES(key), modes.CBC(iv), backend=default_backend())
    decryptor = cipher.decryptor()
    padded = decryptor.update(encrypted_data) + decryptor.finalize()
    unpadder = padding.PKCS7(128).unpadder()
    return (unpadder.update(padded) + unpadder.finalize()).decode()

# --- 5. SHA-256 Hash ---
def sha256_hash(text):
    return sha256(text.encode()).hexdigest()

# ============================================
# MAIN PROGRAM
# ============================================
print("=" * 50)
print("   SOMALI CRYPTOLOGY TOOL")
print("=" * 50)

message = input("\nQoraalka geli: ")

print("\nNooca encryption-ka dooro:")
print("1. Caesar Cipher")
print("2. Base64")
print("3. XOR Cipher")
print("4. AES-256 (ugu adag)")
print("5. SHA-256 Hash")

choice = input("\nDoor (1-5): ")

if choice == "1":
    enc = caesar_encrypt(message)
    dec = caesar_decrypt(enc)
    print(f"\n🔒 Encrypted: {enc}")
    print(f"🔓 Decrypted: {dec}")

elif choice == "2":
    enc = base64_encode(message)
    dec = base64_decode(enc)
    print(f"\n🔒 Encoded:   {enc}")
    print(f"🔓 Decoded:   {dec}")

elif choice == "3":
    key = input("XOR key geli: ")
    enc = xor_cipher(message, key)
    print(f"\n🔒 Encrypted (hex): {enc.encode('latin1').hex()}")

elif choice == "4":
    key = input("AES key geli (furaaha sir ah): ")
    enc = aes_encrypt(message, key)
    dec = aes_decrypt(enc, key)
    print(f"\n🔒 Encrypted: {enc}")
    print(f"🔓 Decrypted: {dec}")

elif choice == "5":
    print(f"\n🔐 SHA-256: {sha256_hash(message)}")

print("\n" + "=" * 50)
