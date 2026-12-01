# Amass.

* The most basic use of `amass` is `subdomain enumeration`.
```sh
amass enum -d softserveinc.com
```


```text
    Wait a few minutes...
    Flag -d using to specify our target domain
```

<br>
<img width="867" height="652" alt="image" src="https://github.com/user-attachments/assets/20a7bbdc-dd47-4319-9f2c-a01f758c22ed" />
<img width="866" height="632" alt="image" src="https://github.com/user-attachments/assets/c224fe03-d84b-4ac4-b2f9-68bab58526a3" />
<img width="854" height="514" alt="image" src="https://github.com/user-attachments/assets/12937ef2-2ba3-46f2-8ea9-003cbb1d9b01" />
<img width="864" height="635" alt="image" src="https://github.com/user-attachments/assets/ac07b79f-d1f2-42cf-b597-7ba27a6f0c32" />
<img width="867" height="113" alt="image" src="https://github.com/user-attachments/assets/fc9fac46-5648-4fb3-95ed-ca7f02a0e0f0" />
<br>

* Passively searching for subdomains and display the data sources where it found each subdomain.
```sh
amass enum -passive -d softserveinc.com -src
```

<br>
<img width="871" height="639" alt="image" src="https://github.com/user-attachments/assets/b516df22-3f9b-40f8-b985-1cae8f1cb92d" />
<img width="867" height="637" alt="image" src="https://github.com/user-attachments/assets/1b173bcb-05b3-4e24-b5ef-e30626f1cbf4" />
<img width="867" height="638" alt="image" src="https://github.com/user-attachments/assets/bf8a504f-2580-4ee7-952d-1a24b4982302" />
<img width="866" height="232" alt="image" src="https://github.com/user-attachments/assets/57d0a1dd-f691-4f2b-b40f-10d258e9db42" />
<br>

* Searching for information about a specific organization.
```sh
amass intel -org google
```
    Wait a few minutes...

<br>
<img width="438" height="79" alt="image" src="https://github.com/user-attachments/assets/905d48f4-42a4-4530-a925-c138ff1bb6a6" />
<br>

* Get Whois data for a specified domain.
```sh
amass intel -d softserveinc.com -whois
```
    Wait a few minutes...

<br>
<img width="854" height="396" alt="image" src="https://github.com/user-attachments/assets/0a68fa39-77c8-4084-be8c-951ef6c1f4f7" />
<br>

* To search for new subdomains run.
```sh
amass track -d softserveinc.com
```
    Wait a few minutes...

<br>
<img width="866" height="280" alt="image" src="https://github.com/user-attachments/assets/7cebdaf7-010a-452f-9c52-5ba32fd2dfee" />
<br>

* Viewing previously performed scans..
```sh
amass db -show -d softserveinc.com
```
    Wait a few minutes...

<br>
<img width="866" height="611" alt="image" src="https://github.com/user-attachments/assets/811708c7-2015-4cfd-a075-5869a04cde53" />
<img width="871" height="637" alt="image" src="https://github.com/user-attachments/assets/01e792ef-dd67-4422-a795-7a0998a220df" />
<img width="864" height="559" alt="image" src="https://github.com/user-attachments/assets/46218660-3921-4ce7-a1da-e93ce0cbd2d6" />
<img width="868" height="654" alt="image" src="https://github.com/user-attachments/assets/d94b967b-575f-4c75-ab38-966c4a5c4dce" />
<br>
