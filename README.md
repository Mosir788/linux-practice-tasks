# 🐧 Linux Practice Tasks

This repository contains basic Linux commands practice.

---

## 1. Creating and Renaming Files/Directories

```bash
mkdir test_dir
cd test_dir <img width="1463" height="564" alt="image" src="https://github.com/user-attachments/assets/0f4d2891-43e9-409a-8655-2c4a7c258726" />

touch example.txt
mv example.txt renamed_example.txt <img width="982" height="648" alt="image" src="https://github.com/user-attachments/assets/392ac2ba-d51f-4b53-b8b8-64ff444dffea" />


```

---

## 2. Viewing File Contents

```bash
cat /etc/passwd
head -5 /etc/passwd <img width="870" height="637" alt="image" src="https://github.com/user-attachments/assets/dba80a0c-0bc9-4696-8e3b-85f3efd422fa" />

tail -5 /etc/passwd <img width="963" height="890" alt="image" src="https://github.com/user-attachments/assets/1db281a3-b8e8-4d7d-b114-a76d1fb3fed0" />

```

---

## 3. Searching for Patterns

```bash
grep "root" /etc/passwd <img width="840" height="403" alt="image" src="https://github.com/user-attachments/assets/23b1cfbd-9521-4fa3-a963-d2bd692a07d6" />

```

---

## 4. Zipping and Unzipping

```bash
zip -r test_dir.zip test_dir <img width="1293" height="372" alt="image" src="https://github.com/user-attachments/assets/bef0980d-9324-43a6-9262-e8e1c0ed4be5" />

unzip test_dir.zip -d unzipped_dir  <img width="1371" height="201" alt="image" src="https://github.com/user-attachments/assets/f6992ff8-2ec7-41eb-a4e3-8d055b185663" />

```

---

## 5. Downloading Files

```bash
wget https://example.com/sample.txt <img width="1203" height="390" alt="image" src="https://github.com/user-attachments/assets/13445591-af0d-4d06-a7e3-8f21da1223f1" />

```

---

## 6. Changing Permissions

```bash
touch secure.txt
chmod 444 secure.txt
```

---

## 7. Working with Environment Variables

```bash
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```

---

## 👨‍💻 Author

Mosir Khan

---

## ✅ Status

✔️ All commands tested successfully
